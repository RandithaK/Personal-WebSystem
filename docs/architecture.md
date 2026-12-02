# Architecture & Initial Design Notes

Captured from our initial planning discussion (2026-12-02).

## 1. Project Goal & Philosophy
- Built primarily **for fun and hands-on learning** across modern web protocols, polyglot backends, databases, and multi-subdomain infrastructure.
- Organized as an **umbrella repository (`Personal-WebSystem`)** using **Git submodules** so each frontend and backend service maintains a clean, independent language toolchain (`Cargo.toml` / `go.mod`, NestJS `tsconfig.json`, React/Vite `package.json`) while being orchestrated together via Docker Compose and a reverse proxy.

---

## 2. Planned Subdomains & Rollout Order

1. **`auth.<domain>` — Authentication & Identity (Phase 1)**
   - Username + password login
   - Email magic link & one-time passcodes (OTP)
   - Passkeys (WebAuthn)
   - Multi-Factor Authentication (MFA — e.g., TOTP + recovery codes)
2. **`<domain>` — Personal Landing Page (Phase 2)**
   - Personal hub linking out to subdomains and projects
3. **`learn.<domain>` — Learning Knowledge Base (Phase 3)**
   - Technical articles, structured learning tracks, notes
4. **`blog.<domain>` — Personal Blog (Phase 4)**
   - Personal posts, tags, drafts

---

## 3. Tech Stack Overview

| Layer | Choice | Notes |
| :--- | :--- | :--- |
| **Frontends** | **React** (separate modules/repos) | Independent React apps per subdomain (`auth-ui`, `landing`, `learn-ui`, `blog-ui`) |
| **Auth Backend** | **Go** or **Rust** *(TBD)* | High-performance standalone identity service |
| **Application APIs** | **NestJS** (multiple modules/services) | Separate backend services (`learn-api`, `blog-api`, etc.) |
| **Relational DB** | **PostgreSQL** | Used by `auth-service` (users, credentials, passkeys, MFA, hashed refresh tokens) and relational needs |
| **Document DB** | **MongoDB** | Used for document-heavy services like `learn-api` / `blog-api` (articles, rich blocks, nested series, drafts) |
| **Cache / Ephemeral** *(Optional)* | **Redis** | Rate limiting, short-lived OTPs / magic-link challenges |
| **Reverse Proxy** | **Caddy** *(or Nginx/Traefik)* | Subdomain routing + local HTTPS certificates |

### Go vs. Rust Trade-offs for `auth-service`
- **Go:** Fast iteration, instant compile times, simple concurrency, mature crypto/auth ecosystem (`chi`/`gin`, `pgx`, `go-webauthn`, `pquerna/otp`, `x/crypto/argon2`). Best if prioritizing protocol & security architecture speed.
- **Rust:** Strict compile-time guarantees, tiny footprint, top-tier crates (`axum`, `sqlx`, `webauthn-rs`, `totp-rs`, `argon2`). Best if learning Rust itself alongside auth state machines is part of the goal.

---

## 4. Authentication & Token Architecture

### Why Hybrid Tokens Instead of Pure JWTs?
Pure stateless JWTs cannot be revoked before expiration—meaning a long-lived JWT remains valid even after logout, password reset, MFA reset, or token theft, while a short-lived JWT alone would force frequent re-logins.

### Chosen Design: Short-Lived JWT Access Tokens + Hashed Refresh Tokens in Postgres

| Token | Format | Lifetime | Storage (Client) | Storage (Server) | Validated By |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Access Token** | Asymmetric **JWT** (`EdDSA` or `RS256`) | **5–15 min** | Memory or cookie | **Stateless** (none) | All **NestJS** APIs locally via public key (`/.well-known/jwks.json`) — **0 DB hits** |
| **Refresh Token** | High-entropy random bytes (e.g., 32B base64url) | **7–30 days** | `HttpOnly; Secure` cookie scoped strictly to `auth.<domain>` | **SHA-256 hash** in PostgreSQL | **`auth-service` only** (once every 5–15 min to mint a new Access JWT) |

#### Key Security Details
1. **Hashing Distinction:**
   - **Refresh tokens** are high-entropy cryptographically random strings → hash with **SHA-256** before storing in Postgres so a database leak cannot be used to mint sessions.
   - **User passwords** are low-entropy human strings → hash with **Argon2id**.
2. **Decoupled Microservices (JWKS):**
   - `auth-service` signs Access JWTs with its private key and exposes the public key at `/.well-known/jwks.json`.
   - Every NestJS service verifies incoming JWTs via a lightweight `AuthGuard` without coupling to `auth-service`'s PostgreSQL database.
3. **Unlocked Features:**
   - Per-device session management (*"Active devices"* list + per-device revoke).
   - Instant session wipe on password change or MFA reset.
   - **Refresh Token Rotation:** Detect replay of stolen refresh tokens and revoke the entire token family.

---

## 5. Cross-Subdomain & Passkey Considerations

### Cross-Subdomain SSO Options
- **Option A — Shared Root-Domain Cookie:** Scope session/access state to `Domain=.<domain>` (`HttpOnly; Secure; SameSite=Lax`) so subdomains share login state seamlessly.
- **Option B — Mini OAuth2 / OIDC Provider:** `auth.<domain>` acts as an identity provider issuing tokens to each subdomain via Authorization Code + PKCE.

### Passkeys (WebAuthn) Across Subdomains
- Set the WebAuthn **Relying Party ID (`rpId`)** to the root `<domain>` so passkeys registered on `auth.<domain>` are valid across the system.
- **HTTPS Requirement:** Browsers require HTTPS for WebAuthn on custom local subdomains (anything other than bare `localhost`). Running a local reverse proxy like **Caddy** early enables real local HTTPS (e.g., `https://auth.web.localhost`).

---

## 6. Open Decisions for Next Step
- [ ] Pick **Go** vs. **Rust** for `auth-service`.
- [ ] Pick cross-subdomain flow (**shared parent cookie** vs. **OAuth2/OIDC**).
- [ ] Choose local dev base domain (e.g., `*.web.localhost` or `*.websystem.test`).
- [ ] Scaffold `services/`, `web/`, and `infra/` directories and add `auth-service` as the first Git submodule.
