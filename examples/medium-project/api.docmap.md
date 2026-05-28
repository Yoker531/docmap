# api

## Purpose

Express HTTP layer — server factory and route definitions.

## Key Files

- `server.ts` → `createServer()` factory; sets up Express with JSON body parsing and a `/health` endpoint
- `routes.ts` → defines the `POST /login` route, delegating to the auth module's `login()` function

## Notes

Routes are defined in `routes.ts` but are not yet mounted by `server.ts`. The server currently only exposes `/health`.
