# auth

## Purpose

Handles user authentication — credential verification and JWT token generation.

## Key Files

- `login.ts` → `login()` orchestrator; validates credentials via providers, then issues a JWT
- `providers.ts` → `verifyCredentials()` for database-backed credential lookup; `initAuth()` called at boot

## Notes

`generateToken()` is a stub returning a placeholder token. `verifyCredentials()` currently returns null (not yet wired to a real database query).
