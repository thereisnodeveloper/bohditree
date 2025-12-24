═════════════════════════════════════════════════════════════════════════════════
UNIVERSAL DEPLOYMENT GUIDE
Express + React + SQLite Full-Stack Applications
═════════════════════════════════════════════════════════════════════════════════

This guide works for ANY full-stack project following the project-template structure.

═════════════════════════════════════════════════════════════════════════════════
DEPLOYMENT OPTIONS (Choose One)
═════════════════════════════════════════════════════════════════════════════════

OPTION 1: RAILWAY.APP (Recommended for Simplicity)
───────────────────────────────────────────────────

Best for: Teams, rapid iteration, zero ops overhead
Cost: $5-50/month (pay-as-you-go, free tier available)
Setup time: 5 minutes
Scaling: Automatic

Pros:
  ✓ Zero configuration required
  ✓ Auto-deploys from GitHub
  ✓ Automatic SSL/HTTPS
  ✓ Database persistence included
  ✓ Environment variables UI
  ✓ Logs accessible in dashboard
  ✓ Can scale to millions of users
  ✓ Excellent documentation

Cons:
  ✗ Less control than self-hosted
  ✗ Vendor lock-in
  ✗ Cold starts possible (milliseconds)

Step-by-Step:

1. Sign up: https://railway.app (GitHub auth recommended)

2. Create new project → Connect GitHub repo

3. Railway auto-detects:
   - Node.js + package.json
   - Runs: npm install && npm run build && npm start
   - Exposes: Port 5000

4. Add environment variables:
   - Click "Variables" tab
   - Add each from .env.example:
     NODE_ENV=production
     JWT_SECRET=[generate new]
     DATABASE=/app/data/project.db
     etc.

5. Create persistent volume for database:
   - Settings → Volumes
   - Add mount: /app/data
   - This survives restarts

6. Deploy:
   - Push to GitHub → Automatic deploy
   - Or click Deploy button

7. Get live URL:
   - You'll see: https://project-name-production-xxxx.railway.app
   - Custom domain: Settings → Domain

Test deployment:
  curl https://your-domain.com/api/health

OPTION 2: DOCKER (Self-Hosted / Kubernetes)
─────────────────────────────────────────────

Best for: Full control, VPS/dedicated server, Kubernetes
Cost: $5-20/month (basic VPS)
Setup time: 30 minutes
Scaling: Manual or orchestrated

Pros:
  ✓ Complete control
  ✓ Works anywhere (VPS, Kubernetes, home lab)
  ✓ No vendor lock-in
  ✓ Predictable performance
  ✓ Easy versioning

Cons:
  ✗ Manage infrastructure yourself
  ✗ Backups and monitoring your responsibility
  ✗ Scaling requires work

Step-by-Step:

1. Get a VPS ($5-20/month):
   - DigitalOcean (https://digitalocean.com)
   - Linode (https://linode.com)
   - Vultr (https://vultr.com)
   - Others: AWS EC2, Azure, GCP

2. SSH into VPS and install Docker:
   curl -fsSL https://get.docker.com -o get-docker.sh
   sudo sh get-docker.sh
   sudo usermod -aG docker $USER

3. Install docker-compose:
   sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
   sudo chmod +x /usr/local/bin/docker-compose

4. Clone your repo:
   git clone [your-repo]
   cd project-name

5. Setup environment:
   cp .env.example .env
   # Edit with your values

6. Start application:
   docker-compose up -d
   
   Logs:
   docker-compose logs -f

7. Setup reverse proxy (optional but recommended):
   Install nginx:
   sudo apt install nginx
   
   Create /etc/nginx/sites-available/project:
   
   server {
     listen 80;
     server_name yourdomain.com;
     
     location / {
       proxy_pass http://localhost:5000;
       proxy_set_header Host $host;
       proxy_set_header X-Real-IP $remote_addr;
     }
   }
   
   Enable and restart:
   sudo ln -s /etc/nginx/sites-available/project /etc/nginx/sites-enabled/
   sudo systemctl restart nginx

8. Setup SSL (free with certbot):
   sudo apt install certbot python3-certbot-nginx
   sudo certbot --nginx -d yourdomain.com
   
   Auto-renews every 90 days

9. Setup backups (automated):
   Create backup script: backup.sh
   
   #!/bin/bash
   BACKUP_DIR="/backups"
   DATE=$(date +%Y%m%d_%H%M%S)
   cp /data/project.db $BACKUP_DIR/project-$DATE.db
   
   Schedule with cron:
   0 2 * * * /path/to/backup.sh

Updates:

docker-compose down
git pull origin main
docker-compose up --build -d

Monitoring:

docker-compose logs -f
df -h  # Check disk space
free -h  # Check memory

OPTION 3: FLY.IO
──────────────────

Best for: Global deployment, edge computing
Cost: $3/month minimum
Setup time: 10 minutes
Scaling: Automatic

Pros:
  ✓ Deploy to multiple regions
  ✓ Low latency globally
  ✓ Integrated Postgres (if needed)
  ✓ Simple CLI

Cons:
  ✗ Smaller community than Railway
  ✗ Cold starts on free tier

Step-by-Step:

1. Install flyctl:
   curl -L https://fly.io/install.sh | sh

2. Sign up:
   flyctl auth signup

3. Initialize app:
   flyctl launch
   (Choose region, etc)

4. Set secrets:
   flyctl secrets set JWT_SECRET=...
   flyctl secrets set DATABASE=/app/data/project.db

5. Deploy:
   flyctl deploy

6. Get URL:
   flyctl open

7. Logs:
   flyctl logs
   flyctl logs -f

OPTION 4: TRADITIONAL VPS + PM2
─────────────────────────────────

Best for: Learning, maximum flexibility, legacy systems
Cost: $5-15/month
Setup time: 1 hour
Scaling: Manual

Pros:
  ✓ Maximum control
  ✓ Cheapest option
  ✓ Works with any Linux VPS

Cons:
  ✗ Most manual work
  ✗ Must manage updates, security
  ✗ Process management required

Step-by-Step:

1. SSH into VPS

2. Install Node.js 18+:
   curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
   sudo apt install nodejs

3. Install PM2 (process manager):
   sudo npm install -g pm2

4. Clone repo:
   git clone [your-repo]
   cd project-name

5. Install dependencies:
   npm install
   npm run build

6. Create .env with production values

7. Start with PM2:
   pm2 start server.js --name "project"
   pm2 startup  # Auto-start on reboot
   pm2 save

8. Setup nginx (reverse proxy):
   [See Docker section above]

9. SSL with certbot:
   [See Docker section above]

═════════════════════════════════════════════════════════════════════════════════
DATABASE BACKUP & DISASTER RECOVERY
═════════════════════════════════════════════════════════════════════════════════

AUTOMATED BACKUPS:

Railway:
  ✓ Built-in (check Projects → Settings)

Docker/VPS (Cron):
  Create backup script:
  
  #!/bin/bash
  BACKUP_DIR=/backups/$(date +%Y-%m-%d)
  mkdir -p $BACKUP_DIR
  cp /app/data/project.db $BACKUP_DIR/project-$(date +%H%M%S).db
  find /backups -type d -mtime +30 -exec rm -rf {} \;  # Keep 30 days
  
  Add to crontab:
  0 2 * * * /path/to/backup.sh

Cloud Backup (S3):
  aws s3 cp /app/data/project.db s3://my-backups/project-$(date +%s).db

DISASTER RECOVERY PROCEDURE:

If database corrupted:
  1. Stop server: docker-compose down
  2. Restore from backup: cp /backups/project-YYYYMMDD.db /app/data/project.db
  3. Verify: sqlite3 /app/data/project.db "PRAGMA integrity_check;"
  4. Start: docker-compose up -d

If server down:
  1. Spin up new server
  2. Install Docker
  3. Clone repo
  4. Copy database from backup to /app/data/
  5. docker-compose up -d

TEST YOUR BACKUPS:
  - Monthly: Restore backup to test environment
  - Actually verify data is usable
  - Don't assume backups work until tested

═════════════════════════════════════════════════════════════════════════════════
CUSTOM DOMAIN SETUP
═════════════════════════════════════════════════════════════════════════════════

1. Register domain:
   - Namecheap, GoDaddy, Google Domains, Porkbun

2. Update A record to point to your server:
   - Type: A
   - Name: @ (or www)
   - Value: Your server IP (Railway gives you a URL, CNAME record instead)

3. Setup SSL:
   - Railway: Automatic
   - VPS: certbot (above)
   - Docker: certbot in container

4. Test:
   curl https://yourdomain.com/api/health

═════════════════════════════════════════════════════════════════════════════════
MONITORING & ALERTING
═════════════════════════════════════════════════════════════════════════════════

Uptime Monitoring:

Free options:
  - Uptime Robot (https://uptimerobot.com)
  - Better Stack (https://betterstack.com)
  - Ping-Pong (https://ping-pong.net)

Setup:
  1. Add health check endpoint: GET /api/health
  2. Monitor every 5 minutes
  3. Alert via email/Slack if down

Error Tracking:

Free options:
  - Sentry.io (free tier)
  - Rollbar (free tier)
  - Honeybadger (free tier)

Setup:
  1. Create account
  2. Get DSN
  3. Add to .env: SENTRY_DSN=...
  4. In server.js:
     import Sentry from '@sentry/node';
     Sentry.init({ dsn: process.env.SENTRY_DSN });
  5. Automatic error reporting

Analytics:

  - Google Analytics (free)
  - Plausible Analytics (simple, no tracking)
  - Fathom (privacy-focused)

═════════════════════════════════════════════════════════════════════════════════
PERFORMANCE OPTIMIZATION
═════════════════════════════════════════════════════════════════════════════════

Database:
  - Add indices to frequently queried columns
  - Use EXPLAIN QUERY PLAN for analysis
  - Implement pagination (don't return 10K rows)
  - Consider caching with Redis at scale

Backend:
  - Enable gzip compression
  - Set cache headers (ETag, Last-Modified)
  - Implement rate limiting
  - Use CDN for static assets

Frontend:
  - Code splitting (lazy load routes)
  - Image optimization (WebP, compression)
  - Minification (Vite does automatically)
  - Remove unused dependencies

Monitor:

  Railway: Metrics tab
  VPS: top, htop, df -h
  Docker: docker stats

═════════════════════════════════════════════════════════════════════════════════
SCALING STRATEGY
═════════════════════════════════════════════════════════════════════════════════

PHASE 1: MVP (0-1K users)
  Current setup adequate
  Cost: $0-10/month

PHASE 2: Growth (1K-10K users)
  Monitor resource usage
  Optimize queries
  Add caching if needed
  Still single server
  Cost: $10-50/month

PHASE 3: Scale (10K-100K users)
  Consider upgrades:
  - Migrate to PostgreSQL
  - Add Redis cache layer
  - Load balance (Cloudflare)
  - Separate database server
  Cost: $100-500/month

PHASE 4: Enterprise (100K+ users)
  Full infrastructure:
  - Kubernetes cluster
  - Managed database
  - Elasticsearch
  - Redis cluster
  - Global CDN
  Cost: $1K+/month

═════════════════════════════════════════════════════════════════════════════════
TROUBLESHOOTING DEPLOYMENTS
═════════════════════════════════════════════════════════════════════════════════

"Port already in use"
→ Change PORT in .env

"Database locked"
→ Restart server: docker-compose restart

"CORS errors"
→ Check CLIENT_URL in .env

"Build fails"
→ Check: npm install, npm run build locally first

"Application crashes on startup"
→ Check logs: docker logs [container-id]

"Static files not served"
→ Ensure npm run build ran
→ Check client/dist/ exists

"404 on /api/health"
→ Server may not be running
→ Check: docker ps

═════════════════════════════════════════════════════════════════════════════════
MAINTENANCE CHECKLIST
═════════════════════════════════════════════════════════════════════════════════

Weekly:
  ☐ Check logs for errors
  ☐ Verify backups run
  ☐ Monitor disk space

Monthly:
  ☐ Test backup restoration
  ☐ Review resource usage
  ☐ Check for security updates

Quarterly:
  ☐ Update dependencies
  ☐ Review performance metrics
  ☐ Plan scaling if needed

═════════════════════════════════════════════════════════════════════════════════
