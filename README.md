═════════════════════════════════════════════════════════════════════════════════
UNIVERSAL FULL-STACK PROJECT TEMPLATE
Express.js + React + SQLite + Stripe (Optional)
═════════════════════════════════════════════════════════════════════════════════

This template works for ANY full-stack application. Customize the names/features.
Examples: Bodhi (meditation app), Domain Flipper (SaaS), NEXUS (task manager), etc.

═════════════════════════════════════════════════════════════════════════════════
PROJECT DIRECTORY STRUCTURE
═════════════════════════════════════════════════════════════════════════════════

project-name/
│
├── README.md                          # This file - overview & quick start
├── package.json                       # Root dependencies + scripts
├── .env.example                       # Environment template (copy to .env)
├── .gitignore                         # Git ignore patterns
│
├── server.js                          # Express entry point
├── Dockerfile                         # Docker image definition
├── docker-compose.yml                 # Docker Compose setup
│
├── scripts/
│   ├── initDb.js                      # Database initialization (run once)
│   └── seed.js                        # (Optional) seed sample data
│
├── src/
│   ├── db/
│   │   └── schema.sql                 # SQL schema definition
│   ├── middleware/
│   │   ├── auth.js                    # JWT authentication
│   │   └── errorHandler.js            # Error handling
│   ├── routes/
│   │   ├── auth.js                    # /api/auth/* routes
│   │   ├── data.js                    # /api/data/* routes (your main API)
│   │   └── webhook.js                 # /api/webhook/* (Stripe, etc)
│   └── utils/
│       ├── database.js                # DB helper functions
│       └── stripe.js                  # Stripe client (if using payments)
│
├── client/
│   ├── package.json                   # React dependencies
│   ├── vite.config.js                 # Vite configuration
│   ├── tailwind.config.js             # Tailwind CSS config
│   ├── postcss.config.js              # PostCSS config
│   ├── index.html                     # Entry HTML
│   ├── public/
│   │   └── favicon.ico
│   ├── src/
│   │   ├── main.jsx                   # React entry point
│   │   ├── App.jsx                    # Main app component
│   │   ├── index.css                  # Global styles (Tailwind)
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Login.jsx
│   │   │   └── [YourPages].jsx
│   │   ├── components/
│   │   │   ├── Header.jsx
│   │   │   ├── Auth.jsx
│   │   │   └── [YourComponents].jsx
│   │   ├── hooks/
│   │   │   ├── useAuth.js
│   │   │   └── useApi.js
│   │   └── utils/
│   │       ├── api.js                 # API client
│   │       └── constants.js
│   └── dist/                          # Built files (after npm run build)
│
└── docs/                              # (Optional) documentation
    ├── API.md                         # API endpoint docs
    ├── DEPLOYMENT.md                  # Deployment guides
    └── ARCHITECTURE.md                # System design

═════════════════════════════════════════════════════════════════════════════════
QUICK START (5 MINUTES)
═════════════════════════════════════════════════════════════════════════════════

LOCAL DEVELOPMENT:

1. Install Node.js 18+ from https://nodejs.org

2. Clone/create project and install:
   npm install
   cd client && npm install && cd ..

3. Initialize environment:
   cp .env.example .env
   # Edit .env with your API keys (Stripe, etc)

4. Initialize database:
   npm run db:init

5. Start development servers:
   npm run dev

   Server:   http://localhost:5000
   Client:   http://localhost:5173 (or 3000 for CRA)

DOCKER DEPLOYMENT:

docker-compose up --build

Access at http://localhost:5000

═════════════════════════════════════════════════════════════════════════════════
SETUP INSTRUCTIONS (DETAILED)
═════════════════════════════════════════════════════════════════════════════════

Step 1: Project Setup
─────────────────────

mkdir project-name && cd project-name

# Copy all files from template:
# - server.js
# - package.json
# - .env.example
# - Dockerfile
# - docker-compose.yml
# - scripts/initDb.js
# - All directory structure above

Step 2: Dependencies
────────────────────

npm install

cd client
npm install
cd ..

Step 3: Environment Configuration
──────────────────────────────────

cp .env.example .env

Edit .env:
- NODE_ENV=development
- JWT_SECRET=generate via: node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
- DATABASE=./project.db
- STRIPE_* keys (if using payments)
- API_PORT=5000
- CLIENT_URL=http://localhost:5000

Step 4: Database Initialization
────────────────────────────────

npm run db:init

Creates:
- Project database
- All required tables
- Indices for performance
- (Optional) sample data

Check with:
sqlite3 project.db ".tables"

Step 5: Local Development
──────────────────────────

npm run dev

Runs in parallel:
- Express server on port 5000
- React dev server on port 5173 (Vite) or 3000 (CRA)
- Hot reload enabled
- Source maps enabled
- CORS configured

Test:
- Frontend: http://localhost:5173
- API: http://localhost:5000/api/health
- Login: Create account at /signup

Step 6: Build for Production
─────────────────────────────

npm run build

Creates:
- client/dist/ (React production build)
- Bundled and minified
- Source maps removed
- Ready to deploy

═════════════════════════════════════════════════════════════════════════════════
DEPLOYMENT GUIDES
═════════════════════════════════════════════════════════════════════════════════

OPTION A: RAILWAY (Recommended — Most Simple)
────────────────────────────────────────────

Pros: Zero config, auto-deploys from Git, free tier, persistent storage

1. Sign up: https://railway.app

2. Create project → Connect GitHub repo

3. Railway auto-detects:
   - Node.js backend
   - package.json scripts
   - Build process

4. Add environment variables:
   Go to Variables tab, add:
   - NODE_ENV=production
   - JWT_SECRET=...
   - DATABASE=/app/data/project.db
   - STRIPE_* keys (if used)
   - CLIENT_URL=https://xxx.railway.app

5. Deploy button → Done
   
   Get live URL: https://xxx.railway.app
   Logs auto-available
   Auto-restarts on crashes
   Database persisted

Cost: Free tier = 5GB/month compute + 1GB storage

OPTION B: DOCKER (Self-Hosted)
───────────────────────────────

Pros: Full control, works anywhere (VPS, Kubernetes, home lab)

Prerequisites:
- Docker installed
- docker-compose installed

Deploy:

docker-compose up -d

This:
- Builds image from Dockerfile
- Starts container on port 5000
- Mounts persistent volume for database
- Auto-restarts on crash
- Logs available via: docker logs [container-id]

Update:

docker-compose down
docker-compose up -d --build

OPTION C: FLY.IO
─────────────────

Pros: Global deployment, competitive pricing, good performance

1. Install: curl -L https://fly.io/install.sh | sh

2. Initialize: flyctl launch

3. Add secrets:
   flyctl secrets set NODE_ENV=production
   flyctl secrets set JWT_SECRET=...
   flyctl secrets set STRIPE_*=...

4. Deploy: flyctl deploy

5. Monitor: flyctl logs

OPTION D: TRADITIONAL VPS (DigitalOcean, Linode, etc)
──────────────────────────────────────────────────────

1. Rent a $5-10/month VPS (1GB RAM minimum)

2. SSH in and install:
   - Node.js 18+
   - npm or yarn
   - SQLite
   - PM2 (process manager)
   - nginx (reverse proxy)

3. Clone repo and install:
   git clone [your-repo]
   cd project-name
   npm install
   npm run build

4. Configure nginx:
   Proxy traffic from :80 to :5000

5. Start with PM2:
   pm2 start server.js --name "project"
   pm2 startup
   pm2 save

6. Setup SSL with certbot:
   certbot certonly --standalone -d yourdomain.com

7. Point DNS to server IP

Cost: $5-15/month

═════════════════════════════════════════════════════════════════════════════════
ENVIRONMENT VARIABLES REFERENCE
═════════════════════════════════════════════════════════════════════════════════

[See .env.example for complete list]

REQUIRED:
  NODE_ENV              development | production
  PORT                  5000 (or your port)
  JWT_SECRET            Strong random string (for auth)
  DATABASE              Path to SQLite file (./project.db)
  CLIENT_URL            Frontend URL (for redirects)

OPTIONAL:
  STRIPE_SECRET_KEY     For payment processing
  STRIPE_WEBHOOK_SECRET For subscription webhooks
  STRIPE_*_PRICE_ID     Product price IDs
  SENTRY_DSN           Error tracking
  SEGMENT_KEY          Analytics
  LOG_LEVEL            debug | info | warn | error

Generate JWT_SECRET:
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"

═════════════════════════════════════════════════════════════════════════════════
ARCHITECTURE PATTERNS
═════════════════════════════════════════════════════════════════════════════════

DATABASE DESIGN
───────────────

SQLite chosen because:
✓ Zero configuration
✓ Single file (easy backup)
✓ Embedded (no separate server)
✓ Scales to 100K+ users
✓ Full ACID compliance
✓ Perfect for MVP → growth

When to add PostgreSQL:
- 100K+ concurrent users
- Complex joins across millions of rows
- Need geographic distribution
- Enterprise requirements

For now: SQLite is optimal choice.

AUTHENTICATION PATTERN
──────────────────────

Flow:
1. User registers with email + password
2. Password hashed with bcrypt (10 rounds)
3. User logs in → JWT issued
4. JWT token stored in localStorage
5. Token sent in Authorization header
6. Server verifies token with middleware
7. Route handlers get req.userId

Token lifetime: 30 days (configurable)
Refresh tokens: Optional (not implemented here)

Security:
✓ Passwords never stored plaintext
✓ JWT verified server-side
✓ CORS restricted
✓ HTTPS required in production
✓ Tokens can't be modified (signed)

API DESIGN
──────────

All endpoints return JSON:

SUCCESS (200):
{
  "data": { /* your data */ },
  "meta": { "timestamp": "2025-01-01T00:00:00Z" }
}

ERROR (4xx/5xx):
{
  "error": "Human-readable message",
  "code": "ERROR_CODE",
  "details": { /* if applicable */ }
}

Endpoints follow RESTful conventions:

GET    /api/resource          # List all
POST   /api/resource          # Create new
GET    /api/resource/:id      # Get one
PUT    /api/resource/:id      # Update
DELETE /api/resource/:id      # Delete

All protected routes require:
Authorization: Bearer [JWT_TOKEN]

FRONTEND STATE MANAGEMENT
──────────────────────────

Keep it simple:
- useState for local component state
- useContext for user/auth state
- Custom hooks (useAuth, useApi) for logic
- localStorage for persistence

Add Redux only if:
- App has 50+ components
- Complex state dependencies
- Time-travel debugging needed

For MVP: Context + custom hooks is perfect.

═════════════════════════════════════════════════════════════════════════════════
COMMON CUSTOMIZATIONS
═════════════════════════════════════════════════════════════════════════════════

CHANGE APP NAME:
1. Edit package.json "name"
2. Rename database: .env DATABASE=newname.db
3. Update Dockerfile WORKDIR (optional)
4. Update nginx config server_name (if applicable)

ADD NEW DATABASE TABLE:
1. Create in src/db/schema.sql
2. Add dbRun() call to scripts/initDb.js
3. Create helper in src/utils/database.js
4. Add routes in src/routes/

ADD NEW API ENDPOINT:
1. Create route file: src/routes/newfeature.js
2. Add to server.js: app.use('/api/newfeature', require('./src/routes/newfeature'))
3. Implement controller logic
4. Create React hook in client/src/hooks/useNewFeature.js
5. Use in component

CHANGE AUTH METHOD:
Current: Email/password + JWT
Options:
- OAuth 2.0 (GitHub, Google)
- Magic links (email)
- WebAuthn (biometric)
- API keys (for bots)

Each requires changes in:
- src/routes/auth.js (backend)
- client/src/components/Auth.jsx (frontend)

ADD PAYMENTS (Stripe):
1. Uncomment Stripe code in server.js
2. Create products in Stripe Dashboard
3. Add STRIPE_* keys to .env
4. Configure webhook URL
5. Add subscription UI in React

Add to shopping cart:
- client/src/routes/checkout.js
- client/src/components/SubscriptionTier.jsx
- src/routes/webhook.js (Stripe events)

═════════════════════════════════════════════════════════════════════════════════
MONITORING & DEBUGGING
═════════════════════════════════════════════════════════════════════════════════

LOCAL DEVELOPMENT:

Check server health:
curl http://localhost:5000/api/health

Check database:
sqlite3 project.db
  .tables
  .schema users
  SELECT COUNT(*) FROM users;

Check logs:
npm run dev shows all logs
(Both server and client output visible)

Browser DevTools:
F12 → Network tab (API calls)
F12 → Console tab (JS errors)
F12 → Application tab (localStorage, tokens)

PRODUCTION:

Railway:
- View logs in dashboard
- Metrics tab shows CPU/memory
- Logs tab shows errors + access logs

Docker:
docker logs [container-id]
docker logs -f [container-id]  # Follow logs

Fly.io:
flyctl logs
flyctl logs -f

Add error tracking (recommended):

Sentry.io (free tier):
1. Create account
2. Get SENTRY_DSN
3. Add to .env
4. server.js: import Sentry, configure
5. Auto-captures errors + context

═════════════════════════════════════════════════════════════════════════════════
PERFORMANCE OPTIMIZATION
═════════════════════════════════════════════════════════════════════════════════

DATABASE:
✓ Add indices to frequently queried columns
✓ Use EXPLAIN QUERY PLAN to analyze
✓ Batch inserts when possible
✓ Implement pagination (limit + offset)

API:
✓ Gzip compression enabled (Express middleware)
✓ Cache responses with ETag headers
✓ Implement rate limiting (prevent abuse)
✓ Return only needed fields (not *)

FRONTEND:
✓ Code splitting (lazy load routes)
✓ Image optimization (WebP, compression)
✓ CSS/JS minification (Vite does automatically)
✓ Remove unused dependencies

Add caching:
- Redis (for session store)
- Cloudflare (CDN)
- Browser cache headers

═════════════════════════════════════════════════════════════════════════════════
BACKUP & DISASTER RECOVERY
═════════════════════════════════════════════════════════════════════════════════

DATABASE BACKUP:

SQLite is single file:
cp project.db project.db.backup

Automated backup (production):
- Railway: Auto-backups included
- Docker: Mount volume to backup location
- VPS: Cron job: 0 2 * * * cp /app/project.db /backup/project-$(date +%Y%m%d).db

Cloud backup:
- Upload to S3 daily
- Use AWS Backup service
- Store in separate region

Test recovery:
- Actually restore a backup once/month
- Verify data is usable
- Don't assume backups work until tested

DISASTER RECOVERY PLAN:

1. Server down?
   - Switch to backup server
   - Point DNS to new IP
   - Restore database from backup
   - Expected downtime: 5-15 minutes

2. Database corrupted?
   - Stop server
   - Restore from most recent backup
   - Verify integrity with PRAGMA integrity_check
   - Restart server

3. Complete data loss?
   - Already backed up to S3/cloud
   - Restore from cloud
   - Restore to new server
   - Expected recovery time: 1-2 hours

═════════════════════════════════════════════════════════════════════════════════
SCALING STRATEGY
═════════════════════════════════════════════════════════════════════════════════

PHASE 1: MVP (0-1K users)
Current setup works perfectly
- Single server handles all traffic
- SQLite adequate
- One container or simple VPS
- Cost: $0-10/month

PHASE 2: Growth (1K-10K users)
Keep current architecture
- Monitor resource usage
- Add caching layer if needed
- Optimize queries
- Still on single server
- Cost: $10-50/month

PHASE 3: Scale (10K-100K users)
Consider upgrades:
- Migrate to PostgreSQL (more robust)
- Add Redis for caching
- Split server into 3-4 instances
- Load balance with nginx/CloudFlare
- Separate database server
- Cost: $100-500/month

PHASE 4: Enterprise (100K+ users)
Full infrastructure:
- Kubernetes cluster
- Managed PostgreSQL
- Elasticsearch for search
- Redis cluster
- CDN for static assets
- Multiple regions
- Cost: $1K-10K+/month

For now: Build with PHASE 1 in mind. When you hit PHASE 2 limits, simply migrate database to PostgreSQL (SQL syntax is identical, minimal code changes).

═════════════════════════════════════════════════════════════════════════════════
TROUBLESHOOTING
═════════════════════════════════════════════════════════════════════════════════

"Cannot find module 'express'"
→ npm install (dependencies not installed)

"Port 5000 already in use"
→ Change PORT in .env
→ Or kill process: lsof -ti:5000 | xargs kill -9

"Database is locked"
→ Close other connections to .db file
→ Restart server
→ (Rare in SQLite with proper connection handling)

"JWT token invalid"
→ Check JWT_SECRET matches between .env and code
→ Verify token format: "Bearer [token]"
→ Token may have expired (30 days)

"CORS error"
→ Check CLIENT_URL in .env
→ Verify CORS middleware configured in server.js
→ Check Authorization header format

"React component not rendering"
→ Check browser console for errors (F12)
→ Verify API endpoint returns data
→ Check component useEffect dependencies

"Build fails: Command not found"
→ cd client && npm install (install client deps)
→ Ensure you're in root directory

"Docker container exits"
→ docker logs [container-id] (see actual error)
→ Check environment variables
→ Verify database file has write permissions

═════════════════════════════════════════════════════════════════════════════════
USEFUL COMMANDS
═════════════════════════════════════════════════════════════════════════════════

Development:
npm run dev              Start both server + client
npm run server          Start Express only
npm run client          Start React dev only

Building:
npm run build           Create production build

Database:
npm run db:init         Initialize/reset database
sqlite3 project.db      Open database shell

Docker:
docker build .          Build image manually
docker-compose up -d    Start in background
docker-compose down     Stop containers
docker logs -f [id]     Watch logs

Utilities:
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
                        Generate random secret

═════════════════════════════════════════════════════════════════════════════════
PROJECT CHECKLIST (Before Launch)
═════════════════════════════════════════════════════════════════════════════════

Code Quality:
☐ No console.log statements in production code
☐ Error handling on all API routes
☐ Input validation on forms
☐ No secrets in code (all in .env)
☐ No hardcoded URLs/IPs

Security:
☐ HTTPS enabled (in production)
☐ CORS properly configured
☐ JWT_SECRET is strong
☐ Database backups working
☐ No SQL injection vulnerabilities
☐ Rate limiting on auth endpoints
☐ Password hashing verified

Performance:
☐ Database indices on lookup columns
☐ Frontend bundle size < 500KB
☐ API response time < 500ms
☐ Database queries optimized (checked EXPLAIN)

Testing:
☐ Can sign up + login
☐ Can perform main action (your feature)
☐ Can log out
☐ Database data persists after restart
☐ Docker build succeeds
☐ Docker app runs + accessible

Deployment:
☐ Environment variables set in production
☐ Database initialized on new server
☐ Logs visible in production
☐ Error tracking configured
☐ Domain points to server
☐ HTTPS certificate valid
☐ Backups scheduled

Monitoring:
☐ Know how to check server health
☐ Know how to view logs
☐ Know how to restart if needed
☐ Error tracking alerts configured
☐ Daily backup verification

═════════════════════════════════════════════════════════════════════════════════
NEXT STEPS (After Launch)
═════════════════════════════════════════════════════════════════════════════════

First Week:
- Monitor for errors
- Check database growth
- Gather user feedback
- Fix critical bugs

First Month:
- Optimize slow queries
- Add analytics
- Plan v1.1 features
- Grow user base

Three Months:
- Review monetization (if applicable)
- Plan scaling
- Consider PostgreSQL migration
- Build roadmap

═════════════════════════════════════════════════════════════════════════════════
SUPPORT & RESOURCES
═════════════════════════════════════════════════════════════════════════════════

Documentation:
- Express.js: https://expressjs.com
- React: https://react.dev
- Vite: https://vitejs.dev
- SQLite: https://sqlite.org/docs.html
- Stripe: https://stripe.com/docs (if using payments)

Hosting:
- Railway: https://railway.app
- Fly.io: https://fly.io
- DigitalOcean: https://digitalocean.com

Tools:
- SQLite Browser: https://sqlitebrowser.org
- Postman: https://postman.com (API testing)
- VS Code: https://code.visualstudio.com

═════════════════════════════════════════════════════════════════════════════════
