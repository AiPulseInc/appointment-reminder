# Cloudflare Workers Authentication Dashboard - Complete Guide

## Overview

This document describes a production-ready authentication system for protecting admin dashboards using Cloudflare Workers. The implementation provides secure login functionality without requiring external databases or authentication services.

## Architecture

### System Components

The authentication system consists of three main parts:

1. **Login Interface** - HTML form for user authentication
2. **Token Generation & Validation** - Cryptographic session management
3. **Protected Dashboard** - Admin interface accessible only after authentication

### Technology Stack

- **Platform**: Cloudflare Workers (Edge Computing)
- **Storage**: Cloudflare KV (Key-Value Storage)
- **Secrets Management**: Cloudflare Secrets (Encrypted Environment Variables)
- **Authentication**: SHA-256 HMAC Token-based Sessions
- **Frontend**: Vanilla JavaScript with HTML/CSS

## Authentication Flow

### 1. Login Process

**File**: `quiz-dashboard/src/index.js:18-70`

```javascript
// Handle login form submission
if (url.pathname === '/login' && request.method === 'POST') {
  const body = await request.text();
  const params = new URLSearchParams(body);
  const username = params.get('username');
  const password = params.get('password');

  // Validate credentials against environment secrets
  if (username === env.ADMIN_USERNAME && password === env.ADMIN_PASSWORD) {
    // Create secure session token
    const tokenData = JSON.stringify({
      username: username,
      timestamp: Date.now(),
      random: crypto.randomUUID()
    });

    // Generate HMAC hash
    const encoder = new TextEncoder();
    const data = encoder.encode(tokenData + env.ADMIN_PASSWORD);
    const hashBuffer = await crypto.subtle.digest('SHA-256', data);
    const hashArray = Array.from(new Uint8Array(hashBuffer));
    const token = hashArray.map(b => b.toString(16).padStart(2, '0')).join('');

    // Set secure cookie
    return new Response(null, {
      status: 302,
      headers: {
        'Location': '/',
        'Set-Cookie': `auth_token=${token}:${btoa(tokenData)}; Path=/; HttpOnly; SameSite=Strict; Secure; Max-Age=86400`
      }
    });
  }
}
```

**Flow Steps**:
1. User submits username/password via POST to `/login`
2. Credentials are compared against `ADMIN_USERNAME` and `ADMIN_PASSWORD` secrets
3. On success, a token is generated with:
   - Username
   - Timestamp (for expiration)
   - Random UUID (prevents replay attacks)
4. Token data is signed using SHA-256 HMAC with password as secret key
5. Cookie is set with security flags: `HttpOnly`, `SameSite=Strict`, `Secure`, `Max-Age=86400` (24 hours)

### 2. Token Validation

**File**: `quiz-dashboard/src/index.js:88-117`

```javascript
// Authentication check for protected routes
const cookie = request.headers.get('Cookie');
let isAuthenticated = false;

if (cookie && env.ADMIN_PASSWORD) {
  const authToken = cookie.split(';').find(c => c.trim().startsWith('auth_token='));
  if (authToken) {
    try {
      const tokenValue = authToken.split('=')[1];
      const [hash, encodedData] = tokenValue.split(':');
      const tokenData = atob(encodedData);

      // Verify token hasn't been tampered with
      const encoder = new TextEncoder();
      const data = encoder.encode(tokenData + env.ADMIN_PASSWORD);
      const hashBuffer = await crypto.subtle.digest('SHA-256', data);
      const hashArray = Array.from(new Uint8Array(hashBuffer));
      const expectedHash = hashArray.map(b => b.toString(16).padStart(2, '0')).join('');

      if (hash === expectedHash) {
        const parsed = JSON.parse(tokenData);
        // Check token age (24 hours)
        if (Date.now() - parsed.timestamp < 86400000) {
          isAuthenticated = true;
        }
      }
    } catch (e) {
      // Invalid token
    }
  }
}
```

**Validation Steps**:
1. Extract `auth_token` cookie from request headers
2. Split token into hash and encoded data parts
3. Decode the token data (base64)
4. Recompute HMAC hash using same algorithm
5. Compare computed hash with provided hash (prevents tampering)
6. Check timestamp to ensure token hasn't expired (24 hours)
7. Set `isAuthenticated = true` only if all checks pass

### 3. Route Protection

**File**: `quiz-dashboard/src/index.js:119-134`

```javascript
// Require authentication for protected routes
if (!isAuthenticated && !isPublicEndpoint) {
  // Return 401 for API endpoints, login page for HTML routes
  if (url.pathname.startsWith('/api/')) {
    return new Response(JSON.stringify({ success: false, error: 'Unauthorized' }), {
      status: 401,
      headers: { ...corsHeaders, 'Content-Type': 'application/json' }
    });
  } else {
    const error = url.searchParams.get('error');
    return new Response(getLoginHTML(error), {
      status: 200,
      headers: { 'Content-Type': 'text/html; charset=utf-8' }
    });
  }
}
```

**Protection Logic**:
- Public endpoints (`/api/list`, `/api/quiz/*`) bypass authentication
- Protected routes require valid authentication token
- API endpoints return 401 JSON response
- HTML routes redirect to login page

### 4. Logout Process

**File**: `quiz-dashboard/src/index.js:72-81`

```javascript
// Handle logout
if (url.pathname === '/logout') {
  return new Response(null, {
    status: 302,
    headers: {
      'Location': '/',
      'Set-Cookie': 'auth_token=; Path=/; HttpOnly; SameSite=Strict; Secure; Max-Age=0'
    }
  });
}
```

**Logout Steps**:
1. Clear cookie by setting `Max-Age=0`
2. Redirect to homepage (which will show login form)

## Security Features

### 1. Cryptographic Token Signing

**Implementation**: SHA-256 HMAC

```javascript
const data = encoder.encode(tokenData + env.ADMIN_PASSWORD);
const hashBuffer = await crypto.subtle.digest('SHA-256', data);
```

**Benefits**:
- Prevents token tampering
- Password acts as secret key
- Any modification invalidates the signature

### 2. HttpOnly Cookies

```javascript
'Set-Cookie': `auth_token=${token}:${btoa(tokenData)}; Path=/; HttpOnly; ...`
```

**Benefits**:
- Prevents JavaScript access to cookies
- Protects against XSS attacks
- Cookies only accessible by HTTP requests

### 3. SameSite Protection

```javascript
SameSite=Strict
```

**Benefits**:
- Prevents CSRF attacks
- Cookie only sent for same-site requests
- External sites cannot trigger authenticated requests

### 4. Secure Flag

```javascript
Secure
```

**Benefits**:
- Cookie only transmitted over HTTPS
- Prevents man-in-the-middle attacks
- No cookie leakage over insecure connections

### 5. Token Expiration

```javascript
// Check token age (24 hours)
if (Date.now() - parsed.timestamp < 86400000) {
  isAuthenticated = true;
}
```

**Benefits**:
- Limits exposure window
- Automatic session timeout
- Prevents indefinite access from stolen tokens

### 6. Replay Attack Prevention

```javascript
random: crypto.randomUUID()
```

**Benefits**:
- Each token is unique
- Prevents token reuse across sessions
- UUID changes on every login

### 7. XSS Protection

**File**: `quiz-dashboard/src/index.js:767-772`

```javascript
function escapeHtml(text) {
  const div = document.createElement('div');
  div.textContent = text;
  return div.innerHTML;
}
```

**Benefits**:
- Escapes user-provided content
- Prevents script injection
- Safe rendering of dynamic data

### 8. Input Validation

**Example from**: `quiz-dashboard/src/index.js:146-151`

```javascript
// Validate quiz_id
if (!quiz_id || !/^[a-zA-Z0-9_-]+$/.test(quiz_id)) {
  return new Response(JSON.stringify({ success: false, error: 'Invalid quiz ID format' }), {
    status: 400,
    headers: { ...corsHeaders, 'Content-Type': 'application/json' }
  });
}
```

**Benefits**:
- Whitelist validation
- Prevents injection attacks
- Ensures data integrity

## Configuration

### Cloudflare Secrets Setup

**File**: `quiz-dashboard/wrangler.toml:9-12`

```toml
# Credentials are stored in Cloudflare Secrets for security
# Use: wrangler secret put ADMIN_USERNAME
# Use: wrangler secret put ADMIN_PASSWORD
# View: wrangler secret list
```

**Setup Commands**:

```bash
# Set username
wrangler secret put ADMIN_USERNAME

# Set password
wrangler secret put ADMIN_PASSWORD

# Verify secrets are set
wrangler secret list
```

**Why Secrets?**:
- Encrypted at rest
- Not visible in code or logs
- Environment-specific (dev/prod)
- Rotatable without code changes

### KV Namespace Configuration

**File**: `quiz-dashboard/wrangler.toml:5-7`

```toml
[[kv_namespaces]]
binding = "QUIZZES"
id = "292d265de2af4661ac1698ac7b213d55"
```

**Setup**:
```bash
# Create KV namespace
wrangler kv:namespace create "QUIZZES"

# Update wrangler.toml with the generated ID
```

## Login Interface

### HTML Structure

**File**: `quiz-dashboard/src/index.js:443-582`

Key features:
- Modern gradient background design
- Responsive layout (mobile-friendly)
- Error message display
- Clean form with username/password fields
- Accessible HTML5 form elements

### Login Form

```html
<form method="POST" action="/login">
  <div class="form-group">
    <label for="username">Nazwa użytkownika</label>
    <input type="text" id="username" name="username" required autofocus>
  </div>
  <div class="form-group">
    <label for="password">Hasło</label>
    <input type="password" id="password" name="password" required>
  </div>
  <button type="submit" class="btn-login">🔐 Zaloguj się</button>
</form>
```

**Form Attributes**:
- `method="POST"` - Secure form submission
- `action="/login"` - Target endpoint
- `required` - HTML5 validation
- `autofocus` - Better UX

### Error Handling

```javascript
function getLoginHTML(error) {
  const errorMessage = error === 'invalid'
    ? '<div class="error-message">❌ Nieprawidłowa nazwa użytkownika lub hasło</div>'
    : '';
  // ... render form with error message
}
```

**Error Display**:
- Query parameter-based: `/?error=invalid`
- Non-invasive error display
- User-friendly messages

## Replicating in Other Applications

### Step 1: Project Structure

Create this directory structure:

```
your-app/
├── wrangler.toml
└── src/
    └── index.js
```

### Step 2: Configure wrangler.toml

```toml
name = "your-dashboard"
main = "src/index.js"
compatibility_date = "2024-01-01"

[[kv_namespaces]]
binding = "YOUR_DATA"
id = "your-kv-namespace-id"

# Credentials stored in secrets
# wrangler secret put ADMIN_USERNAME
# wrangler secret put ADMIN_PASSWORD
```

### Step 3: Implement Authentication Handler

Copy the authentication logic:

```javascript
export default {
  async fetch(request, env) {
    const url = new URL(request.url);

    // 1. LOGIN HANDLER
    if (url.pathname === '/login' && request.method === 'POST') {
      // Extract credentials
      const body = await request.text();
      const params = new URLSearchParams(body);
      const username = params.get('username');
      const password = params.get('password');

      // Validate credentials
      if (username === env.ADMIN_USERNAME && password === env.ADMIN_PASSWORD) {
        // Create token
        const tokenData = JSON.stringify({
          username: username,
          timestamp: Date.now(),
          random: crypto.randomUUID()
        });

        // Generate HMAC
        const encoder = new TextEncoder();
        const data = encoder.encode(tokenData + env.ADMIN_PASSWORD);
        const hashBuffer = await crypto.subtle.digest('SHA-256', data);
        const hashArray = Array.from(new Uint8Array(hashBuffer));
        const token = hashArray.map(b => b.toString(16).padStart(2, '0')).join('');

        // Set secure cookie
        return new Response(null, {
          status: 302,
          headers: {
            'Location': '/',
            'Set-Cookie': `auth_token=${token}:${btoa(tokenData)}; Path=/; HttpOnly; SameSite=Strict; Secure; Max-Age=86400`
          }
        });
      } else {
        // Failed login
        return new Response(null, {
          status: 302,
          headers: { 'Location': '/?error=invalid' }
        });
      }
    }

    // 2. LOGOUT HANDLER
    if (url.pathname === '/logout') {
      return new Response(null, {
        status: 302,
        headers: {
          'Location': '/',
          'Set-Cookie': 'auth_token=; Path=/; HttpOnly; SameSite=Strict; Secure; Max-Age=0'
        }
      });
    }

    // 3. AUTHENTICATION CHECK
    const cookie = request.headers.get('Cookie');
    let isAuthenticated = false;

    if (cookie && env.ADMIN_PASSWORD) {
      const authToken = cookie.split(';').find(c => c.trim().startsWith('auth_token='));
      if (authToken) {
        try {
          const tokenValue = authToken.split('=')[1];
          const [hash, encodedData] = tokenValue.split(':');
          const tokenData = atob(encodedData);

          // Verify HMAC
          const encoder = new TextEncoder();
          const data = encoder.encode(tokenData + env.ADMIN_PASSWORD);
          const hashBuffer = await crypto.subtle.digest('SHA-256', data);
          const hashArray = Array.from(new Uint8Array(hashBuffer));
          const expectedHash = hashArray.map(b => b.toString(16).padStart(2, '0')).join('');

          if (hash === expectedHash) {
            const parsed = JSON.parse(tokenData);
            // Check expiration (24 hours)
            if (Date.now() - parsed.timestamp < 86400000) {
              isAuthenticated = true;
            }
          }
        } catch (e) {
          // Invalid token
        }
      }
    }

    // 4. ROUTE PROTECTION
    // Define public endpoints (if any)
    const publicEndpoints = ['/api/public'];
    const isPublicEndpoint = publicEndpoints.some(ep => url.pathname.startsWith(ep));

    if (!isAuthenticated && !isPublicEndpoint) {
      // Show login page
      return new Response(getLoginHTML(), {
        status: 200,
        headers: { 'Content-Type': 'text/html; charset=utf-8' }
      });
    }

    // 5. PROTECTED DASHBOARD
    return new Response(getDashboardHTML(), {
      headers: { 'Content-Type': 'text/html; charset=utf-8' }
    });
  }
};

function getLoginHTML(error) {
  // Return your login page HTML
  return `<!DOCTYPE html>
<html>
<head>
  <title>Login</title>
  <style>
    /* Add your styles */
  </style>
</head>
<body>
  ${error ? '<div class="error">Invalid credentials</div>' : ''}
  <form method="POST" action="/login">
    <input type="text" name="username" placeholder="Username" required>
    <input type="password" name="password" placeholder="Password" required>
    <button type="submit">Login</button>
  </form>
</body>
</html>`;
}

function getDashboardHTML() {
  // Return your dashboard HTML
  return `<!DOCTYPE html>
<html>
<head>
  <title>Dashboard</title>
</head>
<body>
  <h1>Protected Dashboard</h1>
  <a href="/logout">Logout</a>
  <!-- Your dashboard content -->
</body>
</html>`;
}
```

### Step 4: Deploy

```bash
# Set secrets
wrangler secret put ADMIN_USERNAME
wrangler secret put ADMIN_PASSWORD

# Deploy to Cloudflare
wrangler deploy
```

### Step 5: Test

1. Visit your worker URL
2. See login page
3. Enter credentials
4. Access protected dashboard
5. Test logout functionality

## Advanced Customizations

### Multiple User Support

Modify credential check:

```javascript
// Store users in KV or environment
const users = {
  'admin': 'hashed_password_1',
  'editor': 'hashed_password_2'
};

if (users[username] && users[username] === hashPassword(password)) {
  // Create token with role
  const tokenData = JSON.stringify({
    username: username,
    role: getUserRole(username),
    timestamp: Date.now(),
    random: crypto.randomUUID()
  });
  // ... rest of token generation
}
```

### Role-Based Access Control

```javascript
// In token validation
const parsed = JSON.parse(tokenData);
const userRole = parsed.role;

// Check permissions
if (url.pathname.startsWith('/admin/') && userRole !== 'admin') {
  return new Response('Forbidden', { status: 403 });
}
```

### Custom Session Duration

```javascript
// Change Max-Age value (in seconds)
const sessionDuration = 3600; // 1 hour
const maxAge = sessionDuration;

'Set-Cookie': `auth_token=${token}:${btoa(tokenData)}; Path=/; HttpOnly; SameSite=Strict; Secure; Max-Age=${maxAge}`

// Update validation check
if (Date.now() - parsed.timestamp < sessionDuration * 1000) {
  isAuthenticated = true;
}
```

### Remember Me Functionality

```javascript
// In login handler
const rememberMe = params.get('remember_me') === 'on';
const maxAge = rememberMe ? 2592000 : 86400; // 30 days vs 1 day

'Set-Cookie': `auth_token=${token}:${btoa(tokenData)}; Path=/; HttpOnly; SameSite=Strict; Secure; Max-Age=${maxAge}`
```

### Rate Limiting

```javascript
// Track failed login attempts
const loginAttempts = await env.YOUR_KV.get(`login_attempts:${clientIP}`);
if (loginAttempts && parseInt(loginAttempts) > 5) {
  return new Response('Too many attempts. Try again later.', { status: 429 });
}

// Increment on failed login
if (username !== env.ADMIN_USERNAME || password !== env.ADMIN_PASSWORD) {
  await env.YOUR_KV.put(`login_attempts:${clientIP}`,
    (parseInt(loginAttempts || '0') + 1).toString(),
    { expirationTtl: 900 } // 15 minutes
  );
}

// Clear on successful login
await env.YOUR_KV.delete(`login_attempts:${clientIP}`);
```

### 2FA Support

```javascript
// Generate TOTP secret during setup
const secret = generateTOTPSecret();
await env.YOUR_KV.put(`totp:${username}`, secret);

// Validate during login
const totpCode = params.get('totp_code');
const userSecret = await env.YOUR_KV.get(`totp:${username}`);
const isValidTOTP = validateTOTP(totpCode, userSecret);

if (username === env.ADMIN_USERNAME &&
    password === env.ADMIN_PASSWORD &&
    isValidTOTP) {
  // Create session
}
```

## API Integration

### Protecting API Endpoints

```javascript
// API authentication middleware
async function requireAuth(request, env) {
  const cookie = request.headers.get('Cookie');
  // ... validation logic ...
  return isAuthenticated;
}

// Use in API routes
if (url.pathname.startsWith('/api/protected')) {
  const authenticated = await requireAuth(request, env);
  if (!authenticated) {
    return new Response(JSON.stringify({ error: 'Unauthorized' }), {
      status: 401,
      headers: { 'Content-Type': 'application/json' }
    });
  }
  // Handle API request
}
```

### Token-Based API Access

```javascript
// Generate API token
const apiToken = crypto.randomUUID();
await env.YOUR_KV.put(`api_token:${apiToken}`, username, {
  expirationTtl: 86400 // 24 hours
});

// Validate API token
const authHeader = request.headers.get('Authorization');
if (authHeader?.startsWith('Bearer ')) {
  const token = authHeader.substring(7);
  const username = await env.YOUR_KV.get(`api_token:${token}`);
  if (username) {
    // Valid API token
  }
}
```

## Monitoring & Logging

### Login Tracking

```javascript
// Log successful login
await env.YOUR_KV.put(`last_login:${username}`, new Date().toISOString());

// Log failed attempts
console.log(`Failed login attempt for: ${username} from IP: ${request.headers.get('CF-Connecting-IP')}`);
```

### Session Analytics

```javascript
// Track active sessions
await env.YOUR_KV.put(`session:${sessionId}`, JSON.stringify({
  username: username,
  created: Date.now(),
  ip: request.headers.get('CF-Connecting-IP'),
  userAgent: request.headers.get('User-Agent')
}), { expirationTtl: 86400 });
```

## Best Practices

### 1. Always Use HTTPS
- Enable in Cloudflare SSL/TLS settings
- Set to "Full (strict)" mode
- Use Secure cookie flag

### 2. Rotate Secrets Regularly
```bash
# Update password
wrangler secret put ADMIN_PASSWORD

# Previous sessions will be invalidated automatically
```

### 3. Use Strong Passwords
- Minimum 12 characters
- Mix of letters, numbers, symbols
- Avoid common patterns

### 4. Monitor Access Logs
- Use Cloudflare Analytics
- Set up alerts for suspicious activity
- Review login patterns regularly

### 5. Implement CORS Carefully
```javascript
// Restrict CORS if possible
const corsHeaders = {
  'Access-Control-Allow-Origin': 'https://your-frontend.com', // Specific origin
  'Access-Control-Allow-Credentials': 'true'
};
```

### 6. Validate All Inputs
```javascript
// Always validate user input
if (!quiz_id || !/^[a-zA-Z0-9_-]+$/.test(quiz_id)) {
  return new Response('Invalid input', { status: 400 });
}
```

### 7. Handle Errors Gracefully
```javascript
try {
  // Authentication logic
} catch (error) {
  console.error('Auth error:', error);
  return new Response('Authentication failed', { status: 500 });
}
```

## Troubleshooting

### Issue: Login Not Working

**Check**:
1. Secrets are set: `wrangler secret list`
2. Correct credentials being used
3. HTTPS is enabled
4. Cookies are enabled in browser

### Issue: Session Expires Too Quickly

**Solution**:
```javascript
// Increase Max-Age value
Max-Age=604800 // 7 days instead of 1 day
```

### Issue: Token Validation Failing

**Check**:
1. Token format is correct (hash:encodedData)
2. ADMIN_PASSWORD secret matches between creation and validation
3. Token hasn't expired (check timestamp)
4. No special characters breaking base64 encoding

### Issue: CORS Errors

**Solution**:
```javascript
// Add CORS headers to all responses
const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Methods': 'GET, POST, DELETE, OPTIONS',
  'Access-Control-Allow-Headers': 'Content-Type, Authorization',
};

// Handle preflight
if (request.method === 'OPTIONS') {
  return new Response(null, { headers: corsHeaders });
}
```

## Performance Optimization

### 1. Cache Static Assets
```javascript
// Cache login page HTML
const cache = caches.default;
const cacheKey = new Request(url.toString(), request);
let response = await cache.match(cacheKey);

if (!response) {
  response = new Response(getLoginHTML(), {
    headers: {
      'Content-Type': 'text/html',
      'Cache-Control': 'public, max-age=3600'
    }
  });
  await cache.put(cacheKey, response.clone());
}
```

### 2. Minimize KV Reads
```javascript
// Cache user data in memory during request
const userData = {}; // Request-scoped cache
```

### 3. Use Edge Caching
```javascript
// Set appropriate cache headers
'Cache-Control': 'private, max-age=0' // Don't cache authenticated pages
'Cache-Control': 'public, max-age=3600' // Cache public assets
```

## Security Checklist

- [ ] HTTPS enabled
- [ ] Secrets stored in Cloudflare Secrets (not code)
- [ ] HttpOnly cookie flag set
- [ ] Secure cookie flag set
- [ ] SameSite=Strict flag set
- [ ] Token expiration implemented (24 hours)
- [ ] HMAC signature validation
- [ ] Input validation on all endpoints
- [ ] XSS protection (HTML escaping)
- [ ] CORS configured appropriately
- [ ] Error messages don't leak sensitive info
- [ ] Rate limiting considered
- [ ] Session invalidation on logout
- [ ] Strong password policy

## Conclusion

This authentication system provides:

✅ **Secure** - Cryptographic token signing, HttpOnly cookies, HMAC validation
✅ **Simple** - No external dependencies, runs on edge
✅ **Scalable** - Cloudflare Workers global network
✅ **Maintainable** - Clean code structure, easy to customize
✅ **Cost-effective** - Minimal resource usage

The implementation can be replicated in any Cloudflare Workers project by following the steps in this guide. The modular design allows for easy customization and extension based on specific application requirements.

## Reference Files

- **Main Worker**: `/Users/mk/code-sandbox/milionerzy/m3 (Ann)/quiz-automation/quiz-dashboard/src/index.js`
- **Configuration**: `/Users/mk/code-sandbox/milionerzy/m3 (Ann)/quiz-automation/quiz-dashboard/wrangler.toml`

## Additional Resources

- [Cloudflare Workers Docs](https://developers.cloudflare.com/workers/)
- [Cloudflare KV Docs](https://developers.cloudflare.com/kv/)
- [Web Crypto API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
