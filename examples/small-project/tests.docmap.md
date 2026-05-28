# tests

## Purpose

Jest test suite covering the todo store module.

## Key Files

- `store.test.js` → tests for `addTodo` and `getTodos` from `src/store.js`

## Structure

No subdirectories — single test file.

## Notes

Only `addTodo` is currently tested. No tests exist for `getTodos` or the Express endpoints. The store module shares mutable state across tests since `todos` is a module-level variable with no reset mechanism.
