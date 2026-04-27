**FRSS CMS — Release v2 Parallel Side-by-Side Deployment Runbook & Checklist**  
**Date**: 2026-04-27  
**Branch**: `release/v2`  
**Goal**: Deploy v2 **without touching** the live app (`/var/www/cms-app` / `cms-app` / `cms_db`).  
**Target**:
- **Live (unchanged)**: `/var/www/cms-app`, PM2 `cms-app`, DB `cms_db`
- **v2 (new)**: `/var/www/cms-app-v2`, PM2 `cms-app-v2`, DB `cms_db_v2`, port **3010**

**Important Notes**
- The destructive migration (`20260315100000_drop_player_attachment_filedata`) is irreversible → the base64-to-filescript **must** run first and return **0** rows.
- PgBouncer is **not installed** yet. It is **optional but highly recommended** for v2 (transaction mode + Prisma). You can add it **after** v2 is running and stable.
- All commands below are copy-paste ready. Run them in order.

---

### PRE-DEPLOYMENT CHECKLIST (complete before starting)

- [ ] Production backup of `cms_db` exists and is readable (`pg_restore --list`)
- [ ] `/var/www/cms-app/uploads/` has been snapshotted
- [ ] You have **sudo** access (required for DB clone + PgBouncer later)
- [ ] Server has enough disk space (`df -h /var/www` and `/home`)
- [ ] Maintenance window communicated (if you plan to switch traffic later)

---

### PHASE 1 — Prepare Database Copy (cms_db_v2)

```bash
# 1. Terminate active connections to cms_db (if needed)
sudo -u postgres psql -c "
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE datname = 'cms_db' AND pid <> pg_backend_pid();
"

# 2. Clone the database
sudo -u postgres psql -c "
CREATE DATABASE cms_db_v2 WITH TEMPLATE cms_db OWNER cmsuser_v2;
"

# 3. Verify
sudo -u postgres psql -lqt | grep cms_db_v2
```

**Checklist**
- [ ] `cms_db_v2` appears in the list above

---

### PHASE 2 — Create v2 Runtime Directory

```bash
sudo mkdir -p /var/www/cms-app-v2
sudo rsync -a /var/www/cms-app/ /var/www/cms-app-v2/
sudo chown -R cms-app:cms-app /var/www/cms-app-v2
```

---

### PHASE 3 — Switch v2 code to release/v2

```bash
sudo su - cms-app
cd /var/www/cms-app-v2

git fetch origin
git checkout release/v2
git pull origin release/v2

git log --oneline -3
```

---

### PHASE 4 — Configure v2 .env (port 3010 + cms_db_v2)

```bash
cd /var/www/cms-app-v2

# Review current env (for your reference)
grep -E '^(PORT|DATABASE_URL|DIRECT_URL|APP_URL|NEXTAUTH_URL)=' .env

# Update/create the required keys (edit with nano or vim)
cat << 'EOF' > .env.v2
PORT=3010
DATABASE_URL="postgresql://cmsuser_v2:Amahoro2026User@localhost:5432/cms_db_v2?schema=public"
DIRECT_URL="postgresql://cmsuser_v2:Amahoro2026User@localhost:5432/cms_db_v2?schema=public"
APP_URL=http://YOUR_SERVER_IP:3010
NEXTAUTH_URL=http://YOUR_SERVER_IP:3010
# Add any other keys from .env.release-v2 here
EOF

# Merge with existing .env (safest way)
cat .env.v2 >> .env
rm .env.v2

# Final check
grep -E '^(PORT|DATABASE_URL|DIRECT_URL|APP_URL|NEXTAUTH_URL)=' .env
```

**Replace `YOUR_SERVER_IP`** with your actual server IP.

---

### PHASE 5 — Migrate Base64 → Filesystem (critical!)

```bash
cd /var/www/cms-app-v2

npm ci --omit=dev
npx tsx scripts/migrate-base64-to-files.ts

# VERIFY — must be 0
psql -h localhost -U cmsuser_v2 -d cms_db_v2 \
  -c 'SELECT COUNT(*) FROM "PlayerAttachment" WHERE "fileData" IS NOT NULL AND "filePath" IS NULL;'
```

**Checklist**
- [ ] Output = `0`

---

### PHASE 6 — Build + Apply Migrations

```bash
cd /var/www/cms-app-v2

npm run build

DATABASE_URL="postgresql://cmsuser_v2:Amahoro2026User@localhost:5432/cms_db_v2" \
  npx prisma migrate deploy

npx prisma migrate status
```

---

### PHASE 7 — Start v2 PM2 App

```bash
cd /var/www/cms-app-v2

pm2 start npm --name cms-app-v2 -- start
pm2 save

pm2 status
pm2 logs cms-app-v2 --lines 30
```

---

### PHASE 8 — Smoke Tests (run these immediately)

```bash
# 1. Port listening
ss -ltnp | grep 3010

# 2. Health checks
curl -s http://localhost:3010/api/health | jq .
curl -s http://localhost:3010/api/health/db | jq .

# 3. Quick DB check
psql -h localhost -U cmsuser_v2 -d cms_db_v2 \
  -c '\d "PlayerAttachment"' | grep filePath

# 4. Manual browser checks (open these URLs)
# http://YOUR_SERVER_IP:3010
# Login → School admin dashboard
# Player attachment upload + download
# Admin metrics panel
# Email management panel
```

**Checklist**
- [ ] Health checks return `{"status":"ok"}`
- [ ] `filePath` column exists and `fileData` column is gone
- [ ] Login, dashboard, attachments, metrics, emails all work on port 3010

---

### OPTIONAL: PgBouncer Setup (recommended for production v2)

After v2 is stable, run this **once** (requires sudo):

```bash
# 1. Install
sudo apt update && sudo apt install -y pgbouncer

# 2. Config (already prepared for cms_db_v2)
sudo tee /etc/pgbouncer/pgbouncer.ini > /dev/null << 'EOF'
[databases]
cms_db_v2 = host=127.0.0.1 port=5432 dbname=cms_db_v2

[pgbouncer]
listen_port         = 6432
listen_addr         = 127.0.0.1
auth_type           = scram-sha-256
auth_file           = /etc/pgbouncer/userlist.txt
pool_mode           = transaction
max_client_conn     = 200
default_pool_size   = 20
reserve_pool_size   = 5
reserve_pool_timeout = 3
server_idle_timeout = 600
client_idle_timeout = 0
log_connections     = 0
log_disconnections  = 0
log_pooler_errors   = 1
stats_period        = 60
EOF

# 3. Userlist (copy the SCRAM hash from PostgreSQL)
sudo -u postgres psql -d cms_db_v2 -c "SELECT rolname, rolpassword FROM pg_authid WHERE rolname = 'cmsuser_v2';"
# Paste the full SCRAM-SHA-256 string into the file below:
sudo tee /etc/pgbouncer/userlist.txt > /dev/null << 'EOF'
"cmsuser_v2" "SCRAM-SHA-256$...paste-the-full-hash-here..."
EOF

sudo chown postgres:postgres /etc/pgbouncer/userlist.txt
sudo chmod 600 /etc/pgbouncer/userlist.txt

# 4. Start PgBouncer
sudo systemctl enable --now pgbouncer
sudo systemctl status pgbouncer
```

**Update v2 .env** (after PgBouncer is running):

```bash
cd /var/www/cms-app-v2
# Change DATABASE_URL to:
DATABASE_URL="postgresql://cmsuser_v2:Amahoro2026User@127.0.0.1:6432/cms_db_v2?pgbouncer=true&connection_limit=1&schema=public"
# DIRECT_URL stays on port 5432 (for migrations only)
pm2 restart cms-app-v2 --update-env
```

---

### ROLLBACK (v2 only — live app untouched)

```bash
pm2 stop cms-app-v2 && pm2 delete cms-app-v2
sudo -u postgres psql -c 'DROP DATABASE IF EXISTS cms_db_v2;'
sudo rm -rf /var/www/cms-app-v2
```

---

### POST-DEPLOYMENT

- Monitor `pm2 logs cms-app-v2` for 24 h
- Test uploads thoroughly (the base64 issue should be resolved)
- When ready to go live: update reverse proxy / load balancer to point to port 3010 (or keep both running)
- Delete old backups after 7 days if stable

**You now have a fully isolated v2 instance ready for testing.**  
Run the phases above in order and paste any error output if something fails.
