# Futsmandu — VPS Deployment Guide

Production deployment checklist for the Futsmandu backend stack.
Run steps in order. Do not skip verification.

---

## Prerequisites

- VPS running Ubuntu 20.04 / 22.04
- Docker + Docker Compose installed
- `pnpm` installed globally
- SSH access with a non-root sudo user
- `.env` file populated from `.env.example`

---

## Step 1 — Pull Latest Code

```bash
git pull
```

This picks up the updated `docker-compose.vps.yml` (nginx log volume mount, corrected service config).

---

## Step 2 — One-Time VPS Hardening

> **Run once** on a fresh VPS. Safe to re-run — it resets and reapplies all rules.

```bash
sudo bash infrastructure/scripts/harden-vps.sh
```

**What this does:**

| Step | Action |
|------|--------|
| UFW | Default deny incoming. Allows 22, 80, 443 only. |
| UFW deny rules | Blocks ports 3001–3004, 5432, 6379 at firewall level. |
| DOCKER-USER chain | Inserts iptables rules Docker can't bypass — blocks external access to internal service ports even if `ports:` is used accidentally. |
| fail2ban | Installs and configures with JSON-log-aware filters. |
| fail2ban filters | Deploys `nginx-4xx`, `nginx-auth-brute`, `nginx-ratelimit` (JSON format). Scanner jail removed — nginx handles at layer 4. |
| sysctl | Tunes `somaxconn`, `tcp_syncookies`, `tw_reuse`, `fin_timeout`. |

> **Reboot note:** DOCKER-USER iptables rules don't survive reboot without `iptables-persistent`.
> The script will warn you if it's not installed. Install it with:
> ```bash
> sudo apt install iptables-persistent
> sudo iptables-save > /etc/iptables/rules.v4
> ```

---

## Step 3 — Deploy All Services

```bash
# Pull latest images from ghcr.io and start all services
pnpm vps:up
```

**Services started:**

| Container | Role | Memory Limit |
|-----------|------|-------------|
| `futsmandu-nginx` | Reverse proxy, rate limiting, DDoS protection | 128M |
| `futsmandu-db` | PostgreSQL 16 (internal only, not public) | 512M |
| `futsmandu-redis` | Redis 7 with password (internal only) | 256M |
| `futsmandu-player-api` | Player API — port 3001 (internal) | 512M |
| `futsmandu-owner-api` | Owner API — port 3002 (internal) | 512M |
| `futsmandu-admin-api` | Admin API — port 3003 (internal) | 512M |
| `futsmandu-chat-api` | Chat API — port 3004 (internal) | 512M |
| `futsmandu-*-worker` | BullMQ workers (player, owner, admin, chat) | 256–384M |

---

## Step 4 — Run Database Migrations

```bash
pnpm vps:migrate
```

Runs `prisma migrate deploy` — applies pending migrations only, never resets data.

**Migrations in this release:**

- Composite index `[asset_type, status, created_at]` on `media_assets` — gallery queries 5–10× faster
- Index `[venue_id, created_at]` on `venue_media`
- Index `[id, owner_id]` on `venues` — ownership validation 2× faster

---

## Step 5 — Verify Everything

Run all checks. Every one must pass before considering the deployment done.

### 5.1 — nginx config syntax

```bash
docker exec futsmandu-nginx nginx -t
```

Expected output:
```
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

If this fails: the nginx image has a bad config. Do **not** proceed — rebuild and push a fixed image.

---

### 5.2 — Log volume mount (critical for fail2ban)

```bash
ls -lh /var/log/nginx/access.log
```

Expected: file exists on the **host** (not just inside the container).

If missing: the volume mount is not in `docker-compose.vps.yml`. Add it and recreate nginx:

```bash
# docker-compose.vps.yml nginx service must have:
#   volumes:
#     - /var/log/nginx:/var/log/nginx

docker compose -f infrastructure/docker-compose.vps.yml up -d --force-recreate nginx
```

---

### 5.3 — fail2ban can parse JSON logs

```bash
# Fire a request that generates a 404
curl -s http://localhost/nonexistent > /dev/null

# Verify fail2ban regex matches your log format
sudo fail2ban-regex /var/log/nginx/access.log \
  /etc/fail2ban/filter.d/nginx-4xx.conf | grep "Lines:"
```

Expected: `Lines: X matched, Y missed` where **matched > 0**.

If matched = 0: fail2ban filters don't match your log format. Check that nginx is writing JSON logs and the filter regex matches your actual log lines.

---

### 5.4 — Trigger a test ban and unban

```bash
# Manually ban a test IP
sudo fail2ban-client set nginx-auth-brute banip 1.2.3.4

# Confirm it's banned
sudo fail2ban-client status nginx-auth-brute

# Clean up
sudo fail2ban-client set nginx-auth-brute unbanip 1.2.3.4
```

Expected: status shows `1.2.3.4` in the banned list before unban.

---

### 5.5 — PostgreSQL and Redis are NOT public

```bash
docker ps | grep -E "5432|6379"
```

Expected output format: `5432/tcp` — **not** `0.0.0.0:5432->5432/tcp`.

If you see `0.0.0.0:5432`: critical security issue. Fix `docker-compose.vps.yml` — use `expose:` not `ports:` for postgres and redis, then recreate those services.

---

### 5.6 — Internal service ports are not reachable from outside

```bash
# Should time out or refuse — NOT return any data
curl -m 3 http://YOUR_VPS_IP:3001 && echo "EXPOSED — FIX IMMEDIATELY" || echo "Blocked OK"
curl -m 3 http://YOUR_VPS_IP:5432 && echo "EXPOSED — FIX IMMEDIATELY" || echo "Blocked OK"
```

Expected: connection timeout or refused. If either returns data, the DOCKER-USER iptables rules didn't apply — re-run `harden-vps.sh` and install `iptables-persistent`.

---

### 5.7 — Scanner UA blocking works

```bash
curl -s -o /dev/null -w "%{http_code}" -A "nikto" http://localhost
```

Expected: no output / empty response (nginx returns 444 — silent TCP close, no HTTP status code printed).

---

### 5.8 — All services healthy

```bash
pnpm vps:ps
```

Expected: all containers show `healthy` or `running`. No `unhealthy` or `restarting`.

---

## fail2ban Reference

```bash
# Active jails and ban counts
sudo fail2ban-client status

# Detailed status for a specific jail
sudo fail2ban-client status nginx-auth-brute
sudo fail2ban-client status nginx-4xx
sudo fail2ban-client status nginx-ratelimit

# Manually unban an IP
sudo fail2ban-client set nginx-auth-brute unbanip <IP>

# Tail fail2ban log
sudo tail -f /var/log/fail2ban.log

# Restart fail2ban (after config changes)
sudo systemctl restart fail2ban
```

---

## nginx Reference

```bash
# Tail live access log
tail -f /var/log/nginx/access.log

# Filter by status code
tail -f /var/log/nginx/access.log | grep '"status":429'

# Tail error log
docker logs -f futsmandu-nginx

# Test config without restarting
docker exec futsmandu-nginx nginx -t

# Reload config (zero downtime)
docker exec futsmandu-nginx nginx -s reload
```

---

## Rollback

```bash
# Roll back to a previous image tag
IMAGE_TAG=<previous-tag> pnpm vps:up

# Roll back a migration (manual — edit migration files first)
# prisma migrate deploy is forward-only; rollback requires a new migration
```

---

## Security Layers — Reference

| Layer | Tool | What it stops |
|-------|------|---------------|
| 1 | UFW | Blocks all ports except 22, 80, 443 |
| 2 | iptables DOCKER-USER | Blocks Docker-exposed ports from bypassing UFW |
| 3 | nginx UA filter | Scanner tools (nikto, sqlmap, masscan...) → 444 |
| 4 | nginx `limit_conn` | Max 30 concurrent connections per IP |
| 5 | nginx `limit_req` | Per-endpoint rate limits (auth: 5r/s, payments: 5r/s, general: 30r/s) |
| 6 | fail2ban `nginx-auth-brute` | Bans IPs with 10+ auth failures in 2 min |
| 7 | fail2ban `nginx-4xx` | Bans IPs with 40+ probe responses in 60s |
| 8 | fail2ban `nginx-ratelimit` | Bans IPs generating 30+ rate-limit hits in 60s |
| 9 | fail2ban `sshd` | Bans SSH brute force after 5 attempts (24h ban) |
| 10 | App-level (Redis Lua) | Atomic abuse guard — auth/OTP endpoint protection |
