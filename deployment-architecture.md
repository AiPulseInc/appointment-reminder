# Deployment Architecture - Appointment Reminder System

**Last Updated**: October 31, 2025
**Deployment Model**: Public Internet SaaS Application
**Primary Hosting Provider**: Railway.app

---

## Overview

This is a **public SaaS application** accessible from the internet, NOT a local-only application. The system will be deployed to cloud infrastructure and must implement production-grade security measures.

### Key Requirements:
- ✅ Public internet access (no VPN or private network)
- ✅ Multi-tenant capable (multiple organizations)
- ✅ Production-grade security (HTTPS, secure cookies, rate limiting)
- ✅ Scalable infrastructure (database, Redis, background jobs)
- ✅ Monitoring and logging for production issues

---

## Production Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                    Internet Users                               │
│                  (Multiple Organizations)                       │
└────────────────────────────┬───────────────────────────────────┘
                             │
                             │ HTTPS
                             ▼
┌────────────────────────────────────────────────────────────────┐
│                   Cloudflare (Optional)                         │
│              - CDN for static assets                            │
│              - DDoS protection                                  │
│              - DNS management                                   │
└────────────────────────────┬───────────────────────────────────┘
                             │
                             ▼
┌────────────────────────────────────────────────────────────────┐
│                    Vercel (Frontend)                            │
│              - React application                                │
│              - Automatic SSL/TLS                                │
│              - CDN (global edge network)                        │
│              - Environment: VITE_API_URL                        │
└────────────────────────────┬───────────────────────────────────┘
                             │
                             │ HTTPS API calls with HttpOnly cookies
                             ▼
┌────────────────────────────────────────────────────────────────┐
│                 Railway (Backend Services)                      │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │  Express.js API Server                                   │ │
│  │  - REST API endpoints                                    │ │
│  │  - JWT authentication with HttpOnly cookies              │ │
│  │  - Rate limiting (express-rate-limit)                    │ │
│  │  - Security headers (Helmet.js)                          │ │
│  │  - CORS (configured for Vercel frontend)                 │ │
│  │  - Automatic SSL/TLS (Railway provides)                  │ │
│  └──────────────────────────────────────────────────────────┘ │
│                             │                                   │
│                             ├─────────────────┐                 │
│                             ▼                 ▼                 │
│  ┌─────────────────────────────┐  ┌────────────────────────┐  │
│  │  PostgreSQL Database        │  │  Redis Cache           │  │
│  │  - User accounts            │  │  - Bull job queue      │  │
│  │  - Customers                │  │  - Session storage     │  │
│  │  - Appointments             │  │  - Rate limit tracking │  │
│  │  - Reminders                │  └────────────────────────┘  │
│  │  - SMSAPI OAuth2 tokens     │                              │
│  │  - Encrypted credentials    │                              │
│  └─────────────────────────────┘                              │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │  Background Job Worker (Bull)                            │ │
│  │  - Cron job: Check reminders every 5 minutes            │ │
│  │  - Send SMS via SMSAPI                                   │ │
│  │  - Update reminder status                                │ │
│  │  - Handle OAuth2 token refresh                           │ │
│  └──────────────────────────────────────────────────────────┘ │
└────────────────────────────┬───────────────────────────────────┘
                             │
                             │ HTTPS API calls (OAuth2 + REST)
                             ▼
┌────────────────────────────────────────────────────────────────┐
│                   SMSAPI (smsapi.pl)                            │
│              - OAuth2 token management                          │
│              - SMS sending API                                  │
│              - Delivery status tracking                         │
└────────────────────────────────────────────────────────────────┘
```

---

## Railway Deployment Details

### Why Railway?

✅ **All-in-one platform**: Backend + PostgreSQL + Redis in one place
✅ **Automatic SSL/TLS**: HTTPS enabled by default
✅ **Easy deployment**: Git push to deploy
✅ **Environment variables**: Encrypted secrets management
✅ **PostgreSQL included**: Managed database with automatic backups
✅ **Redis included**: For Bull queue and caching
✅ **Reasonable pricing**: Free tier for testing, ~$5-20/month production
✅ **Built-in monitoring**: Logs, metrics, and health checks
✅ **Good performance**: Global infrastructure

### Railway Services Setup

Your Railway project will have **3 services**:

1. **Backend API** (Node.js/Express)
   - Type: Web service
   - Start command: `npm start` or `node src/index.js`
   - Port: 3000 (Railway auto-detects)
   - Healthcheck: `GET /api/health`

2. **PostgreSQL Database**
   - Type: Database service
   - Automatically provisioned
   - Connection string: `DATABASE_URL` (auto-injected)
   - Backups: Automatic daily backups

3. **Redis**
   - Type: Database service
   - Automatically provisioned
   - Connection string: `REDIS_URL` (auto-injected)
   - Used by: Bull queue for job processing

### Railway Environment Variables

Configure these in Railway dashboard for your backend service:

```env
# Automatically provided by Railway
DATABASE_URL=postgresql://...      # Auto-injected by Railway
REDIS_URL=redis://...              # Auto-injected by Railway
PORT=3000                          # Auto-detected

# You must configure these
NODE_ENV=production
JWT_SECRET=<generate-strong-secret-256-bit>
JWT_EXPIRES_IN=24h

# SMSAPI OAuth2 Credentials
SMSAPI_CLIENT_ID=<your-smsapi-client-id>
SMSAPI_CLIENT_SECRET=<your-smsapi-client-secret>
SMSAPI_REDIRECT_URI=https://your-backend.railway.app/api/auth/smsapi/callback
SMSAPI_API_URL=https://api.smsapi.pl

# CORS Configuration
FRONTEND_URL=https://your-app.vercel.app

# Reminder Settings
REMINDER_CHECK_INTERVAL=5          # minutes

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000       # 15 minutes
RATE_LIMIT_MAX_REQUESTS=5         # Max login attempts
```

### Railway Deployment Steps

#### Initial Setup:

1. **Create Railway Account**
   ```bash
   # Visit railway.app and sign up
   # Connect your GitHub account
   ```

2. **Install Railway CLI**
   ```bash
   npm install -g @railway/cli
   railway login
   ```

3. **Create New Project**
   ```bash
   cd /Users/mk/code-sandbox/appointment-reminder/backend
   railway init
   # Select: Create new project
   # Name: appointment-reminder
   ```

4. **Add PostgreSQL Database**
   ```bash
   railway add --database postgresql
   # This automatically sets DATABASE_URL
   ```

5. **Add Redis**
   ```bash
   railway add --database redis
   # This automatically sets REDIS_URL
   ```

6. **Configure Environment Variables**
   ```bash
   # Method 1: Via CLI
   railway variables set JWT_SECRET="your-secret-here"
   railway variables set SMSAPI_CLIENT_ID="your-client-id"
   railway variables set SMSAPI_CLIENT_SECRET="your-client-secret"

   # Method 2: Via Dashboard (recommended for sensitive data)
   # Visit: railway.app/project/<your-project>/variables
   ```

7. **Deploy Backend**
   ```bash
   # From backend/ directory
   railway up

   # Or connect to GitHub for automatic deployments
   railway link
   # Select your GitHub repository
   # Railway will auto-deploy on git push
   ```

8. **Run Database Migrations**
   ```bash
   # SSH into Railway service
   railway run npx prisma migrate deploy
   ```

9. **Get Backend URL**
   ```bash
   railway domain
   # Generates: https://appointment-reminder-production.up.railway.app
   # Or configure custom domain
   ```

---

## Vercel Deployment (Frontend)

### Why Vercel?

✅ **Optimized for React/Vite**: Best performance for frontend frameworks
✅ **Automatic SSL/TLS**: HTTPS enabled by default
✅ **Global CDN**: Edge network for fast loading worldwide
✅ **Zero-config deployments**: Automatic build detection
✅ **Free tier**: Generous limits for small projects
✅ **Environment variables**: Secure configuration management
✅ **Preview deployments**: Every PR gets a preview URL

### Vercel Setup Steps

1. **Create Vercel Account**
   - Visit vercel.com
   - Sign up with GitHub account

2. **Import Project**
   ```bash
   cd /Users/mk/code-sandbox/appointment-reminder/frontend

   # Install Vercel CLI
   npm install -g vercel

   # Deploy
   vercel
   # Follow prompts to link project
   ```

3. **Configure Environment Variables**
   - Go to Vercel dashboard > Project > Settings > Environment Variables
   - Add:
   ```env
   VITE_API_URL=https://appointment-reminder-production.up.railway.app/api
   ```

4. **Connect to GitHub**
   - Import GitHub repository
   - Vercel will auto-deploy on every push to main branch

5. **Configure Build Settings**
   - Framework: Vite
   - Build command: `npm run build`
   - Output directory: `dist`
   - Install command: `npm install`

6. **Get Frontend URL**
   - Vercel provides: `https://appointment-reminder.vercel.app`
   - Or configure custom domain

---

## Security Configuration

### 1. HTTPS/SSL (Automatic)

Both Railway and Vercel provide automatic SSL/TLS certificates:
- Railway: Automatic SSL for `*.railway.app` domains
- Vercel: Automatic SSL for `*.vercel.app` domains
- Custom domains: Both support automatic SSL via Let's Encrypt

### 2. CORS Configuration

**Backend (Express.js)**:

```javascript
// backend/src/index.js
const cors = require('cors');

const corsOptions = {
  origin: process.env.FRONTEND_URL || 'http://localhost:5173',
  credentials: true, // Allow cookies to be sent
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE', 'OPTIONS'],
  allowedHeaders: ['Content-Type', 'Authorization'],
  maxAge: 86400 // 24 hours
};

app.use(cors(corsOptions));
```

**Frontend (Axios)**:

```javascript
// frontend/src/services/api.js
import axios from 'axios';

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  withCredentials: true // Send cookies with requests
});

export default api;
```

### 3. Security Headers (Helmet.js)

```javascript
// backend/src/index.js
const helmet = require('helmet');

app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      scriptSrc: ["'self'"],
      imgSrc: ["'self'", "data:", "https:"],
    },
  },
  hsts: {
    maxAge: 31536000,
    includeSubDomains: true,
    preload: true
  }
}));
```

### 4. Rate Limiting

```javascript
// backend/src/middleware/rateLimiter.js
const rateLimit = require('express-rate-limit');

// General API rate limiter
const apiLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // 100 requests per window
  message: 'Too many requests, please try again later',
  standardHeaders: true,
  legacyHeaders: false,
});

// Strict limiter for authentication
const authLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 5, // 5 login attempts
  message: 'Too many login attempts, please try again later',
  skipSuccessfulRequests: true, // Don't count successful logins
});

module.exports = { apiLimiter, authLimiter };
```

### 5. HttpOnly Cookies (Critical)

**NEVER use localStorage for JWT tokens in production.**

```javascript
// backend/src/controllers/authController.js

// Login - Set HttpOnly cookie
async function login(req, res) {
  // ... validate credentials ...

  const token = jwt.sign(
    { userId: user.id, email: user.email },
    process.env.JWT_SECRET,
    { expiresIn: process.env.JWT_EXPIRES_IN || '24h' }
  );

  // Set secure HttpOnly cookie
  res.cookie('auth_token', token, {
    httpOnly: true,           // Cannot be accessed by JavaScript
    secure: process.env.NODE_ENV === 'production', // HTTPS only in production
    sameSite: 'strict',       // CSRF protection
    maxAge: 24 * 60 * 60 * 1000, // 24 hours
    path: '/'
  });

  res.json({
    success: true,
    user: { id: user.id, email: user.email, organizationName: user.organizationName }
  });
}

// Logout - Clear cookie
async function logout(req, res) {
  res.cookie('auth_token', '', {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'strict',
    maxAge: 0,
    path: '/'
  });

  res.json({ success: true });
}
```

### 6. Environment Variable Security

**Railway**:
- All environment variables are encrypted at rest
- Not visible in logs
- Accessible only to authorized team members
- Can be rotated without code changes

**Vercel**:
- Environment variables are encrypted
- Separate configs for Development/Preview/Production
- Not exposed in client-side code (VITE_ prefix controls exposure)

**Never commit these to Git**:
- `.env` files (add to .gitignore)
- API keys, secrets, passwords
- Database connection strings

---

## Database Security

### PostgreSQL on Railway

1. **Connection Security**:
   - Railway provides SSL-enabled PostgreSQL
   - Use `DATABASE_URL` with `?sslmode=require`

2. **Access Control**:
   - Database is private to Railway project by default
   - Not publicly accessible from internet
   - Only your Railway services can connect

3. **Backups**:
   - Railway provides automatic daily backups
   - Manual backups: Railway dashboard > Database > Backups

4. **Connection Pooling**:
   ```javascript
   // backend/prisma/schema.prisma
   datasource db {
     provider = "postgresql"
     url      = env("DATABASE_URL")
     // Railway handles connection pooling automatically
   }
   ```

5. **Prisma in Production**:
   ```javascript
   // backend/src/config/database.js
   const { PrismaClient } = require('@prisma/client');

   const prisma = new PrismaClient({
     log: process.env.NODE_ENV === 'development' ? ['query', 'error', 'warn'] : ['error'],
     errorFormat: 'minimal',
   });

   module.exports = prisma;
   ```

### Encrypting Sensitive Data

SMSAPI OAuth2 tokens should be encrypted in database:

```javascript
// backend/src/utils/encryption.js
const crypto = require('crypto');

const ENCRYPTION_KEY = process.env.ENCRYPTION_KEY; // 32 bytes
const IV_LENGTH = 16;

function encrypt(text) {
  const iv = crypto.randomBytes(IV_LENGTH);
  const cipher = crypto.createCipheriv('aes-256-cbc', Buffer.from(ENCRYPTION_KEY), iv);
  let encrypted = cipher.update(text);
  encrypted = Buffer.concat([encrypted, cipher.final()]);
  return iv.toString('hex') + ':' + encrypted.toString('hex');
}

function decrypt(text) {
  const parts = text.split(':');
  const iv = Buffer.from(parts.shift(), 'hex');
  const encryptedText = Buffer.from(parts.join(':'), 'hex');
  const decipher = crypto.createDecipheriv('aes-256-cbc', Buffer.from(ENCRYPTION_KEY), iv);
  let decrypted = decipher.update(encryptedText);
  decrypted = Buffer.concat([decrypted, decipher.final()]);
  return decrypted.toString();
}

module.exports = { encrypt, decrypt };
```

Usage:
```javascript
// When storing SMSAPI access token
const encryptedToken = encrypt(smsapiAccessToken);
await prisma.user.update({
  where: { id: userId },
  data: { smsapiAccessToken: encryptedToken }
});

// When retrieving
const user = await prisma.user.findUnique({ where: { id: userId } });
const accessToken = decrypt(user.smsapiAccessToken);
```

---

## Monitoring and Logging

### Railway Built-in Monitoring

1. **Logs**:
   ```bash
   # View logs in real-time
   railway logs

   # Or via dashboard
   # Visit: railway.app/project/<your-project>/logs
   ```

2. **Metrics**:
   - CPU usage
   - Memory usage
   - Network traffic
   - Database connections
   - Available in Railway dashboard

3. **Health Checks**:
   ```javascript
   // backend/src/routes/health.js
   router.get('/health', async (req, res) => {
     try {
       // Check database connection
       await prisma.$queryRaw`SELECT 1`;

       // Check Redis connection
       await redisClient.ping();

       res.json({
         status: 'healthy',
         timestamp: new Date().toISOString(),
         services: {
           database: 'connected',
           redis: 'connected'
         }
       });
     } catch (error) {
       res.status(503).json({
         status: 'unhealthy',
         error: error.message
       });
     }
   });
   ```

### Application-Level Logging

Use Winston for structured logging:

```javascript
// backend/src/utils/logger.js
const winston = require('winston');

const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  transports: [
    new winston.transports.Console({
      format: winston.format.simple()
    })
  ]
});

module.exports = logger;
```

Usage:
```javascript
const logger = require('./utils/logger');

logger.info('User logged in', { userId: user.id, email: user.email });
logger.error('SMS send failed', { error: error.message, appointmentId });
```

### Error Tracking (Optional but Recommended)

Consider adding Sentry for production error tracking:

```bash
npm install @sentry/node
```

```javascript
// backend/src/index.js
const Sentry = require('@sentry/node');

if (process.env.NODE_ENV === 'production') {
  Sentry.init({
    dsn: process.env.SENTRY_DSN,
    environment: process.env.NODE_ENV,
  });

  app.use(Sentry.Handlers.requestHandler());
  app.use(Sentry.Handlers.errorHandler());
}
```

---

## Scaling Considerations

### Current Architecture (MVP)

Single Railway service with:
- 1 Express.js instance
- Shared PostgreSQL database
- Shared Redis instance

**Good for**: 0-1000 users, 1000-5000 appointments/month

### Scaling Path (Future)

When you need more capacity:

1. **Vertical Scaling** (Railway makes this easy):
   - Increase service resources (CPU/RAM)
   - Railway dashboard > Service > Settings > Resources

2. **Horizontal Scaling** (Multiple instances):
   - Railway supports horizontal scaling
   - Add more web service replicas
   - Redis handles distributed job queue
   - PostgreSQL handles connection pooling

3. **Database Scaling**:
   - Railway provides connection pooling
   - Consider PgBouncer for more connections
   - Read replicas for heavy read workloads

4. **Redis Scaling**:
   - Upgrade Redis plan for more memory
   - Consider Redis Cluster for high availability

5. **CDN Optimization**:
   - Cloudflare in front of Vercel for additional caching
   - Cache static assets aggressively

---

## Cost Estimates

### Development/Testing (Free Tier)

**Railway**:
- Free tier: $5 credit/month
- Backend service: ~$0.50-1/month (minimal usage)
- PostgreSQL: ~$1-2/month
- Redis: ~$0.50-1/month
- **Total**: ~$3-5/month (within free tier)

**Vercel**:
- Free tier: Unlimited personal projects
- **Total**: $0/month

### Production (Paid Tier)

**Railway** (Pro Plan):
- Backend service: ~$5-10/month (2 GB RAM, 2 vCPU)
- PostgreSQL: ~$5-10/month (depends on storage)
- Redis: ~$3-5/month
- **Total**: ~$13-25/month

**Vercel** (Hobby Plan):
- Free for non-commercial projects
- Pro plan: $20/month (if needed for commercial use)

**Custom Domain**:
- Domain registration: ~$10-15/year (Namecheap, Google Domains)

**Total Monthly Cost**: ~$13-45/month depending on usage

---

## Deployment Checklist

### Pre-Deployment

- [ ] All environment variables documented in .env.example
- [ ] Security headers configured (Helmet.js)
- [ ] Rate limiting implemented on auth endpoints
- [ ] HttpOnly cookies configured (NOT localStorage)
- [ ] CORS configured with specific frontend URL
- [ ] Database migrations tested
- [ ] SMSAPI OAuth2 flow tested
- [ ] Error handling and logging implemented
- [ ] Health check endpoint created
- [ ] .gitignore includes .env, node_modules, etc.

### Railway Deployment

- [ ] Railway account created and payment method added
- [ ] Railway CLI installed
- [ ] New project created in Railway
- [ ] PostgreSQL database added
- [ ] Redis added
- [ ] All environment variables configured
- [ ] Backend service deployed
- [ ] Database migrations run
- [ ] Health check endpoint accessible
- [ ] Custom domain configured (if applicable)

### Vercel Deployment

- [ ] Vercel account created
- [ ] Project imported from GitHub
- [ ] Build settings configured
- [ ] Environment variables set (VITE_API_URL)
- [ ] Frontend deployed successfully
- [ ] Can access frontend URL
- [ ] API calls working with CORS
- [ ] Custom domain configured (if applicable)

### Post-Deployment Testing

- [ ] User registration works
- [ ] User login works (HttpOnly cookie set)
- [ ] Create customer works
- [ ] Create appointment works
- [ ] Reminders are being scheduled
- [ ] SMS sending works (test with real appointment)
- [ ] Logout works (cookie cleared)
- [ ] Rate limiting tested (try 6 failed logins)
- [ ] Mobile responsive testing
- [ ] Cross-browser testing (Chrome, Firefox, Safari)

### Monitoring Setup

- [ ] Railway logs accessible
- [ ] Error logging working (Winston/Sentry)
- [ ] Health check endpoint monitored
- [ ] Database backup schedule verified
- [ ] Alert notifications configured (Railway)

---

## Troubleshooting Common Issues

### Issue: CORS errors in production

**Symptom**: Browser console shows "CORS policy blocked"

**Solution**:
```javascript
// Ensure CORS is configured with credentials
app.use(cors({
  origin: process.env.FRONTEND_URL,
  credentials: true
}));

// Frontend must also set withCredentials
axios.create({
  baseURL: API_URL,
  withCredentials: true
});
```

### Issue: Cookies not being set

**Symptom**: Authentication works but cookies aren't saved

**Solution**:
- Ensure `sameSite` is set correctly for cross-origin requests
- For cross-domain: use `sameSite: 'none'` with `secure: true`
- For same-domain: use `sameSite: 'strict'`
- Verify HTTPS is enabled (cookies with `secure` flag require HTTPS)

### Issue: Database connection fails

**Symptom**: "Error connecting to database"

**Solution**:
```bash
# Check DATABASE_URL is set correctly
railway variables

# Test connection
railway run npx prisma db pull

# Check PostgreSQL service is running
railway status
```

### Issue: Redis connection fails

**Symptom**: Bull queue not processing jobs

**Solution**:
```bash
# Check REDIS_URL is set
railway variables

# Verify Redis is running
railway logs --service redis

# Test connection manually
railway run redis-cli -u $REDIS_URL ping
```

### Issue: Environment variables not updating

**Symptom**: Changes to environment variables not taking effect

**Solution**:
```bash
# Redeploy after changing variables
railway up --force

# Or trigger redeploy via dashboard
# Railway > Service > Deployments > Redeploy
```

### Issue: Build fails on Railway

**Symptom**: Deployment fails during npm install or build

**Solution**:
- Check `package.json` scripts are correct
- Ensure all dependencies are in `dependencies` (not `devDependencies`)
- Add `"engines": { "node": "18.x" }` to package.json
- Check Railway build logs for specific error

---

## Custom Domain Setup

### Railway Custom Domain

1. Go to Railway dashboard > Project > Settings > Domains
2. Click "Add Custom Domain"
3. Enter your domain: `api.your-domain.com`
4. Add DNS records at your domain provider:
   ```
   Type: CNAME
   Name: api
   Value: <railway-provides-this>.up.railway.app
   ```
5. Wait for DNS propagation (5-30 minutes)
6. Railway automatically provisions SSL certificate

### Vercel Custom Domain

1. Go to Vercel dashboard > Project > Settings > Domains
2. Click "Add Domain"
3. Enter your domain: `your-domain.com` or `www.your-domain.com`
4. Add DNS records at your domain provider:
   ```
   Type: A
   Name: @
   Value: 76.76.21.21
   ```
5. Vercel automatically provisions SSL certificate

**Update environment variables** after custom domains are configured:
- Railway: Update `FRONTEND_URL` to your custom Vercel domain
- Vercel: Update `VITE_API_URL` to your custom Railway domain

---

## Security Best Practices Summary

### Critical Security Requirements:

1. ✅ **HTTPS only** (Railway + Vercel provide automatically)
2. ✅ **HttpOnly cookies** (NEVER localStorage for JWT)
3. ✅ **SameSite=Strict** for CSRF protection
4. ✅ **Rate limiting** on auth endpoints (5 attempts per 15 minutes)
5. ✅ **Helmet.js** for security headers
6. ✅ **CORS** with specific origin (not wildcard *)
7. ✅ **Input validation** on all endpoints (Joi/Zod)
8. ✅ **bcrypt** for password hashing (12 rounds minimum)
9. ✅ **Encryption** for SMSAPI OAuth2 tokens
10. ✅ **Environment variables** for all secrets
11. ✅ **Logging** for security events (logins, failures, errors)
12. ✅ **Error handling** without leaking sensitive info

---

## Next Steps

1. ✅ Complete Phase 0: Project Setup
2. ✅ Implement authentication with HttpOnly cookies (see authentication-security.md)
3. ✅ Deploy to Railway (testing environment)
4. ✅ Deploy to Vercel (testing environment)
5. ✅ Test all functionality in production-like environment
6. ✅ Configure monitoring and alerts
7. ✅ Set up custom domains (optional)
8. ✅ Deploy to production

---

## Additional Resources

- **Railway Documentation**: https://docs.railway.app
- **Vercel Documentation**: https://vercel.com/docs
- **Express.js Security Best Practices**: https://expressjs.com/en/advanced/best-practice-security.html
- **OWASP Top 10**: https://owasp.org/www-project-top-ten/
- **Node.js Security Checklist**: https://blog.risingstack.com/node-js-security-checklist/

---

**Document Status**: Complete
**Review Date**: Before Phase 1 implementation
**Owner**: Development Team
