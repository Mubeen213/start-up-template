# OAuth Authentication Process

A comprehensive guide to the Google OAuth flow, organization registration, and token management in the SaaS Risk Scanner application.

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Authentication Flow Diagram](#authentication-flow-diagram)
3. [API Endpoints](#api-endpoints)
4. [Step-by-Step Flow](#step-by-step-flow)
5. [Cookie & Token Management](#cookie--token-management)
6. [Organization Registration Logic](#organization-registration-logic)
7. [Error Handling](#error-handling)

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           FRONTEND (React + Vite)                       │
│  ┌──────────────┐  ┌──────────────────┐  ┌────────────────────────────┐ │
│  │ SignInPage   │  │ OAuthCallbackPage│  │ AuthContext (State Mgmt)   │ │
│  └──────────────┘  └──────────────────┘  └────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────┘
                                  │
                                  │ API Calls (withCredentials: true)
                                  ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         BACKEND (FastAPI)                               │
│  ┌──────────────┐  ┌──────────────────┐  ┌────────────────────────────┐ │
│  │ auth_routes  │  │ auth_service     │  │ user_authentication_svc    │ │
│  └──────────────┘  └──────────────────┘  └────────────────────────────┘ │
│                                                                          │
│  ┌──────────────┐  ┌──────────────────┐  ┌────────────────────────────┐ │
│  │ oauth_svc    │  │ token_service    │  │ Repositories               │ │
│  └──────────────┘  └──────────────────┘  └────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
                    ┌───────────────────────────┐
                    │     Google OAuth APIs     │
                    │  - Authorization Endpoint │
                    │  - Token Endpoint         │
                    │  - UserInfo Endpoint      │
                    └───────────────────────────┘
```

---

## Authentication Flow Diagram

```
┌──────────┐          ┌──────────┐          ┌──────────┐          ┌──────────┐
│ Frontend │          │ Backend  │          │  Google  │          │ Database │
└────┬─────┘          └────┬─────┘          └────┬─────┘          └────┬─────┘
     │                     │                     │                     │
     │ 1. GET /auth/google │                     │                     │
     │ ──────────────────> │                     │                     │
     │                     │                     │                     │
     │ 2. {authorization_url}                    │                     │
     │ <────────────────── │                     │                     │
     │                     │                     │                     │
     │ 3. Redirect to Google                     │                     │
     │ ─────────────────────────────────────────>│                     │
     │                     │                     │                     │
     │ 4. User grants consent                    │                     │
     │ <─────────────────────────────────────────│                     │
     │     (redirect with code + state)          │                     │
     │                     │                     │                     │
     │ 5. GET /auth/google/callback?code&state   │                     │
     │ ──────────────────> │                     │                     │
     │                     │                     │                     │
     │                     │ 6. Exchange code    │                     │
     │                     │ ───────────────────>│                     │
     │                     │                     │                     │
     │                     │ 7. {tokens}         │                     │
     │                     │ <───────────────────│                     │
     │                     │                     │                     │
     │                     │ 8. Fetch user info  │                     │
     │                     │ ───────────────────>│                     │
     │                     │                     │                     │
     │                     │ 9. {user_info}      │                     │
     │                     │ <───────────────────│                     │
     │                     │                     │                     │
     │                     │ 10. Create/Update User/Org               │
     │                     │ ────────────────────────────────────────>│
     │                     │                     │                     │
     │                     │ 11. Generate JWT tokens                  │
     │                     │ <────────────────────────────────────────│
     │                     │                     │                     │
     │ 12. Redirect + Set HTTP-only Cookies      │                     │
     │ <────────────────── │                     │                     │
     │                     │                     │                     │
     │ 13. GET /auth/me    │                     │                     │
     │ ──────────────────> │                     │                     │
     │                     │                     │                     │
     │ 14. {user_data}     │                     │                     │
     │ <────────────────── │                     │                     │
     │                     │                     │                     │
```

---

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/v1/auth/google` | GET | Initiate OAuth flow, returns authorization URL |
| `/api/v1/auth/google/callback` | GET | Handle OAuth callback, sets cookies, redirects |
| `/api/v1/auth/me` | GET | Get current authenticated user |
| `/api/v1/auth/refresh` | POST | Refresh access token |
| `/api/v1/auth/logout` | POST | Logout and clear tokens |

---

## Step-by-Step Flow

### Step 1: Initiate Google OAuth

**Frontend** (`SignInPage.tsx`):
```typescript
const handleGoogleSignIn = async () => {
  const callbackUrl = `${window.location.origin}/auth/callback`;
  sessionStorage.setItem("auth_redirect", from); // Store post-login redirect
  const response = await getGoogleAuthUrl(callbackUrl);
  window.location.href = response.data.authorization_url;
};
```

**Request:**
```http
GET /api/v1/auth/google?redirect_uri=http://localhost:5173/auth/callback
```

**Backend Processing:**
1. Validates `redirect_uri` against allowed list
2. Fetches OAuth config from database (google-workspace provider)
3. Generates secure random `state` token
4. Stores state with `frontend_redirect_uri` in memory

**Response:**
```json
{
  "meta": {
    "request_id": "abc123",
    "timestamp": "2025-11-29T10:00:00Z"
  },
  "data": {
    "authorization_url": "https://accounts.google.com/o/oauth2/v2/auth?client_id=...&redirect_uri=...&scope=...&state=xyz789&response_type=code&access_type=offline&prompt=consent"
  },
  "error": null
}
```

**State After Step 1:**
```
Frontend: User is redirected to Google consent page
Backend State Store: { "xyz789": { "provider_slug": "google-workspace", "frontend_redirect_uri": "http://localhost:5173/auth/callback" } }
```

---

### Step 2: User Grants Consent at Google

Google displays consent screen. User approves access.

**Google redirects to backend:**
```http
GET /api/v1/auth/google/callback?code=AUTH_CODE_FROM_GOOGLE&state=xyz789
```

---

### Step 3: Backend Processes OAuth Callback

**Backend Processing:**

```python
# 1. Validate state token
state_data = oauth_service.validate_and_consume_state(state)
# Returns: { "provider_slug": "google-workspace", "frontend_redirect_uri": "http://localhost:5173/auth/callback" }

# 2. Exchange authorization code for tokens
tokens = await oauth_service.exchange_code_for_tokens(provider, config, code)
# Returns: OAuthTokens(access_token="...", id_token="...", refresh_token="...", expires_in=3600)

# 3. Fetch user info from Google
user_info = await oauth_service.fetch_user_info(provider, config, tokens.id_token)
# Returns: OAuthUserInfo(provider_user_id="...", email="user@company.com", full_name="John Doe", ...)

# 4. Authenticate user (create/update in database)
auth_result = await user_authentication_service.authenticate_with_oauth(conn, user_info)
```

**User Authentication Logic (3 scenarios):**

| Scenario | Detection | Action |
|----------|-----------|--------|
| Existing User | `provider_id` match | Update profile, generate tokens |
| Invited User | Email match with `PENDING_INVITATION` status | Link provider_id, activate user, generate tokens |
| New Signup | No match | Create organization + user, generate tokens |

---

### Step 4: Set Cookies and Redirect

**Backend Response (Redirect):**
```http
HTTP/1.1 302 Found
Location: http://localhost:5173/auth/callback?success=true&is_new_user=false
Set-Cookie: access_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...; Path=/; HttpOnly; SameSite=Lax; Max-Age=3600
Set-Cookie: refresh_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...; Path=/; HttpOnly; SameSite=Lax; Max-Age=604800
```

**Cookie Configuration:**
```python
cookie_settings = {
    "httponly": True,      # Prevents JavaScript access (XSS protection)
    "secure": is_production,  # HTTPS only in production
    "samesite": "lax",     # CSRF protection
    "path": "/",           # Available for all routes
}
```

**State After Step 4:**
```
Browser Cookies:
  - access_token: JWT (expires in 1 hour)
  - refresh_token: JWT (expires in 7 days)
  
URL: http://localhost:5173/auth/callback?success=true&is_new_user=false
```

---

### Step 5: Frontend Handles Callback

**Frontend** (`OAuthCallbackPage.tsx`):
```typescript
const processCallback = async () => {
  // Check for success in URL params
  const success = searchParams.get("success");
  if (success !== "true") {
    setError("Invalid callback response");
    return;
  }

  // Fetch user info (cookies sent automatically)
  const userResponse = await getCurrentUser();
  
  if (userResponse.data) {
    loginWithCookies(userResponse.data);  // Update React state
    navigate(redirectPath, { replace: true });
  }
};
```

**Request (GET /auth/me):**
```http
GET /api/v1/auth/me
Cookie: access_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Backend Token Extraction:**
```python
def _extract_token(credentials, access_token_cookie):
    # 1. First check Authorization header
    if credentials is not None:
        return credentials.credentials
    # 2. Fall back to cookie
    if access_token_cookie:
        return access_token_cookie
    return None
```

**Response:**
```json
{
  "meta": {
    "request_id": "def456",
    "timestamp": "2025-11-29T10:00:05Z"
  },
  "data": {
    "id": 1,
    "email": "john@company.com",
    "full_name": "John Doe",
    "avatar_url": "https://lh3.googleusercontent.com/...",
    "email_verified": true,
    "status": "active",
    "last_login_at": "2025-11-29T10:00:02Z",
    "role": {
      "id": 1,
      "name": "owner",
      "display_name": "Owner"
    },
    "organization": {
      "id": 1,
      "name": "Company",
      "slug": "company-abc123",
      "domain": "company.com",
      "logo_url": null,
      "status": "active",
      "plan": {
        "id": 1,
        "name": "free",
        "display_name": "Free",
        "max_users": 5,
        "max_apps": 10
      }
    }
  },
  "error": null
}
```

**Final State:**
```
AuthContext:
  - user: { id: 1, email: "john@company.com", ... }
  - isAuthenticated: true
  - isLoading: false

Browser: Redirected to /dashboard
```

---

## Cookie & Token Management

### Token Types

| Token | Location | Expiry | Purpose |
|-------|----------|--------|---------|
| Access Token | HTTP-only Cookie | 1 hour | API authentication |
| Refresh Token | HTTP-only Cookie | 7 days | Obtain new access tokens |

### Access Token Payload

```json
{
  "sub": "1",
  "type": "access",
  "user_id": 1,
  "org_id": 1,
  "role": "owner",
  "email": "john@company.com",
  "iat": 1732874400,
  "exp": 1732878000
}
```

### Refresh Token Payload

```json
{
  "sub": "1",
  "type": "refresh",
  "user_id": 1,
  "jti": "550e8400-e29b-41d4-a716-446655440000",
  "iat": 1732874400,
  "exp": 1733479200
}
```

### Token Refresh Flow

**Request:**
```http
POST /api/v1/auth/refresh
Content-Type: application/json

{
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Response:**
```json
{
  "meta": {
    "request_id": "ghi789",
    "timestamp": "2025-11-29T11:00:00Z"
  },
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "token_type": "Bearer",
    "expires_in": 3600
  },
  "error": null
}
```

### Frontend Auto-Refresh (Axios Interceptor)

```typescript
apiClient.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401 && !originalRequest._retry) {
      originalRequest._retry = true;
      
      const refreshToken = getRefreshToken();
      if (refreshToken) {
        const response = await axios.post(`${API_BASE_URL}/auth/refresh`, 
          { refresh_token: refreshToken },
          { withCredentials: true }
        );
        
        const { access_token, refresh_token } = response.data.data;
        setTokens(access_token, refresh_token);
        
        // Retry original request with new token
        return apiClient(originalRequest);
      }
    }
    return Promise.reject(error);
  }
);
```

---

## Organization Registration Logic

### Domain Validation

```python
# Personal domains are blocked
BLOCKED_DOMAINS = ["gmail.com", "outlook.com", "yahoo.com", ...]

def is_valid_company_domain(email: str) -> bool:
    domain = extract_domain(email)
    return domain not in BLOCKED_DOMAINS
```

### New Organization Flow

When a user with a new company domain signs up:

```python
async def _process_new_signup(self, conn, user_info):
    domain = extract_domain(user_info.email)  # "company.com"
    
    # 1. Check if organization already exists for this domain
    existing_org = await organization_repository.find_by_domain(conn, domain)
    if existing_org:
        return AuthResult(success=False, error_code=AuthErrorCode.ORGANIZATION_EXISTS)
    
    # 2. Get free plan
    free_plan = await plan_repository.find_by_name(conn, "free")
    
    # 3. Get owner role
    owner_role = await role_repository.find_by_name(conn, "owner")
    
    # 4. Generate unique slug
    org_slug = await self._generate_unique_slug(conn, domain)  # "company-abc123"
    
    # 5. Create organization
    organization = await organization_repository.create(conn, CreateOrganizationDTO(
        name="Company",           # Derived from domain
        slug=org_slug,
        domain=domain,
        plan_id=free_plan.id,
        status="active",
    ))
    
    # 6. Create user as owner
    user = await user_repository.create(conn, CreateUserDTO(
        organization_id=organization.id,
        role_id=owner_role.id,
        email=user_info.email,
        full_name=user_info.full_name,
        avatar_url=user_info.avatar_url,
        provider_id=user_info.provider_user_id,
        email_verified=user_info.email_verified,
        status="active",
        joined_at=datetime.utcnow(),
        last_login_at=datetime.utcnow(),
    ))
    
    return await self._build_auth_response(conn, user.id, is_new_user=True)
```

### Database Changes

**After new signup:**

```sql
-- Organizations table
INSERT INTO organizations (name, slug, domain, plan_id, status, created_at)
VALUES ('Company', 'company-abc123', 'company.com', 1, 'active', NOW());

-- Users table
INSERT INTO users (organization_id, role_id, email, full_name, avatar_url, 
                   provider_id, email_verified, status, joined_at, last_login_at)
VALUES (1, 1, 'john@company.com', 'John Doe', 'https://...', 
        'google_12345', true, 'active', NOW(), NOW());
```

---

## Error Handling

### Error Response Format

```json
{
  "meta": {
    "request_id": "xyz789",
    "timestamp": "2025-11-29T10:00:00Z"
  },
  "data": null,
  "error": {
    "code": "INVALID_EMAIL_DOMAIN",
    "message": "Personal email domains are not allowed. Please use your company email.",
    "target": null,
    "details": null
  }
}
```

### Common Error Codes

| Code | Description | HTTP Status |
|------|-------------|-------------|
| `INVALID_REDIRECT_URI` | Redirect URI not in allowed list | 400 |
| `INVALID_OAUTH_STATE` | State token invalid or expired | 400 |
| `OAUTH_TOKEN_EXCHANGE_FAILED` | Failed to exchange code for tokens | 400 |
| `INVALID_EMAIL_DOMAIN` | Personal email (Gmail, etc.) used | 400 |
| `ORGANIZATION_EXISTS` | Domain already registered | 409 |
| `USER_SUSPENDED` | User account is suspended | 403 |
| `ORGANIZATION_SUSPENDED` | Organization is suspended | 403 |
| `INVALID_REFRESH_TOKEN` | Refresh token invalid or expired | 401 |

### OAuth Callback Error Redirect

On error, backend redirects with error params:

```http
HTTP/1.1 302 Found
Location: http://localhost:5173/auth/callback?error=INVALID_EMAIL_DOMAIN&error_message=Personal%20email%20domains%20are%20not%20allowed
```

Frontend handles and displays error:

```typescript
const errorParam = searchParams.get("error");
const errorMessage = searchParams.get("error_message");

if (errorParam) {
  setError(errorMessage || "Authentication failed");
  return;
}
```

---

## Logout Flow

**Request:**
```http
POST /api/v1/auth/logout
Cookie: access_token=...; refresh_token=...
Content-Type: application/json

{
  "refresh_token": ""
}
```

**Backend Processing:**
```python
async def logout(response, current_user, request, refresh_token_cookie):
    # Use refresh token from request body or cookie
    refresh_token = request.refresh_token or refresh_token_cookie or ""
    
    # TODO: Invalidate refresh token (blacklist)
    await auth_service.logout(refresh_token)
    
    # Clear auth cookies
    response.delete_cookie(key="access_token", path="/")
    response.delete_cookie(key="refresh_token", path="/")
    
    return LogoutResponse(message="Successfully logged out")
```

**Response:**
```http
HTTP/1.1 200 OK
Set-Cookie: access_token=; Path=/; Max-Age=0
Set-Cookie: refresh_token=; Path=/; Max-Age=0

{
  "meta": {
    "request_id": "jkl012",
    "timestamp": "2025-11-29T12:00:00Z"
  },
  "data": {
    "message": "Successfully logged out"
  },
  "error": null
}
```

**Frontend:**
```typescript
const logout = useCallback(async () => {
  try {
    await logoutApi("");
  } catch {
    // Ignore errors - still clear local state
  }
  clearTokens();  // Clear localStorage
  setUser(null);  // Clear React state
}, []);
```

---

## Security Features

| Feature | Implementation |
|---------|----------------|
| XSS Protection | HTTP-only cookies prevent JavaScript access to tokens |
| CSRF Protection | SameSite=Lax cookies + state parameter in OAuth |
| Token Expiry | Short-lived access tokens (1 hour), refresh tokens (7 days) |
| Secure Transport | Secure flag on cookies in production (HTTPS only) |
| Domain Validation | Block personal email domains |
| State Validation | Cryptographically random state tokens consumed after single use |