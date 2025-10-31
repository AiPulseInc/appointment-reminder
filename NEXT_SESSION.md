# Next Session Guide - Appointment Reminder System

**Last Updated**: October 31, 2025
**Current Phase**: Planning Complete → Ready for Phase 0 (Project Setup)
**Estimated Time for Phase 0**: 1 week part-time OR 2-3 days full-time

---

## Quick Status Summary

✅ **Completed**: All planning documentation
➡️ **Next Phase**: Phase 0 - Project Setup
🎯 **Goal**: Initialize project structure and development environment

---

## Immediate Next Steps (Priority Order)

### 1. Initialize Git Repository
**Priority**: HIGHEST
**Estimated Time**: 5 minutes

```bash
cd /Users/mk/code-sandbox/appointment-reminder
git init
git add .
git commit -m "Initial commit: Planning documentation

- Add MVP functions and features list
- Add user stories with acceptance criteria
- Add 8-week development plan
- Add architecture decision document (chose traditional backend)
- Add future features roadmap
- Add SMSAPI integration documentation
- Add CLAUDE.md for project context
- Add Postman collection for SMSAPI testing

Planning phase complete. Ready for Phase 0: Project Setup."
```

**Why First**: Preserve all planning work and enable version control from the start.

---

### 2. Reorganize Project Structure
**Priority**: HIGH
**Estimated Time**: 10 minutes

Current structure:
```
appointment-reminder/
├── *.md files (planning docs)
└── SMSAPI.postman_collection.json
```

Target structure:
```
appointment-reminder/
├── backend/              # To be created
├── frontend/             # To be created
├── docs/                 # Move all planning docs here
│   ├── mvp-functions.md
│   ├── user-stories.md
│   ├── development-plan.md
│   ├── architecture-decision.md
│   ├── future-features.md
│   ├── smsapi-api.md
│   ├── SESSION_LOG.md
│   └── NEXT_SESSION.md
├── CLAUDE.md            # Keep at root
├── README.md            # To be created
├── .gitignore           # To be created
└── SMSAPI.postman_collection.json  # Keep at root for easy access
```

**Commands**:
```bash
cd /Users/mk/code-sandbox/appointment-reminder
mkdir -p backend frontend docs
mv mvp-functions.md user-stories.md development-plan.md architecture-decision.md future-features.md smsapi-api.md SESSION_LOG.md NEXT_SESSION.md docs/
git add .
git commit -m "Reorganize: Move planning docs to docs/ folder"
```

---

### 3. Create .gitignore
**Priority**: HIGH
**Estimated Time**: 2 minutes

**File**: `/Users/mk/code-sandbox/appointment-reminder/.gitignore`

```gitignore
# Dependencies
node_modules/
npm-debug.log*
yarn-debug.log*
yarn-error.log*
package-lock.json
yarn.lock

# Environment variables
.env
.env.local
.env.*.local

# IDE
.vscode/
.idea/
*.swp
*.swo
*~
.DS_Store

# Build outputs
dist/
build/
*.log

# Database
*.sqlite
*.db

# Testing
coverage/

# Misc
.cache/
tmp/
temp/
```

---

### 4. Initialize Backend Project
**Priority**: HIGH
**Estimated Time**: 30 minutes

**Location**: `/Users/mk/code-sandbox/appointment-reminder/backend/`

#### Commands:
```bash
cd /Users/mk/code-sandbox/appointment-reminder/backend
npm init -y
```

#### Install Dependencies:
```bash
# Core dependencies
npm install express dotenv cors
npm install @prisma/client
npm install jsonwebtoken bcryptjs
npm install axios
npm install bull redis
npm install joi

# Security dependencies (CRITICAL for public internet)
npm install helmet cookie-parser express-rate-limit

# Dev dependencies
npm install -D nodemon prisma
npm install -D @types/node @types/express @types/jsonwebtoken @types/bcryptjs
```

#### Create Backend Structure:
```
backend/
├── src/
│   ├── config/          # Configuration files
│   ├── controllers/     # Route controllers
│   ├── middleware/      # Auth, error handling, etc.
│   ├── models/          # Prisma models
│   ├── routes/          # API routes
│   ├── services/        # Business logic (SMSAPI, reminder processing)
│   ├── utils/           # Helper functions
│   ├── jobs/            # Bull queue job processors
│   └── index.js         # Entry point
├── prisma/
│   └── schema.prisma    # Database schema
├── .env.example
├── .env                 # (gitignored)
└── package.json
```

#### Create .env.example:
```env
# Server Configuration
PORT=3000
NODE_ENV=development

# Database (Railway auto-provides in production)
DATABASE_URL=postgresql://user:password@localhost:5432/appointment_reminder

# Redis (Railway auto-provides in production)
REDIS_URL=redis://localhost:6379

# JWT Authentication (GENERATE STRONG SECRET IN PRODUCTION)
JWT_SECRET=your-super-secret-256-bit-jwt-key-change-this-in-production
JWT_EXPIRES_IN=24h

# CORS Configuration
FRONTEND_URL=http://localhost:5173

# SMSAPI OAuth2
SMSAPI_CLIENT_ID=your_smsapi_client_id
SMSAPI_CLIENT_SECRET=your_smsapi_client_secret
SMSAPI_REDIRECT_URI=http://localhost:3000/api/auth/smsapi/callback
SMSAPI_API_URL=https://api.smsapi.pl

# SMSAPI Settings
SMSAPI_SENDER_NAME=Test
SMSAPI_DEFAULT_ENCODING=utf-8

# Reminder Cron
REMINDER_CHECK_INTERVAL=5

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=5

# PRODUCTION VALUES (update when deploying to Railway):
# NODE_ENV=production
# FRONTEND_URL=https://your-app.vercel.app
# SMSAPI_REDIRECT_URI=https://your-backend.railway.app/api/auth/smsapi/callback
# DATABASE_URL and REDIS_URL will be auto-injected by Railway
```

#### Update package.json scripts:
```json
{
  "scripts": {
    "start": "node src/index.js",
    "dev": "nodemon src/index.js",
    "prisma:generate": "prisma generate",
    "prisma:migrate": "prisma migrate dev",
    "prisma:studio": "prisma studio"
  }
}
```

---

### 5. Initialize Frontend Project
**Priority**: HIGH
**Estimated Time**: 15 minutes

**Location**: `/Users/mk/code-sandbox/appointment-reminder/frontend/`

#### Commands:
```bash
cd /Users/mk/code-sandbox/appointment-reminder
npm create vite@latest frontend -- --template react
cd frontend
npm install
```

#### Install Dependencies:
```bash
npm install react-router-dom axios
npm install tailwindcss postcss autoprefixer
npm install react-hook-form
npm install date-fns
npm install react-hot-toast # For notifications
```

#### Initialize Tailwind CSS:
```bash
npx tailwindcss init -p
```

#### Create Frontend Structure:
```
frontend/
├── src/
│   ├── components/      # Reusable components
│   ├── pages/           # Page components
│   ├── context/         # React Context (auth, etc.)
│   ├── hooks/           # Custom hooks
│   ├── services/        # API calls
│   ├── utils/           # Helper functions
│   ├── App.jsx
│   └── main.jsx
├── .env.example
├── .env.local           # (gitignored)
├── tailwind.config.js
└── package.json
```

#### Create .env.example:
```env
VITE_API_URL=http://localhost:3000/api
```

#### Update package.json scripts:
```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "lint": "eslint src --ext js,jsx"
  }
}
```

---

### 6. Set Up PostgreSQL Database
**Priority**: HIGH
**Estimated Time**: 15 minutes

#### Option A: Local PostgreSQL
```bash
# macOS with Homebrew
brew install postgresql@15
brew services start postgresql@15

# Create database
createdb appointment_reminder

# Verify
psql -d appointment_reminder -c "SELECT version();"
```

#### Option B: Docker PostgreSQL
```bash
docker run --name appointment-reminder-db \
  -e POSTGRES_PASSWORD=password \
  -e POSTGRES_DB=appointment_reminder \
  -p 5432:5432 \
  -d postgres:15
```

#### Option C: Cloud Database
- Use Railway.app (free tier)
- Use Supabase (free tier)
- Use Neon (free tier)

**Update DATABASE_URL in backend/.env with actual connection string**

---

### 7. Set Up Redis (for Bull Queue)
**Priority**: HIGH
**Estimated Time**: 10 minutes

#### Option A: Local Redis
```bash
# macOS with Homebrew
brew install redis
brew services start redis

# Verify
redis-cli ping
# Should return: PONG
```

#### Option B: Docker Redis
```bash
docker run --name appointment-reminder-redis \
  -p 6379:6379 \
  -d redis:7-alpine
```

#### Option C: Cloud Redis
- Use Upstash (free tier)
- Use Railway.app Redis

**Update REDIS_URL in backend/.env with actual connection string**

---

### 8. Create Initial Prisma Schema
**Priority**: HIGH
**Estimated Time**: 20 minutes

**File**: `/Users/mk/code-sandbox/appointment-reminder/backend/prisma/schema.prisma`

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id                       String             @id @default(uuid())
  email                    String             @unique
  passwordHash             String
  organizationName         String

  // SMSAPI OAuth2 credentials
  smsapiClientId          String?
  smsapiClientSecret      String?
  smsapiAccessToken       String?
  smsapiRefreshToken      String?
  smsapiTokenExpiresAt    DateTime?

  // Settings
  timezone                 String             @default("UTC")

  customers                Customer[]
  appointments             Appointment[]
  reminderSettings         ReminderSettings?

  createdAt                DateTime           @default(now())
  updatedAt                DateTime           @updatedAt

  @@map("users")
}

model Customer {
  id           String        @id @default(uuid())
  userId       String
  name         String
  phoneNumber  String
  email        String?

  user         User          @relation(fields: [userId], references: [id], onDelete: Cascade)
  appointments Appointment[]

  createdAt    DateTime      @default(now())
  updatedAt    DateTime      @updatedAt

  @@unique([userId, phoneNumber])
  @@map("customers")
}

model Appointment {
  id               String      @id @default(uuid())
  userId           String
  customerId       String
  appointmentDate  DateTime
  appointmentTime  String
  description      String?
  status           String      @default("pending") // pending, completed, cancelled

  user             User        @relation(fields: [userId], references: [id], onDelete: Cascade)
  customer         Customer    @relation(fields: [customerId], references: [id], onDelete: Cascade)
  reminders        Reminder[]

  createdAt        DateTime    @default(now())
  updatedAt        DateTime    @updatedAt

  @@map("appointments")
}

model Reminder {
  id                  String       @id @default(uuid())
  appointmentId       String
  reminderType        String       // "1_week", "3_days", "1_day", "3_hours"
  scheduledSendTime   DateTime
  sentAt              DateTime?
  status              String       @default("pending") // pending, sent, failed
  messageText         String
  smsapiMessageId     String?
  errorMessage        String?

  appointment         Appointment  @relation(fields: [appointmentId], references: [id], onDelete: Cascade)

  createdAt           DateTime     @default(now())
  updatedAt           DateTime     @updatedAt

  @@map("reminders")
}

model ReminderSettings {
  id                      String   @id @default(uuid())
  userId                  String   @unique

  // Reminder intervals in hours before appointment
  reminderIntervals       Json     @default("[168, 72, 24, 3]") // 1 week, 3 days, 1 day, 3 hours

  // Message template with variables
  defaultMessageTemplate  String   @default("Hello {customerName}, this is a reminder about your appointment on {appointmentDate} at {appointmentTime}. From {organizationName}")

  // SMSAPI sender name (must be verified in SMSAPI panel)
  senderName              String   @default("Reminder")

  user                    User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  createdAt               DateTime @default(now())
  updatedAt               DateTime @updatedAt

  @@map("reminder_settings")
}
```

#### Run Initial Migration:
```bash
cd /Users/mk/code-sandbox/appointment-reminder/backend
npx prisma migrate dev --name init
npx prisma generate
```

---

### 9. Create README.md
**Priority**: MEDIUM
**Estimated Time**: 15 minutes

**File**: `/Users/mk/code-sandbox/appointment-reminder/README.md`

**Content**: Should include:
- Project overview
- Tech stack
- Prerequisites (Node.js, PostgreSQL, Redis)
- Setup instructions
- Environment variables
- How to run development servers
- Project structure
- Links to documentation

**Reference**: See development-plan.md Phase 0 for what to include

---

### 10. Create Initial Backend Entry Point
**Priority**: MEDIUM
**Estimated Time**: 15 minutes

**File**: `/Users/mk/code-sandbox/appointment-reminder/backend/src/index.js`

Basic Express server setup:
- Load environment variables
- Initialize Express
- Add CORS middleware
- Add body parser
- Create placeholder routes
- Error handling middleware
- Start server on PORT

---

## CRITICAL: Security Requirements for Public Internet Application

**⚠️ This is a PUBLIC internet-facing SaaS application - security is MANDATORY.**

### Backend Security Checklist

When implementing Phase 1 (Authentication), you MUST implement:

- [ ] **HttpOnly cookies** for JWT tokens (NEVER localStorage)
- [ ] **Secure flag** on cookies (HTTPS only in production)
- [ ] **SameSite=Strict** for CSRF protection
- [ ] **bcrypt** password hashing (12 rounds)
- [ ] **Rate limiting** on `/api/auth/login` (5 attempts per 15 minutes)
- [ ] **Helmet.js** for security headers
- [ ] **CORS** configured with specific `FRONTEND_URL` (not wildcard `*`)
- [ ] **cookie-parser** middleware installed and configured
- [ ] **Input validation** on all endpoints
- [ ] **Error handling** without leaking sensitive information

### Frontend Security Checklist

- [ ] **Axios withCredentials: true** to send cookies
- [ ] **NO localStorage** for tokens
- [ ] **Protected routes** requiring authentication
- [ ] **Auto-logout** on 401 responses
- [ ] **User-friendly error messages** (no technical details)

### Required Reading

**Before starting Phase 1, READ these documents**:
1. `authentication-security.md` - Complete HttpOnly cookie implementation
2. `deployment-architecture.md` - Railway deployment and security config
3. Security sections in this document

**These are NOT optional - they are CRITICAL for public internet deployment.**

---

## Questions to Answer Before Starting

Before beginning implementation, clarify these points:

- [ ] **Time availability**: How many hours per week can you dedicate?
- [ ] **SMSAPI account**: Do you have an SMSAPI account at smsapi.pl?
- [ ] **OAuth2 app**: Have you created an OAuth2 application in SMSAPI panel?
- [ ] **Database preference**: Local PostgreSQL, Docker, or cloud?
- [ ] **Redis preference**: Local Redis, Docker, or cloud?
- [ ] **Development OS**: macOS, Linux, or Windows?

---

## Phase 0 Checklist

Use this checklist to track Phase 0 completion:

### Repository & Structure
- [ ] Initialize Git repository
- [ ] Create backend/, frontend/, docs/ folders
- [ ] Move planning docs to docs/ folder
- [ ] Create .gitignore
- [ ] Commit initial structure

### Backend Setup
- [ ] Initialize Node.js project in backend/
- [ ] Install all backend dependencies
- [ ] Create backend folder structure
- [ ] Create .env.example
- [ ] Copy to .env and fill in values
- [ ] Create Prisma schema
- [ ] Run initial database migration
- [ ] Create basic Express server
- [ ] Test server starts successfully

### Frontend Setup
- [ ] Create Vite + React project in frontend/
- [ ] Install all frontend dependencies
- [ ] Initialize Tailwind CSS
- [ ] Create frontend folder structure
- [ ] Create .env.example
- [ ] Copy to .env.local and fill in values
- [ ] Test dev server starts successfully

### Database & Services
- [ ] Install/setup PostgreSQL
- [ ] Create appointment_reminder database
- [ ] Test database connection
- [ ] Install/setup Redis
- [ ] Test Redis connection

### Documentation
- [ ] Create README.md with setup instructions
- [ ] Document environment variables
- [ ] Add setup troubleshooting section

### Verification
- [ ] Backend server runs without errors
- [ ] Frontend server runs without errors
- [ ] Can access frontend at http://localhost:5173
- [ ] Can access backend at http://localhost:3000
- [ ] Database migrations successful
- [ ] All environment variables configured

---

## Key Files to Reference

When implementing Phase 0, refer to these files:

1. **development-plan.md** → Phase 0 detailed tasks
2. **CLAUDE.md** → Project structure and tech stack
3. **mvp-functions.md** → Database schema requirements
4. **smsapi-api.md** → SMSAPI integration requirements

---

## Common Setup Issues & Solutions

### Issue: PostgreSQL connection failed
**Solution**: Check DATABASE_URL format:
```
postgresql://username:password@localhost:5432/database_name
```

### Issue: Redis connection failed
**Solution**: Ensure Redis is running:
```bash
redis-cli ping  # Should return PONG
```

### Issue: Port 3000 already in use
**Solution**: Change PORT in backend/.env or kill process:
```bash
lsof -ti:3000 | xargs kill
```

### Issue: npm install fails
**Solution**: Clear npm cache and retry:
```bash
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

---

## After Phase 0 Completion

Once Phase 0 is complete, you'll be ready to start **Phase 1: Backend Foundation**

**Phase 1 First Tasks** (IN ORDER):
1. **READ** `authentication-security.md` completely
2. **READ** security section in `deployment-architecture.md`
3. Implement authentication endpoints with **HttpOnly cookies** (register, login, logout)
4. Create authentication middleware (reads token from cookies)
5. Implement rate limiting on auth endpoints
6. Test authentication with cURL or Postman (verify cookies are set)
7. Create customer CRUD endpoints (protected with auth middleware)
8. Test all endpoints with Postman

**⚠️ DO NOT use localStorage for JWT - this is a critical security vulnerability.**

**Estimated Time**: 2-3 weeks part-time OR 1 week full-time

---

## Important Reminders

⚠️ **PUBLIC INTERNET APPLICATION** - Security is mandatory, not optional
⚠️ **HttpOnly cookies ONLY** - Never use localStorage for JWT tokens
⚠️ **Railway deployment** - Production hosting is on Railway.app (you have an account)
⚠️ **Never commit .env files** - They contain secrets
⚠️ **Test each step** - Don't skip verification steps
⚠️ **Read error messages carefully** - They usually tell you exactly what's wrong
⚠️ **Commit frequently** - Small, focused commits are better
⚠️ **SMSAPI OAuth2** - You'll need valid credentials to test SMS functionality
⚠️ **Sender name** - Must be verified in SMSAPI panel before sending SMS

---

## Resources at Your Disposal

**Security & Deployment** (READ FIRST):
- **authentication-security.md**: Complete HttpOnly cookie implementation with code examples
- **deployment-architecture.md**: Railway deployment guide, security config, monitoring
- **CLAUDE.md**: Updated project context with security requirements

**Planning & Architecture**:
- **Planning Docs**: All in `docs/` folder (after reorganization)
- **Architecture Decision**: See architecture-decision.md for rationale
- **Database Schema**: See Prisma schema above or mvp-functions.md
- **Development Plan**: See development-plan.md for complete roadmap

**API & Testing**:
- **SMSAPI API Docs**: See smsapi-api.md for complete API reference
- **SMSAPI Testing**: Use SMSAPI.postman_collection.json

---

## Success Criteria for Phase 0

You'll know Phase 0 is complete when:

✅ Git repository initialized and all planning docs committed
✅ Project folder structure created (backend/, frontend/, docs/)
✅ Backend project initialized with all dependencies
✅ Frontend project initialized with all dependencies
✅ PostgreSQL database created and connection verified
✅ Redis installed and connection verified
✅ Prisma schema created and initial migration run
✅ Backend server starts without errors (http://localhost:3000)
✅ Frontend server starts without errors (http://localhost:5173)
✅ README.md created with setup instructions
✅ All environment variables configured
✅ Can see "Hello World" or basic UI on both backend and frontend

---

**Status**: Ready to begin Phase 0
**Next Action**: Initialize Git repository (Step 1 above)
**Estimated Completion**: 1 week part-time OR 2-3 days full-time

**Good luck! You have excellent planning documentation to guide you. 🚀**
