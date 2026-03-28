# Plan: API Auth + CRUD Platform

> Source PRD: `docs/prd-api-auth-crud.md`

## Architectural decisions

Durable decisions that apply across all phases:

- **Routes**: Versioned endpoints under `/api/v1`, with public read-only access only for categories/products list and detail routes.
- **Schema**: Core entities are `User`, `Session`, `OneTimeToken`, `Category`, and `Product`, with category self-reference via nullable `parentId`.
- **Key models**: Product belongs to exactly one category; category and product have immutable ownership (`userId`) after creation.
- **Authentication**: JWT access token (15 minutes) and refresh token (30 days) with rotation on refresh.
- **Authorization**: Role-based + ownership policy. `Admin` has full CRUD privileges without ownership reassignment; `User` can mutate only owned resources.
- **Session security**: Refresh tokens are stored hashed; logout invalidates all active sessions for the user.
- **Email flows**: Resend for verification and password reset links with one-time, expiring tokens.
- **Security controls**: Account lockout after 5 failed logins for 30 minutes and rate limiting on sensitive auth routes.
- **API behavior**: Consistent pagination and sorting query model with uniform response metadata.

---

## Phase 1: Minimal Auth Vertical Slice

**User stories**: 1, 2, 3, 4, 5, 6, 29, 30

### What to build

Deliver an end-to-end authentication baseline where a user can register, receive verification email, verify the account, log in only after verification, and fetch authenticated profile data through versioned API contracts.

### Acceptance criteria

- [ ] User registration creates an account with default `User` role and returns contract-compliant response.
- [ ] Verification flow supports one-time expiring token (15 minutes) and marks account as verified.
- [ ] Login is rejected for unverified users and accepted for verified users.
- [ ] Authenticated profile endpoint returns expected identity payload.
- [ ] Integration tests validate the whole register -> verify -> login -> me flow.

---

## Phase 2: Session Lifecycle and Account Recovery Slice

**User stories**: 7, 8, 9, 10, 11, 12, 27, 28, 30

### What to build

Implement robust session handling and recovery paths: refresh rotation, global logout, forgot/reset password, lockout behavior, and abuse protection on auth endpoints.

### Acceptance criteria

- [ ] Refresh endpoint rotates refresh token and preserves secure cookie behavior.
- [ ] Global logout invalidates all sessions for the authenticated user.
- [ ] Forgot/reset password works with one-time expiring token and rejects invalid or reused tokens.
- [ ] Account lockout activates after 5 failed login attempts for 30 minutes.
- [ ] Rate limiting is enforced on login/register/forgot-password/resend-verification routes.
- [ ] Integration and unit tests cover session security, lockout, and recovery paths.

---

## Phase 3: Public Catalog Read Slice

**User stories**: 13, 14, 15, 25, 26, 29, 30

### What to build

Expose public read-only catalog endpoints for categories and products, including detail retrieval, pagination, and sorting using stable API contracts.

### Acceptance criteria

- [ ] Public category list and detail endpoints are available without authentication.
- [ ] Public product list and detail endpoints are available without authentication.
- [ ] List endpoints support required pagination and sorting parameters.
- [ ] Response metadata for paginated resources is consistent and contract-compliant.
- [ ] Integration tests verify public access and query behavior.

---

## Phase 4: Category Ownership and Tree Management Slice

**User stories**: 16, 18, 19, 20, 21, 22, 25, 26, 30

### What to build

Deliver category management with ownership-aware write access, nested tree support, and domain integrity rules preventing invalid deletion scenarios.

### Acceptance criteria

- [ ] Authenticated users can create, update, and delete only owned categories unless they are admin.
- [ ] Admin can perform category CRUD without reassigning ownership.
- [ ] Category hierarchy supports arbitrary depth through parent-child relations.
- [ ] Category delete is blocked when products exist in the category.
- [ ] Integration tests verify role/ownership rules and tree constraints.

---

## Phase 5: Product Ownership and Inventory Rules Slice

**User stories**: 17, 18, 19, 20, 23, 24, 25, 26, 30

### What to build

Implement product write flows with ownership enforcement, single-category linkage, pricing/currency constraints, and non-negative stock validation.

### Acceptance criteria

- [ ] Authenticated users can create, update, and delete only owned products unless they are admin.
- [ ] Product ownership remains immutable after creation.
- [ ] Product creation/update enforces decimal price format with explicit currency.
- [ ] Stock validation rejects values below zero.
- [ ] Integration tests verify CRUD behavior and domain constraints.

---

## Phase 6: Admin User Management and Release Hardening Slice

**User stories**: 19, 20, 27, 28, 29, 30

### What to build

Complete admin-facing user management and finalize production-readiness controls across authorization boundaries, error contracts, and test stability.

### Acceptance criteria

- [ ] Admin-only user management endpoints are available and policy-compliant.
- [ ] Non-admin attempts to use admin user-management capabilities are rejected.
- [ ] Error responses are consistent across auth and domain routes.
- [ ] Security controls (lockout and rate limiting) remain valid under integration scenarios.
- [ ] Full automated test suite for unit + integration passes in CI-ready mode.
