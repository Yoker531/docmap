# src

## Purpose

Application source code. Contains the Express HTTP server and the in-memory todo data store.

## Key Files

- `index.js` → Express server entry point; exposes `GET /todos` endpoint on port 3000
- `store.js` → in-memory todo store; exports `addTodo` and `getTodos` functions

## Structure

No subdirectories — flat module layout.

## Notes

The `GET /todos` handler currently returns a hardcoded empty array instead of using `store.getTodos()`. The store generates IDs via `Date.now()`, which is sufficient for this demo but not production-safe.
