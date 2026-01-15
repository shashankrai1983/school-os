# Authentication & Authorization

## Overview

NextAuth.js for authentication with custom RBAC (Role-Based Access Control).

## Authentication Flow

1. User visits `{tenant}.schoolos.app`
2. Tenant slug extracted from subdomain
3. User logs in via provider (credentials/Google/Microsoft)
4. JWT issued with tenantId and role
5. Token used for subsequent API requests

## Auth Providers

### Credentials

```typescript
// Email + Password login
CredentialsProvider({
  credentials: {
    email: { type: "email" },
    password: { type: "password" },
  },
  authorize: async (credentials, req) => {
    const tenantSlug = req.headers["x-tenant-slug"];
    const user = await authService.validateCredentials(
      tenantSlug,
      credentials.email,
      credentials.password,
    );
    return user;
  },
});
```

### Google OAuth

- Enabled per tenant in settings
- Maps to existing user by email

### Microsoft OAuth

- For schools using Office 365
- Maps to existing user by email

### Magic Link

- Passwordless email authentication
- 15-minute expiry

## JWT Structure

```typescript
{
  sub: string,          // User ID
  tenantId: string,     // Tenant ID
  tenantSlug: string,   // Tenant subdomain
  role: UserRole,       // User's role
  permissions: string[], // Explicit permissions
  iat: number,
  exp: number           // 24-hour expiry
}
```

## User Roles

```typescript
enum UserRole {
  SUPER_ADMIN = "super_admin", // Platform-level (cross-tenant)
  SCHOOL_ADMIN = "school_admin", // Full school access
  PRINCIPAL = "principal", // Academic oversight
  TEACHER = "teacher", // Class/subject management
  ACCOUNTANT = "accountant", // Finance access
  LIBRARIAN = "librarian", // Library access
  TRANSPORT_MANAGER = "transport_manager",
  HOSTEL_WARDEN = "hostel_warden",
  PARENT = "parent", // Child info access
  STUDENT = "student", // Own info access
}
```

## Permission Format

Pattern: `module:resource:action`

```typescript
// Examples
"academic:student:read";
"academic:student:write";
"academic:attendance:mark";
"finance:fee:collect";
"finance:fee:waive";
"communication:notice:send";
"communication:notice:approve";
```

## Role-Permission Mapping

```typescript
const rolePermissions: Record<UserRole, string[]> = {
  [UserRole.TEACHER]: [
    "academic:student:read",
    "academic:attendance:mark",
    "academic:grades:write",
    "communication:message:send",
  ],
  [UserRole.ACCOUNTANT]: [
    "finance:fee:read",
    "finance:fee:collect",
    "finance:expense:read",
    "finance:expense:write",
  ],
  // ... see packages/shared/src/permissions.ts
};
```

## Authorization Middleware

```typescript
// API route protection
fastify.get("/students", {
  preHandler: [
    fastify.authenticate, // Verify JWT
    fastify.authorize(["academic:student:read"]), // Check permission
  ],
  handler: studentController.list,
});
```

## Frontend Permission Check

```typescript
// Hook for permission checking
const { hasPermission, hasRole } = useAuth();

// In component
{hasPermission('academic:student:write') && (
  <Button onClick={createStudent}>Add Student</Button>
)}

// Role check
{hasRole(['school_admin', 'principal']) && (
  <AdminSettings />
)}
```

## Session Management

- JWT stored in httpOnly cookie
- Refresh token for session extension
- Session invalidation on password change
- Max 5 concurrent sessions per user

## Password Requirements

- Minimum 8 characters
- At least one uppercase
- At least one number
- At least one special character
- Not in common password list

## Security Features

- Account lockout after 5 failed attempts (15 min)
- Password reset via email (1-hour expiry)
- 2FA optional (TOTP)
- Login activity logging
- Suspicious activity alerts
