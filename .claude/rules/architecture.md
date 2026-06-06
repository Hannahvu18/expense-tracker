---
description: Component responsibilities and architectural constraints — no routing, no backend, no external state management
globs: src/**/*.{js,jsx}
---

## Constraints

- **No routing** — single-page, no React Router or equivalent.
- **No external state management** — no Redux, Zustand, Context API, etc.
- **No backend** — all state is local and ephemeral; there is no API layer.

## Component Map

| File | Responsibility |
|---|---|
| `src/App.jsx` | Root component. Owns the `transactions` state array, filtering logic, and the add-transaction form. |
| `src/Summary.jsx` | Presentational. Receives `transactions` as a prop; computes `totalIncome`, `totalExpenses`, and `balance` internally; renders the three summary cards. |

## State Ownership

All application state lives in `src/App.jsx` via `useState`. Child components receive data through props — they do not own or mutate shared state directly.
