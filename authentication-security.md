# Authentication Security - HttpOnly Cookie Implementation

**Last Updated**: October 31, 2025
**Security Model**: HttpOnly Cookies with JWT
**Deployment**: Public Internet SaaS Application

---

## Overview

This document describes the secure authentication implementation for the Appointment Reminder System. The system uses **HttpOnly cookies** for storing JWT tokens, which provides superior security compared to localStorage.

### Why HttpOnly Cookies (NOT localStorage)?

❌ **localStorage is vulnerable to XSS attacks**:
- Any JavaScript code can access localStorage
- Third-party scripts can steal tokens
- XSS vulnerabilities can compromise all user sessions

✅ **HttpOnly cookies are secure**:
- Cannot be accessed by JavaScript (XSS protection)
- Automatically sent with requests (no manual handling)
- SameSite flag prevents CSRF attacks
- Secure flag ensures HTTPS-only transmission

---

## Architecture Comparison

### ❌ INSECURE: localStorage Approach

```javascript
// NEVER DO THIS IN PRODUCTION

// Login - store token in localStorage
localStorage.setItem('token', jwtToken);

// Make API call - manually attach token
const token = localStorage.getItem('token');
axios.get('/api/appointments', {
  headers: { Authorization: `Bearer ${token}` }
});
```

**Vulnerabilities**:
1. Any script can access `localStorage.getItem('token')`
2. XSS attack can steal all user tokens
3. Token visible in browser DevTools
4. No CSRF protection
5. No automatic expiration enforcement

### ✅ SECURE: HttpOnly Cookie Approach

```javascript
// Backend - set HttpOnly cookie
res.cookie('auth_token', jwtToken, {
  httpOnly: true,      // Cannot be accessed by JavaScript
  secure: true,        // HTTPS only
  sameSite: 'strict',  // CSRF protection
  maxAge: 86400000     // 24 hours
});

// Frontend - cookies sent automatically
axios.get('/api/appointments', { withCredentials: true });
// Cookie is automatically included in request
```

**Security Benefits**:
1. ✅ XSS attacks cannot steal token
2. ✅ CSRF protection with SameSite flag
3. ✅ Automatic expiration at browser level
4. ✅ Token never exposed to JavaScript
5. ✅ Secure flag ensures HTTPS transmission

---

## Complete Backend Implementation

### 1. Authentication Controller

**File**: `backend/src/controllers/authController.js`

```javascript
const jwt = require('jsonwebtoken');
const bcrypt = require('bcryptjs');
const { PrismaClient } = require('@prisma/client');
const prisma = new PrismaClient();

// Register new user
async function register(req, res) {
  try {
    const { email, password, organizationName } = req.body;

    // Validate input
    if (!email || !password || !organizationName) {
      return res.status(400).json({
        success: false,
        error: 'Email, password, and organization name are required'
      });
    }

    // Check if user already exists
    const existingUser = await prisma.user.findUnique({
      where: { email }
    });

    if (existingUser) {
      return res.status(400).json({
        success: false,
        error: 'User with this email already exists'
      });
    }

    // Hash password
    const passwordHash = await bcrypt.hash(password, 12);

    // Create user
    const user = await prisma.user.create({
      data: {
        email,
        passwordHash,
        organizationName,
        timezone: 'UTC' // Default timezone
      }
    });

    // Generate JWT token
    const token = jwt.sign(
      {
        userId: user.id,
        email: user.email
      },
      process.env.JWT_SECRET,
      { expiresIn: process.env.JWT_EXPIRES_IN || '24h' }
    );

    // Set HttpOnly cookie
    res.cookie('auth_token', token, {
      httpOnly: true,
      secure: process.env.NODE_ENV === 'production',
      sameSite: 'strict',
      maxAge: 24 * 60 * 60 * 1000, // 24 hours in milliseconds
      path: '/'
    });

    // Return user info (never return password hash)
    res.status(201).json({
      success: true,
      user: {
        id: user.id,
        email: user.email,
        organizationName: user.organizationName,
        timezone: user.timezone
      }
    });
  } catch (error) {
    console.error('Registration error:', error);
    res.status(500).json({
      success: false,
      error: 'Server error during registration'
    });
  }
}

// Login user
async function login(req, res) {
  try {
    const { email, password } = req.body;

    // Validate input
    if (!email || !password) {
      return res.status(400).json({
        success: false,
        error: 'Email and password are required'
      });
    }

    // Find user by email
    const user = await prisma.user.findUnique({
      where: { email }
    });

    if (!user) {
      // Don't reveal whether user exists
      return res.status(401).json({
        success: false,
        error: 'Invalid email or password'
      });
    }

    // Verify password
    const isValidPassword = await bcrypt.compare(password, user.passwordHash);

    if (!isValidPassword) {
      return res.status(401).json({
        success: false,
        error: 'Invalid email or password'
      });
    }

    // Generate JWT token
    const token = jwt.sign(
      {
        userId: user.id,
        email: user.email
      },
      process.env.JWT_SECRET,
      { expiresIn: process.env.JWT_EXPIRES_IN || '24h' }
    );

    // Set HttpOnly cookie
    res.cookie('auth_token', token, {
      httpOnly: true,
      secure: process.env.NODE_ENV === 'production',
      sameSite: 'strict',
      maxAge: 24 * 60 * 60 * 1000, // 24 hours
      path: '/'
    });

    // Return user info
    res.json({
      success: true,
      user: {
        id: user.id,
        email: user.email,
        organizationName: user.organizationName,
        timezone: user.timezone
      }
    });
  } catch (error) {
    console.error('Login error:', error);
    res.status(500).json({
      success: false,
      error: 'Server error during login'
    });
  }
}

// Logout user
async function logout(req, res) {
  try {
    // Clear the auth cookie
    res.cookie('auth_token', '', {
      httpOnly: true,
      secure: process.env.NODE_ENV === 'production',
      sameSite: 'strict',
      maxAge: 0, // Expire immediately
      path: '/'
    });

    res.json({
      success: true,
      message: 'Logged out successfully'
    });
  } catch (error) {
    console.error('Logout error:', error);
    res.status(500).json({
      success: false,
      error: 'Server error during logout'
    });
  }
}

// Get current user (for checking if user is logged in)
async function getCurrentUser(req, res) {
  try {
    // req.user is set by authentication middleware
    const user = await prisma.user.findUnique({
      where: { id: req.user.userId },
      select: {
        id: true,
        email: true,
        organizationName: true,
        timezone: true,
        createdAt: true
      }
    });

    if (!user) {
      return res.status(404).json({
        success: false,
        error: 'User not found'
      });
    }

    res.json({
      success: true,
      user
    });
  } catch (error) {
    console.error('Get current user error:', error);
    res.status(500).json({
      success: false,
      error: 'Server error'
    });
  }
}

module.exports = {
  register,
  login,
  logout,
  getCurrentUser
};
```

### 2. Authentication Middleware

**File**: `backend/src/middleware/authenticate.js`

```javascript
const jwt = require('jsonwebtoken');

function authenticate(req, res, next) {
  try {
    // Get token from cookie (NOT from Authorization header)
    const token = req.cookies.auth_token;

    if (!token) {
      return res.status(401).json({
        success: false,
        error: 'Authentication required'
      });
    }

    // Verify token
    const decoded = jwt.verify(token, process.env.JWT_SECRET);

    // Attach user info to request
    req.user = {
      userId: decoded.userId,
      email: decoded.email
    };

    next();
  } catch (error) {
    if (error.name === 'TokenExpiredError') {
      return res.status(401).json({
        success: false,
        error: 'Token expired, please login again'
      });
    }

    if (error.name === 'JsonWebTokenError') {
      return res.status(401).json({
        success: false,
        error: 'Invalid token'
      });
    }

    console.error('Authentication error:', error);
    return res.status(500).json({
      success: false,
      error: 'Authentication error'
    });
  }
}

module.exports = authenticate;
```

### 3. Rate Limiting Middleware

**File**: `backend/src/middleware/rateLimiter.js`

```javascript
const rateLimit = require('express-rate-limit');

// General API rate limiter
const apiLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // 100 requests per 15 minutes per IP
  message: 'Too many requests from this IP, please try again later',
  standardHeaders: true, // Return rate limit info in `RateLimit-*` headers
  legacyHeaders: false, // Disable `X-RateLimit-*` headers
});

// Strict limiter for authentication endpoints
const authLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 5, // 5 login attempts per 15 minutes
  message: 'Too many login attempts, please try again after 15 minutes',
  skipSuccessfulRequests: true, // Don't count successful logins
  standardHeaders: true,
  legacyHeaders: false,
});

module.exports = {
  apiLimiter,
  authLimiter
};
```

### 4. Authentication Routes

**File**: `backend/src/routes/auth.js`

```javascript
const express = require('express');
const router = express.Router();
const authController = require('../controllers/authController');
const authenticate = require('../middleware/authenticate');
const { authLimiter } = require('../middleware/rateLimiter');

// Public routes with rate limiting
router.post('/register', authLimiter, authController.register);
router.post('/login', authLimiter, authController.login);

// Protected routes
router.post('/logout', authenticate, authController.logout);
router.get('/me', authenticate, authController.getCurrentUser);

module.exports = router;
```

### 5. Main Server Configuration

**File**: `backend/src/index.js`

```javascript
const express = require('express');
const cors = require('cors');
const helmet = require('helmet');
const cookieParser = require('cookie-parser');
require('dotenv').config();

const authRoutes = require('./routes/auth');
const { apiLimiter } = require('./middleware/rateLimiter');

const app = express();

// Security middleware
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

// CORS configuration - CRITICAL for HttpOnly cookies
app.use(cors({
  origin: process.env.FRONTEND_URL || 'http://localhost:5173',
  credentials: true, // Allow cookies to be sent
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE', 'OPTIONS'],
  allowedHeaders: ['Content-Type', 'Authorization'],
}));

// Body parsing
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// Cookie parsing - REQUIRED for HttpOnly cookies
app.use(cookieParser());

// Rate limiting on all API routes
app.use('/api', apiLimiter);

// Routes
app.use('/api/auth', authRoutes);

// Health check endpoint
app.get('/api/health', (req, res) => {
  res.json({
    status: 'healthy',
    timestamp: new Date().toISOString()
  });
});

// Error handling middleware
app.use((err, req, res, next) => {
  console.error('Server error:', err);
  res.status(500).json({
    success: false,
    error: 'Internal server error'
  });
});

// Start server
const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
  console.log(`Environment: ${process.env.NODE_ENV}`);
  console.log(`Frontend URL: ${process.env.FRONTEND_URL}`);
});
```

### 6. Required Dependencies

**File**: `backend/package.json`

```json
{
  "dependencies": {
    "express": "^4.18.2",
    "cors": "^2.8.5",
    "helmet": "^7.1.0",
    "cookie-parser": "^1.4.6",
    "jsonwebtoken": "^9.0.2",
    "bcryptjs": "^2.4.3",
    "@prisma/client": "^5.7.0",
    "express-rate-limit": "^7.1.5",
    "dotenv": "^16.3.1"
  },
  "devDependencies": {
    "nodemon": "^3.0.2",
    "prisma": "^5.7.0"
  }
}
```

---

## Complete Frontend Implementation

### 1. API Service Configuration

**File**: `frontend/src/services/api.js`

```javascript
import axios from 'axios';

// Create axios instance with base configuration
const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL || 'http://localhost:3000/api',
  withCredentials: true, // CRITICAL: Send cookies with every request
  headers: {
    'Content-Type': 'application/json'
  }
});

// Response interceptor for error handling
api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      // Token expired or invalid - redirect to login
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);

export default api;
```

### 2. Authentication Service

**File**: `frontend/src/services/authService.js`

```javascript
import api from './api';

const authService = {
  // Register new user
  async register(email, password, organizationName) {
    const response = await api.post('/auth/register', {
      email,
      password,
      organizationName
    });
    return response.data;
  },

  // Login user
  async login(email, password) {
    const response = await api.post('/auth/login', {
      email,
      password
    });
    return response.data;
  },

  // Logout user
  async logout() {
    const response = await api.post('/auth/logout');
    return response.data;
  },

  // Get current user
  async getCurrentUser() {
    const response = await api.get('/auth/me');
    return response.data;
  }
};

export default authService;
```

### 3. Auth Context Provider

**File**: `frontend/src/context/AuthContext.jsx`

```javascript
import { createContext, useContext, useState, useEffect } from 'react';
import authService from '../services/authService';

const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [isAuthenticated, setIsAuthenticated] = useState(false);

  // Check if user is authenticated on mount
  useEffect(() => {
    checkAuth();
  }, []);

  async function checkAuth() {
    try {
      const response = await authService.getCurrentUser();
      if (response.success) {
        setUser(response.user);
        setIsAuthenticated(true);
      }
    } catch (error) {
      setUser(null);
      setIsAuthenticated(false);
    } finally {
      setLoading(false);
    }
  }

  async function login(email, password) {
    try {
      const response = await authService.login(email, password);
      if (response.success) {
        setUser(response.user);
        setIsAuthenticated(true);
        return { success: true };
      }
    } catch (error) {
      return {
        success: false,
        error: error.response?.data?.error || 'Login failed'
      };
    }
  }

  async function register(email, password, organizationName) {
    try {
      const response = await authService.register(email, password, organizationName);
      if (response.success) {
        setUser(response.user);
        setIsAuthenticated(true);
        return { success: true };
      }
    } catch (error) {
      return {
        success: false,
        error: error.response?.data?.error || 'Registration failed'
      };
    }
  }

  async function logout() {
    try {
      await authService.logout();
      setUser(null);
      setIsAuthenticated(false);
      return { success: true };
    } catch (error) {
      return {
        success: false,
        error: error.response?.data?.error || 'Logout failed'
      };
    }
  }

  const value = {
    user,
    isAuthenticated,
    loading,
    login,
    register,
    logout,
    checkAuth
  };

  return (
    <AuthContext.Provider value={value}>
      {children}
    </AuthContext.Provider>
  );
}

// Custom hook to use auth context
export function useAuth() {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within AuthProvider');
  }
  return context;
}
```

### 4. Protected Route Component

**File**: `frontend/src/components/ProtectedRoute.jsx`

```javascript
import { Navigate, Outlet } from 'react-router-dom';
import { useAuth } from '../context/AuthContext';

function ProtectedRoute() {
  const { isAuthenticated, loading } = useAuth();

  if (loading) {
    return (
      <div className="flex items-center justify-center min-h-screen">
        <div className="text-lg">Loading...</div>
      </div>
    );
  }

  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }

  return <Outlet />;
}

export default ProtectedRoute;
```

### 5. Login Page

**File**: `frontend/src/pages/Login.jsx`

```javascript
import { useState } from 'react';
import { useNavigate, Link } from 'react-router-dom';
import { useAuth } from '../context/AuthContext';

function Login() {
  const navigate = useNavigate();
  const { login } = useAuth();
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [error, setError] = useState('');
  const [loading, setLoading] = useState(false);

  async function handleSubmit(e) {
    e.preventDefault();
    setError('');
    setLoading(true);

    const result = await login(email, password);

    if (result.success) {
      navigate('/dashboard');
    } else {
      setError(result.error);
    }

    setLoading(false);
  }

  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-50">
      <div className="max-w-md w-full space-y-8 p-8 bg-white rounded-lg shadow">
        <div>
          <h2 className="text-3xl font-bold text-center">Sign In</h2>
          <p className="mt-2 text-center text-gray-600">
            Access your appointment reminder dashboard
          </p>
        </div>

        {error && (
          <div className="bg-red-50 border border-red-200 text-red-700 px-4 py-3 rounded">
            {error}
          </div>
        )}

        <form onSubmit={handleSubmit} className="space-y-6">
          <div>
            <label htmlFor="email" className="block text-sm font-medium text-gray-700">
              Email Address
            </label>
            <input
              id="email"
              type="email"
              value={email}
              onChange={(e) => setEmail(e.target.value)}
              required
              className="mt-1 block w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-blue-500 focus:border-blue-500"
            />
          </div>

          <div>
            <label htmlFor="password" className="block text-sm font-medium text-gray-700">
              Password
            </label>
            <input
              id="password"
              type="password"
              value={password}
              onChange={(e) => setPassword(e.target.value)}
              required
              className="mt-1 block w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-blue-500 focus:border-blue-500"
            />
          </div>

          <button
            type="submit"
            disabled={loading}
            className="w-full flex justify-center py-2 px-4 border border-transparent rounded-md shadow-sm text-sm font-medium text-white bg-blue-600 hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-blue-500 disabled:bg-gray-400"
          >
            {loading ? 'Signing in...' : 'Sign In'}
          </button>
        </form>

        <div className="text-center">
          <Link to="/register" className="text-sm text-blue-600 hover:text-blue-800">
            Don't have an account? Register
          </Link>
        </div>
      </div>
    </div>
  );
}

export default Login;
```

### 6. App Router Configuration

**File**: `frontend/src/App.jsx`

```javascript
import { BrowserRouter, Routes, Route, Navigate } from 'react-router-dom';
import { AuthProvider } from './context/AuthContext';
import ProtectedRoute from './components/ProtectedRoute';
import Login from './pages/Login';
import Register from './pages/Register';
import Dashboard from './pages/Dashboard';
// ... other imports

function App() {
  return (
    <AuthProvider>
      <BrowserRouter>
        <Routes>
          {/* Public routes */}
          <Route path="/login" element={<Login />} />
          <Route path="/register" element={<Register />} />

          {/* Protected routes */}
          <Route element={<ProtectedRoute />}>
            <Route path="/dashboard" element={<Dashboard />} />
            <Route path="/customers" element={<Customers />} />
            <Route path="/appointments" element={<Appointments />} />
            <Route path="/settings" element={<Settings />} />
          </Route>

          {/* Redirect root to dashboard */}
          <Route path="/" element={<Navigate to="/dashboard" replace />} />
        </Routes>
      </BrowserRouter>
    </AuthProvider>
  );
}

export default App;
```

---

## Environment Variables

### Backend (.env)

```env
# Server
PORT=3000
NODE_ENV=production

# Database (Railway auto-provides)
DATABASE_URL=postgresql://...

# Redis (Railway auto-provides)
REDIS_URL=redis://...

# JWT Configuration
JWT_SECRET=your-super-secret-256-bit-key-change-this
JWT_EXPIRES_IN=24h

# CORS
FRONTEND_URL=https://your-app.vercel.app

# SMSAPI
SMSAPI_CLIENT_ID=your_client_id
SMSAPI_CLIENT_SECRET=your_client_secret
SMSAPI_REDIRECT_URI=https://your-backend.railway.app/api/auth/smsapi/callback
SMSAPI_API_URL=https://api.smsapi.pl
```

### Frontend (.env.local)

```env
VITE_API_URL=https://your-backend.railway.app/api
```

---

## Security Checklist

### Backend Security

- [x] **HttpOnly cookies** - Token cannot be accessed by JavaScript
- [x] **Secure flag** - Cookies only sent over HTTPS in production
- [x] **SameSite=Strict** - CSRF protection
- [x] **JWT expiration** - Tokens expire after 24 hours
- [x] **Password hashing** - bcrypt with 12 rounds
- [x] **Rate limiting** - 5 login attempts per 15 minutes
- [x] **Helmet.js** - Security headers configured
- [x] **CORS** - Specific origin (not wildcard *)
- [x] **Cookie parser** - Installed and configured
- [x] **Error handling** - No sensitive info leaked

### Frontend Security

- [x] **withCredentials: true** - Axios sends cookies
- [x] **No localStorage** - JWT never stored in localStorage
- [x] **No manual token handling** - Cookies sent automatically
- [x] **Protected routes** - Authentication required
- [x] **Auto-logout on 401** - Expired tokens redirect to login
- [x] **Error messages** - User-friendly, no technical details

---

## Testing Authentication

### Manual Testing Checklist

1. **Register new user**:
   - Fill registration form
   - Check cookie is set in DevTools (Application > Cookies)
   - Verify redirected to dashboard

2. **Login**:
   - Use correct credentials
   - Check cookie is set
   - Verify can access protected routes

3. **Logout**:
   - Click logout button
   - Check cookie is cleared (maxAge=0)
   - Verify redirected to login page
   - Try accessing protected route → should redirect to login

4. **Token expiration**:
   - Wait 24 hours or manually delete cookie
   - Try accessing protected route
   - Should redirect to login with "Token expired" message

5. **Rate limiting**:
   - Try 6 failed login attempts
   - 6th attempt should return "Too many attempts" error
   - Wait 15 minutes or clear rate limit in Redis

6. **CORS**:
   - Check browser console for CORS errors
   - Verify cookies are sent in Network tab
   - Request should include `Cookie: auth_token=...`

### Testing with cURL

```bash
# Register
curl -X POST https://your-backend.railway.app/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123","organizationName":"Test Org"}' \
  -c cookies.txt

# Login and save cookie
curl -X POST https://your-backend.railway.app/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123"}' \
  -c cookies.txt

# Access protected route with cookie
curl -X GET https://your-backend.railway.app/api/auth/me \
  -b cookies.txt

# Logout
curl -X POST https://your-backend.railway.app/api/auth/logout \
  -b cookies.txt
```

---

## Common Issues and Solutions

### Issue: Cookies not being set

**Symptoms**:
- Login succeeds but user is not authenticated
- Network tab shows `Set-Cookie` header but cookie not stored

**Solution**:
1. Check `sameSite` attribute:
   ```javascript
   // For development (different domains)
   sameSite: 'none',
   secure: true

   // For production (same domain or subdomain)
   sameSite: 'strict',
   secure: true
   ```

2. Ensure `withCredentials: true` in axios:
   ```javascript
   axios.create({
     withCredentials: true
   });
   ```

3. Verify CORS allows credentials:
   ```javascript
   cors({
     origin: FRONTEND_URL,
     credentials: true
   });
   ```

### Issue: CORS error "credentials mode"

**Symptoms**:
- Browser console: "CORS policy: credentials mode not supported"

**Solution**:
```javascript
// Backend CORS config
app.use(cors({
  origin: process.env.FRONTEND_URL,
  credentials: true  // Must be explicitly true
}));

// Frontend axios config
axios.create({
  withCredentials: true  // Must be explicitly true
});
```

### Issue: Cookie not sent with requests

**Symptoms**:
- Login works but subsequent requests fail with 401
- Network tab shows no `Cookie` header

**Solution**:
1. Verify `withCredentials: true` on every axios instance
2. Check cookie domain matches request domain
3. Ensure `path: '/'` in cookie options
4. Verify cookie hasn't expired (`maxAge`)

### Issue: Token expired too quickly

**Symptoms**:
- Users logged out after short time

**Solution**:
```javascript
// Increase JWT expiration time
JWT_EXPIRES_IN=7d  // 7 days instead of 24h

// Update cookie maxAge to match
maxAge: 7 * 24 * 60 * 60 * 1000  // 7 days
```

---

## Migration from localStorage (If Needed)

If you already have localStorage-based auth, follow these steps:

### Step 1: Update Backend (No Breaking Changes)

1. Add cookie-parser middleware
2. Modify login endpoint to set cookie
3. Keep existing Authorization header support (temporary)
4. Deploy backend

### Step 2: Update Frontend Gradually

1. Update axios config to use `withCredentials: true`
2. Remove `localStorage.setItem()` from login
3. Remove Authorization header from requests
4. Deploy frontend

### Step 3: Remove Old Code

1. Remove Authorization header handling from backend
2. Remove any localStorage token reading from frontend
3. Clear old localStorage tokens from user browsers

---

## Additional Security Enhancements (Optional)

### 1. Refresh Token System

Implement refresh tokens for better security:

```javascript
// Generate both access and refresh tokens
const accessToken = jwt.sign({ userId }, JWT_SECRET, { expiresIn: '15m' });
const refreshToken = jwt.sign({ userId }, REFRESH_SECRET, { expiresIn: '7d' });

// Set both as HttpOnly cookies
res.cookie('access_token', accessToken, { /* options */, maxAge: 900000 }); // 15 min
res.cookie('refresh_token', refreshToken, { /* options */, maxAge: 604800000 }); // 7 days
```

### 2. Session Management in Database

Track active sessions:

```prisma
model Session {
  id           String   @id @default(uuid())
  userId       String
  tokenHash    String   @unique
  expiresAt    DateTime
  createdAt    DateTime @default(now())
  ipAddress    String?
  userAgent    String?

  user         User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@map("sessions")
}
```

### 3. Two-Factor Authentication

Add TOTP-based 2FA using `speakeasy`:

```bash
npm install speakeasy qrcode
```

---

## Summary

### What We've Implemented:

✅ **HttpOnly cookies** for secure token storage
✅ **JWT authentication** with proper expiration
✅ **Rate limiting** on auth endpoints
✅ **CORS** with credentials support
✅ **Helmet.js** for security headers
✅ **bcrypt** password hashing
✅ **Protected routes** on frontend
✅ **Auto-logout** on token expiration
✅ **Error handling** without info leakage

### Security Benefits:

- ✅ XSS attacks cannot steal tokens
- ✅ CSRF protection with SameSite flag
- ✅ HTTPS-only transmission
- ✅ Automatic token expiration
- ✅ Rate limiting prevents brute force
- ✅ No sensitive data in client-side storage

**This authentication system is production-ready for a public internet SaaS application.**

---

**Document Status**: Complete
**Review Date**: Before Phase 1 implementation
**Related Documents**: deployment-architecture.md, CLAUDE.md
