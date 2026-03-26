# Airfaiba CRM — Deployment Guide (v1.3.1)

## Prerequisites

| Requirement | Minimum version |
|---|---|
| Docker | 24+ |
| Docker Compose | v2.20+ (`docker compose` not `docker-compose`) |
| Open ports | 80 (and 443 if using HTTPS) |

---

## Quick Start (HTTP only — for evaluation or LAN use)

> HTTP-only mode is fine for internal testing.
> **Do not run HTTP-only with real customer data on a public server.**

### 1. Extract the archive

```bash
unzip airfaiba-crm-v1.3.1.zip
cd airfaiba-crm-v1.3.1
```

### 2. Create your environment file

```bash
cp .env.example .env
```

Open `.env` and set **at minimum**:

| Variable | What to change |
|---|---|
| `POSTGRES_PASSWORD` | Any strong password (20+ chars) |
| `JWT_SECRET` | Run `openssl rand -hex 64` and paste the output |
| `FRONTEND_URL` | `http://YOUR_SERVER_IP` |
| `VITE_API_URL` | `http://YOUR_SERVER_IP/api` |
| `NODE_ENV` | Leave as `production` |

### 3. Build and start

```bash
docker compose up -d --build
```

The first run downloads base images and compiles the frontend (~2–4 minutes).

### 4. First-time setup

Open your browser and go to `http://YOUR_SERVER_IP`.
You will be redirected to the **Setup** page where you create the initial superadmin account.

---

## Production Setup (HTTPS — recommended for any internet-facing server)

### 1. Point your domain

Create an A record pointing `your-domain.com` → your server IP.
Wait for DNS propagation before continuing.

### 2. Obtain an SSL certificate (Let's Encrypt)

```bash
# Install certbot
sudo apt install certbot

# Obtain certificate (stop any service using port 80 first)
sudo certbot certonly --standalone -d your-domain.com
```

Certificates are saved to `/etc/letsencrypt/live/your-domain.com/`.

### 3. Configure `.env` for HTTPS

```env
FRONTEND_URL=https://your-domain.com
VITE_API_URL=https://your-domain.com/api
NODE_ENV=production
```

### 4. Enable HTTPS in nginx.conf

Open `nginx/nginx.conf` and:

**a)** Replace the HTTP server block with a redirect:
```nginx
server {
  listen 80;
  server_name your-domain.com;
  return 301 https://$host$request_uri;
}
```

**b)** Uncomment the HTTPS server block at the bottom and set `server_name your-domain.com`.

### 5. Uncomment port 443 in docker-compose.yml

```yaml
ports:
  - "80:80"
  - "443:443"   # ← uncomment this line
```

Uncomment the certificate volume mount too:
```yaml
volumes:
  - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
  - /etc/letsencrypt:/etc/letsencrypt:ro   # ← uncomment
```

### 6. Build and start

```bash
docker compose up -d --build
```

### 7. Auto-renew certificates

```bash
# Test renewal
sudo certbot renew --dry-run

# Add to crontab (runs twice daily, standard for certbot)
echo "0 0,12 * * * root certbot renew --quiet && docker compose -f /path/to/docker-compose.yml restart nginx" \
  | sudo tee /etc/cron.d/certbot-renew
```

---

## Updating to a new version

```bash
# Pull / extract new code into the same directory
docker compose down
docker compose up -d --build
```

Database migrations run automatically on startup — no manual steps required.

---

## Useful commands

```bash
# View live logs for all services
docker compose logs -f

# View logs for a specific service
docker compose logs -f backend

# Stop everything (data is preserved in Docker volumes)
docker compose down

# Stop everything AND delete all data (irreversible)
docker compose down -v

# Check container status
docker compose ps

# Open a shell inside the backend container
docker compose exec backend sh

# Run a manual database backup
docker compose exec backend node -e "require('./src/lib/backup').runBackup()"
```

---

## Security checklist before going live

- [ ] `JWT_SECRET` is at least 64 random hex characters
- [ ] `POSTGRES_PASSWORD` is strong and unique
- [ ] `.env` is **not** committed to version control (add it to `.gitignore`)
- [ ] `NODE_ENV=production` is set
- [ ] HTTPS is configured (certificates obtained and nginx.conf updated)
- [ ] Port 443 is open in your firewall / security group
- [ ] Port 5432 (Postgres) is **not** exposed to the internet (it isn't by default — keep it that way)
- [ ] Automatic certificate renewal is configured

---

## Firewall rules (example for UFW)

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw deny 5432/tcp   # Postgres must never be publicly accessible
sudo ufw enable
```

---

## Troubleshooting

**Frontend shows "Cannot connect to server"**
Check that the backend container is healthy:
```bash
docker compose ps
docker compose logs backend
```

**Database migration errors on first start**
Usually caused by Postgres not being ready yet. The backend retries automatically; wait 30 seconds and check logs again.

**Cookie not sent / login fails after adding HTTPS**
Ensure `NODE_ENV=production` is set and the `secure` cookie flag is active.
Rebuild with `docker compose up -d --build` after any `.env` change.

**Rate limit errors during testing**
Set `NODE_ENV=development` locally — the rate limiter is bypassed in development mode.
