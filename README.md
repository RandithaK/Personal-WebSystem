# Personal WebSystem

Umbrella repository for a multi-subdomain personal web system built for learning and experimentation.

Each frontend, backend API, and infrastructure component is organized across subdomains and connected via Git submodules, Docker Compose, and a reverse proxy.

## Planned Roadmap

1. **Auth System (`auth.<domain>`)** — Username/password, Email Magic Link / OTP, Passkeys (WebAuthn), and MFA
2. **Personal Landing Page (`<domain>`)** — Main entry point and profile
3. **Learning Platform (`learn.<domain>`)** — Structured articles, notes, and learning series
4. **Personal Blog (`blog.<domain>`)** — Posts and writing

## Planned Repository Layout

```text
Personal-WebSystem/            # Umbrella repo (orchestration, proxy, docs)
├── docs/                      # Architecture decisions & reference guides
├── services/
│   ├── auth-service/          # Submodule (Go or Rust + PostgreSQL)
│   ├── learn-api/             # Submodule (NestJS + MongoDB)
│   └── blog-api/              # Submodule (NestJS + MongoDB / PostgreSQL)
├── web/
│   ├── auth-ui/               # Submodule (React) -> auth.<domain>
│   ├── landing/               # Submodule (React) -> <domain>
│   ├── learn-ui/              # Submodule (React) -> learn.<domain>
│   └── blog-ui/               # Submodule (React) -> blog.<domain>
└── infra/
    ├── caddy/                 # Reverse proxy (subdomain routing + local HTTPS)
    └── docker-compose.yml     # Local multi-service & multi-DB environment
```

## Documentation

- [Architecture & Design Discussion](./docs/architecture.md) — Stack choices, token/session security design, cross-subdomain auth, Passkeys, and database layout.
- [Git Submodules Reference](./docs/git-submodules.md) — Commands, workflows, and gotchas for managing submodules in this repo.
