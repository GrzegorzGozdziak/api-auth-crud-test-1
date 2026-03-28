# PRD: API Node.js + TypeScript + Express + Prisma + SQLite

## Problem Statement

Aplikacja API oparta o Node.js, TypeScript, Express, Prisma i SQLite ma model CRUD dla uzytkownikow, kategorii i produktow, ale brakuje kompletnego i bezpiecznego systemu tozsamosci oraz dostepu. Potrzebny jest pelny flow kont: rejestracja, logowanie, wylogowanie, potwierdzenie maila i reset hasla, wraz z kontrola dostepu oparta o role i ownership zasobow.

## Solution

Wdrozenie wersjonowanego API `/api/v1` z:

- JWT (access + refresh)
- tokenami przechowywanymi w `httpOnly` cookies
- rotacja refresh tokena i przechowywanie jego hasha
- autoryzacja oparta o role (`Admin`, `User`) i ownership
- publiczny odczyt kategorii oraz produktow
- paginacja i sortowanie list
- ochrona przed naduzyciami (rate limiting + lockout konta)
- testy integracyjne i jednostkowe

## User Stories

1. As a new user, I want to create an account with email and password, so that I can access protected features.
2. As a new user, I want my account to default to the `User` role, so that role assignment is predictable and secure.
3. As a new user, I want to receive an email verification link, so that I can confirm ownership of my email address.
4. As a new user, I want the verification link to expire after 15 minutes, so that account activation is secure.
5. As an unverified user, I want login to be blocked until verification, so that only verified identities can authenticate.
6. As a verified user, I want to log in and receive secure cookies, so that my session is protected from JavaScript access.
7. As an authenticated user, I want silent session renewal using refresh tokens, so that I can stay logged in without frequent reauthentication.
8. As a security-sensitive user, I want refresh tokens to rotate, so that token theft risk is reduced.
9. As a user, I want to log out from all devices at once, so that all active sessions become invalid.
10. As a user who forgot a password, I want to request a reset email, so that I can regain account access.
11. As a user resetting password, I want to use a one-time expiring token, so that reset links cannot be reused.
12. As a user, I want password reset tokens invalidated after use, so that account recovery is safe.
13. As a guest, I want to browse categories publicly, so that I can discover product taxonomy without logging in.
14. As a guest, I want to browse products publicly, so that I can view the catalog without authentication.
15. As a guest, I want to view category and product details by id or slug, so that URLs are flexible.
16. As a user, I want to create categories tied to my account, so that ownership is explicit.
17. As a user, I want to create products inside categories, so that catalog data is organized.
18. As a user, I want to edit and delete only my own categories and products, so that ownership boundaries are enforced.
19. As an admin, I want to manage users, categories and products, so that platform operations are possible.
20. As an admin, I want to perform CRUD without changing original owner (`userId`), so that ownership provenance is preserved.
21. As a user, I want nested categories in a tree structure, so that taxonomy can be deep and expressive.
22. As a user, I want category deletion blocked when products exist, so that data integrity is maintained.
23. As a user, I want product prices stored as decimal with currency, so that monetary values are accurate and explicit.
24. As a user, I want stock to never go below zero, so that inventory stays valid.
25. As a client integrator, I want consistent pagination metadata, so that UI pagination is easy to implement.
26. As a client integrator, I want list sorting controls, so that users can order results predictably.
27. As a security engineer, I want account lockout after repeated failed logins, so that brute-force attacks are limited.
28. As a security engineer, I want rate limiting on auth endpoints, so that abuse and email spam are reduced.
29. As a developer, I want versioned endpoints under `/api/v1`, so that future API changes are non-breaking.
30. As a QA engineer, I want integration and unit tests for critical auth and domain flows, so that regressions are detected early.

## Implementation Decisions

- API prefix: `/api/v1`
- Public endpoints: `GET /categories`, `GET /categories/:idOrSlug`, `GET /products`, `GET /products/:idOrSlug`
- Auth model: JWT access token (15 min) + refresh token (30 dni), rotacja refresh tokena
- Refresh token trzymany jako hash w bazie
- Cookies: `httpOnly`, `secure=true`, `sameSite=none` (frontend i API na roznych domenach)
- CORS z `credentials=true` i whitelista originow
- Role: `Admin`, `User` (domyslnie `User`)
- `Admin` ma pelny CRUD bez mozliwosci zmiany ownera (`userId`)
- `User` moze modyfikowac tylko wlasny profil i swoje zasoby
- Kategorie: self-reference przez `parentId` (dowolna glebokosc)
- Zakaz usuniecia kategorii, jezeli ma produkty
- Produkt nalezy do jednej kategorii
- `price`: decimal(10,2), oddzielne pole `currency`
- `stock` nie moze byc mniejszy niz 0
- Blokada konta: 5 nieudanych logowan => 30 minut lockout
- Rate limiting dla `login`, `register`, `forgot-password`, `resend-verification`
- Email provider: Resend
- Brak logowania przed `emailVerified=true`
- Verify token i reset token jednorazowe, hashowane, z TTL

## Testing Decisions

- Testujemy zachowanie zewnetrzne i kontrakty API, nie detale implementacji
- Stack: `Vitest` + `Supertest`
- Testy integracyjne:
  - register, verify-email, login, refresh, logout-all
  - publiczne listowanie i details categories/products
  - autoryzacja roli i ownership
  - lockout i rate limiting
  - ograniczenia domenowe (np. usuwanie kategorii z produktami)
  - paginacja i sortowanie
- Testy jednostkowe:
  - auth service
  - token/session service
  - email token service
  - authorization policy service

## Out of Scope

- Frontend UI
- OAuth / social login
- Migracja na inna baze niz SQLite
- Zaawansowana analityka i raportowanie

## Further Notes

- Projekt greenfield: warto od poczatku utrzymac stabilne, glebokie moduly auth/session/policy/email.
- Konfiguracja CORS + cookies jest krytyczna przy cross-domain.

---

## 1. Kontrakt endpointow (`/api/v1`)

### Auth

- `POST /auth/register`
  - body: `{ email, password, name }`
  - 201: `{ user: { id, email, name, role, emailVerified, createdAt } }`
  - side effect: wyslanie maila weryfikacyjnego
  - errors: 400 validation, 409 email exists, 429 too many requests

- `POST /auth/verify-email`
  - body: `{ token }`
  - 200: `{ message: "Email verified" }`
  - errors: 400 invalid/expired token, 409 already verified

- `POST /auth/resend-verification`
  - body: `{ email }`
  - 200: `{ message: "Verification email sent if account exists" }`
  - errors: 429 too many requests

- `POST /auth/login`
  - body: `{ email, password }`
  - 200: `{ user: { id, email, name, role, emailVerified } }`
  - side effect: ustawia cookies (`accessToken`, `refreshToken`)
  - errors: 401 invalid credentials, 403 email not verified, 423 account locked, 429 too many requests

- `POST /auth/refresh`
  - cookie input: `refreshToken`
  - 200: `{ message: "Session refreshed" }`
  - side effect: rotacja refresh tokena, nowe cookies
  - errors: 401 invalid/missing token

- `POST /auth/logout-all`
  - auth: required
  - 200: `{ message: "Logged out from all sessions" }`
  - side effect: revokuje wszystkie sesje usera, czyści cookies

- `POST /auth/forgot-password`
  - body: `{ email }`
  - 200: `{ message: "Reset email sent if account exists" }`
  - errors: 429 too many requests

- `POST /auth/reset-password`
  - body: `{ token, newPassword }`
  - 200: `{ message: "Password reset successful" }`
  - side effect: opcjonalnie uniewaznia wszystkie sesje usera
  - errors: 400 invalid/expired token

- `GET /auth/me`
  - auth: required
  - 200: `{ user: { id, email, name, role, emailVerified, createdAt, updatedAt } }`

### Users

- `GET /users`
  - auth: admin
  - query: `page`, `limit`, `sort`, `order`
  - 200: `{ data: User[], meta: PaginationMeta }`

- `GET /users/:id`
  - auth: admin
  - 200: `{ data: User }`

- `PATCH /users/:id`
  - auth: admin or owner (ograniczone pola dla ownera)
  - 200: `{ data: User }`
  - rule: brak mozliwosci zmiany `role` i ownership przez zwyklego usera

- `DELETE /users/:id`
  - auth: admin
  - 204

### Categories

- `GET /categories`
  - public
  - query: `page`, `limit`, `sort`, `order`
  - 200: `{ data: CategoryTreeNode[], meta: PaginationMeta }`

- `GET /categories/:idOrSlug`
  - public
  - 200: `{ data: CategoryTreeNode }`

- `POST /categories`
  - auth: user/admin
  - body: `{ name, slug, description?, parentId? }`
  - 201: `{ data: Category }`
  - rule: `userId` ustawiany z tokena

- `PATCH /categories/:id`
  - auth: owner or admin
  - 200: `{ data: Category }`
  - rule: brak mozliwosci zmiany `userId`

- `DELETE /categories/:id`
  - auth: owner or admin
  - 204
  - rule: 409 jezeli kategoria ma produkty

### Products

- `GET /products`
  - public
  - query: `page`, `limit`, `sort`, `order`, `categoryId`, `minPrice`, `maxPrice`, `currency`
  - 200: `{ data: Product[], meta: PaginationMeta }`

- `GET /products/:idOrSlug`
  - public
  - 200: `{ data: Product }`

- `POST /products`
  - auth: user/admin
  - body: `{ name, slug, price, currency, description?, stock, categoryId }`
  - 201: `{ data: Product }`
  - validations: `price` decimal(10,2), `stock >= 0`

- `PATCH /products/:id`
  - auth: owner or admin
  - 200: `{ data: Product }`
  - rule: brak mozliwosci zmiany ownership

- `DELETE /products/:id`
  - auth: owner or admin
  - 204

### Standard response errors

- 400 validation/domain error
- 401 unauthenticated
- 403 forbidden
- 404 not found
- 409 conflict
- 423 locked
- 429 too many requests
- 500 internal error

---

## 2. Propozycja schematu Prisma

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "sqlite"
  url      = env("DATABASE_URL")
}

enum Role {
  ADMIN
  USER
}

enum TokenType {
  VERIFY_EMAIL
  RESET_PASSWORD
}

model User {
  id                  String         @id @default(cuid())
  email               String         @unique
  passwordHash        String
  name                String
  role                Role           @default(USER)
  emailVerified       Boolean        @default(false)
  loginAttempts       Int            @default(0)
  lockedUntil         DateTime?
  createdAt           DateTime       @default(now())
  updatedAt           DateTime       @updatedAt

  categories          Category[]
  products            Product[]
  sessions            Session[]
  oneTimeTokens       OneTimeToken[]
}

model Session {
  id                  String         @id @default(cuid())
  userId              String
  refreshTokenHash    String
  ip                  String?
  userAgent           String?
  expiresAt           DateTime
  revokedAt           DateTime?
  createdAt           DateTime       @default(now())

  user                User           @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([userId])
  @@index([expiresAt])
}

model OneTimeToken {
  id                  String         @id @default(cuid())
  userId              String
  type                TokenType
  tokenHash           String
  expiresAt           DateTime
  usedAt              DateTime?
  createdAt           DateTime       @default(now())

  user                User           @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([userId, type])
  @@index([expiresAt])
}

model Category {
  id                  String         @id @default(cuid())
  name                String
  slug                String         @unique
  description         String?
  userId              String
  parentId            String?
  createdAt           DateTime       @default(now())
  updatedAt           DateTime       @updatedAt

  user                User           @relation(fields: [userId], references: [id], onDelete: Restrict)
  parent              Category?      @relation("CategoryTree", fields: [parentId], references: [id], onDelete: SetNull)
  children            Category[]     @relation("CategoryTree")
  products            Product[]

  @@index([userId])
  @@index([parentId])
}

model Product {
  id                  String         @id @default(cuid())
  name                String
  slug                String         @unique
  price               Decimal        @db.Decimal(10, 2)
  currency            String
  description         String?
  stock               Int
  userId              String
  categoryId          String
  createdAt           DateTime       @default(now())
  updatedAt           DateTime       @updatedAt

  user                User           @relation(fields: [userId], references: [id], onDelete: Restrict)
  category            Category       @relation(fields: [categoryId], references: [id], onDelete: Restrict)

  @@index([userId])
  @@index([categoryId])
  @@index([currency])
}
```

### Zasady domenowe egzekwowane w serwisach

- `stock >= 0`
- lockout po 5 blednych logowaniach na 30 min
- brak loginu przy `emailVerified = false`
- brak usuniecia kategorii, jesli ma produkty
- brak mozliwosci zmiany ownership (`userId`) przez update

---

## 3. Plan wdrozenia sprint po sprincie

### Sprint 1: Fundament i bezpieczenstwo

- skeleton API `/api/v1`
- Prisma schema + migracje
- middleware: error handling, validation, auth context, RBAC/ownership policy
- CORS i cookies (`secure`, `sameSite=none`, `credentials=true`)
- rate limiting i lockout policy
- Definition of Done:
  - uruchamialne API z healthcheck
  - migracje przechodza lokalnie
  - podstawowe middleware i policy pokryte testami jednostkowymi

### Sprint 2: Auth end-to-end

- register + verify email (Resend)
- login + refresh rotation + session storage
- logout-all
- forgot/reset password
- endpoint `GET /auth/me`
- Definition of Done:
  - wszystkie flow auth dzialaja end-to-end
  - brak logowania bez weryfikacji maila
  - testy integracyjne dla wszystkich endpointow auth

### Sprint 3: Categories (tree) + Products (CRUD)

- publiczne GET list/detail categories i products
- categories tree response
- CRUD categories z ownership checks
- CRUD products z ownership checks
- rule: delete category blocked when products exist
- paginacja i sortowanie
- Definition of Done:
  - pelny CRUD domenowy zgodny z rolami
  - publiczne read endpointy dzialaja bez auth
  - testy integracyjne pokrywaja role + ownership + ograniczenia domenowe

### Sprint 4: Users admin + stabilizacja

- admin users CRUD
- hardening bledow i status codes
- walidacja kontraktow API
- Definition of Done:
  - admin ma komplet endpointow users
  - brak regresji auth/domain
  - testy integracyjne i jednostkowe przechodza w CI

### Sprint 5: QA, observability, release readiness

- audit logs dla login/verify/reset/lockout/logout-all
- finalna dokumentacja API
- smoke tests i testy niefunkcjonalne
- Definition of Done:
  - gotowosc do wdrozenia produkcyjnego
  - checklist security i release podpisana

---

## Definition of Done (global)

- wszystkie endpointy zgodne z kontraktem i policy dostepu
- brak znanych luk krytycznych (auth, sesje, tokeny)
- testy jednostkowe i integracyjne przechodza
- dokumentacja API aktualna
- migracje i seed dzialaja na czystej bazie
