# CI audit — github-app-template

Last detected failure: build: ::ffff:127.0.0.1 - - [29/Dec/2026:13:05:29 +0000] "GET /nonexistent HTTP/1.1" 404 62 "-" "-"

## Verification checklist
- `permissions: contents: read` in workflow
- `cache:` only when a lockfile is committed (npm / pnpm / yarn / pip / Cargo.lock)
- Build and test commands match the detected stack (JavaScript)
- No secrets in env; no dependency upgrade before CI is green

## Local reproduction
```
npm install
```
