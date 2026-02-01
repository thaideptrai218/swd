---
phase: 3
title: "Authentication & Authorization - NextAuth.js + RBAC"
status: pending
priority: P1
effort: 24h
dependencies: [2]
blocks: [4, 5, 6, 7, 8, 9, 10, 11, 12, 13]
---

# Phase 03: Authentication & Authorization - NextAuth.js + RBAC

## Context Links

- [Tech Stack](../../docs/tech-stack.md) - NextAuth.js, OAuth2
- [Multi-tenant Architecture](../reports/researcher-260201-2254-multitenant-architecture.md) - Tenant context from JWT
- [Phase 02](phase-02-database-schema-multitenant-models-rls.md) - User table, UserRole enum

## Overview

**Priority:** P1 - Critical Path
**Status:** Pending
**Description:** Implement authentication via NextAuth.js (Google OAuth + email/password credentials) and RBAC authorization with 4 roles: CUSTOMER, HOSTEL_STAFF, HOSTEL_ADMIN, SUPER_ADMIN. JWT tokens carry tenant_id + role for RLS integration.

## Key Insights

- NextAuth.js v5 (Auth.js) supports edge runtime; works with App Router middleware
- JWT must include `tenant_id` + `role` for both frontend route protection and backend RLS
- Customers exist outside tenant scope (can book across hostels); hostel staff/admin are tenant-scoped
- NestJS Guards handle role-based endpoint protection
- Password hashing via bcrypt; OAuth2 users have no password

## Requirements

### Functional
- Google OAuth login (customer + hostel admin)
- Email/password login (all roles)
- Registration: customer self-signup; hostel admin creates staff accounts
- JWT with claims: `userId`, `tenantId`, `role`, `email`
- Role-based route guards (NestJS) and middleware (Next.js)
- Password reset via email token
- Session management with Redis-backed refresh tokens

### Non-Functional
- Auth flow < 2s end-to-end
- JWT expiry: 15min access token, 7-day refresh token
- Rate limit: 5 login attempts per minute per IP
- bcrypt cost factor: 12 rounds

## Architecture

```
Browser                    Next.js Middleware          NestJS API
  │                             │                        │
  ├── Login (credentials) ──────┤                        │
  │                             ├── POST /api/auth ──────┤
  │                             │                        ├── Validate credentials
  │                             │                        ├── Generate JWT (userId, tenantId, role)
  │                             │                        ├── Store refresh token in Redis
  │   <── Set httpOnly cookie ──┤   <── JWT response ────┤
  │                             │                        │
  ├── Protected page request ───┤                        │
  │                             ├── Verify JWT ──────────┤
  │                             ├── Check role ──────────┤
  │                             ├── Extract tenantId ────┤
  │   <── Page or redirect ─────┤                        │
```

### Role Permissions Matrix

| Resource | CUSTOMER | HOSTEL_STAFF | HOSTEL_ADMIN | SUPER_ADMIN |
|----------|----------|--------------|--------------|-------------|
| Search hostels | R | - | - | R |
| Book beds | CRU | - | - | CRUD |
| Own bookings | RU | - | - | CRUD |
| Property inventory | - | R | CRUD | CRUD |
| Booking management | - | RU | CRUD | CRUD |
| Staff accounts | - | - | CRU | CRUD |
| Tenant settings | - | - | RU | CRUD |
| All tenants | - | - | - | CRUD |
| System config | - | - | - | CRUD |

## Related Code Files

### Create
- `apps/api/src/modules/auth/auth.module.ts`
- `apps/api/src/modules/auth/auth.controller.ts`
- `apps/api/src/modules/auth/auth.service.ts`
- `apps/api/src/modules/auth/strategies/jwt.strategy.ts`
- `apps/api/src/modules/auth/strategies/local.strategy.ts`
- `apps/api/src/modules/auth/guards/jwt-auth.guard.ts`
- `apps/api/src/modules/auth/guards/roles.guard.ts`
- `apps/api/src/modules/auth/decorators/roles.decorator.ts`
- `apps/api/src/modules/auth/decorators/current-user.decorator.ts`
- `apps/api/src/modules/auth/dto/login.dto.ts`
- `apps/api/src/modules/auth/dto/register.dto.ts`
- `apps/web/src/lib/auth-config.ts` - NextAuth.js configuration
- `apps/web/src/middleware.ts` - Route protection middleware
- `packages/shared/src/types/auth-types.ts` - Shared auth types

### Modify
- `apps/api/src/app.module.ts` - Import AuthModule
- `apps/api/prisma/schema.prisma` - Add Account/Session models for NextAuth

## Implementation Steps

1. **Install auth dependencies**
   - API: `@nestjs/passport`, `@nestjs/jwt`, `passport-jwt`, `passport-local`, `bcrypt`
   - Web: `next-auth@beta` (v5), `@auth/prisma-adapter`

2. **Configure NextAuth.js in Next.js**
   ```typescript
   // apps/web/src/lib/auth-config.ts
   export const authConfig = {
     providers: [
       Google({ clientId, clientSecret }),
       Credentials({
         authorize: async (credentials) => {
           // Call NestJS API to validate
           const res = await fetch(`${API_URL}/auth/login`, { ... });
           return res.json();
         }
       })
     ],
     callbacks: {
       jwt({ token, user }) {
         if (user) {
           token.tenantId = user.tenantId;
           token.role = user.role;
         }
         return token;
       },
       session({ session, token }) {
         session.user.tenantId = token.tenantId;
         session.user.role = token.role;
         return session;
       }
     }
   };
   ```

3. **Implement NestJS auth module**
   - LocalStrategy: validate email/password, return user with tenant context
   - JwtStrategy: extract and validate JWT, set user on request
   - AuthService: login, register, refresh token, password reset

4. **Create RBAC guards**
   ```typescript
   @Injectable()
   export class RolesGuard implements CanActivate {
     canActivate(context: ExecutionContext): boolean {
       const requiredRoles = this.reflector.get<UserRole[]>('roles', context.getHandler());
       const { user } = context.switchToHttp().getRequest();
       return requiredRoles.some(role => user.role === role);
     }
   }
   ```

5. **Create Next.js middleware for route protection**
   ```typescript
   // apps/web/src/middleware.ts
   export default auth((req) => {
     const { pathname } = req.nextUrl;
     const role = req.auth?.user?.role;
     if (pathname.startsWith('/dashboard') && role !== 'HOSTEL_ADMIN' && role !== 'HOSTEL_STAFF') {
       return NextResponse.redirect('/login');
     }
     if (pathname.startsWith('/admin') && role !== 'SUPER_ADMIN') {
       return NextResponse.redirect('/');
     }
   });
   ```

6. **Implement password reset flow**
   - Generate secure token (crypto.randomBytes), store hashed in DB with expiry
   - Send email via SendGrid (or queue for Phase 11)
   - Reset endpoint validates token, updates password hash

7. **Redis session management**
   - Store refresh tokens in Redis with TTL
   - On token refresh, rotate refresh token (one-time use)
   - On logout, delete refresh token from Redis

8. **Write auth tests**
   - Login with valid/invalid credentials
   - JWT token contains correct claims
   - Role guard blocks unauthorized access
   - Refresh token rotation works
   - Password reset flow end-to-end

## Todo List

- [ ] Install auth dependencies (API + Web)
- [ ] Configure NextAuth.js with Google + Credentials providers
- [ ] Implement NestJS AuthModule (controller, service, strategies)
- [ ] Create JWT strategy with tenant_id extraction
- [ ] Create RolesGuard and @Roles() decorator
- [ ] Create @CurrentUser() param decorator
- [ ] Implement Next.js route protection middleware
- [ ] Implement password reset flow
- [ ] Configure Redis for refresh token storage
- [ ] Write login/register DTOs with validation
- [ ] Add rate limiting on auth endpoints
- [ ] Write unit tests for auth service
- [ ] Write integration tests for auth flow
- [ ] Test RBAC across all role combinations

## Success Criteria

- Google OAuth login works end-to-end
- Email/password login returns JWT with tenant_id + role
- RolesGuard blocks unauthorized API access (verified by test)
- Next.js middleware redirects unauthenticated users
- Refresh token rotation works; old tokens rejected
- Rate limiting blocks brute force attempts

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| NextAuth v5 breaking changes | Medium | High | Pin exact version; test on upgrade |
| JWT size too large | Low | Low | Only include essential claims; fetch full user on demand |
| OAuth callback URL mismatch | Medium | Medium | Document exact callback URLs per environment |
| Token leaked via XSS | Low | High | httpOnly cookies; CSP headers; no localStorage tokens |

## Security Considerations

- Passwords hashed with bcrypt (12 rounds); never stored in plain text
- JWT in httpOnly, Secure, SameSite=Strict cookies
- CSRF protection via NextAuth.js built-in tokens
- Rate limiting: 5 attempts/min/IP on login endpoints
- OAuth state parameter prevents CSRF on OAuth flow
- Refresh token rotation: one-time use, detect reuse = revoke all user sessions
- `tenant_id` in JWT is signed; cannot be tampered

## Next Steps

- Phase 04: Tenant Management (uses auth for admin registration)
- Phase 05: Property & Inventory (uses RBAC guards)
