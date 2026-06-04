# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

Node 20+ is required (Vite 7 requires Node 20.19+ or 22.12+). Use nvm to activate the right version if needed:

```bash
source ~/.nvm/nvm.sh && nvm use 20
npm install
npm run dev      # dev server at http://localhost:5173
npm run build    # production build
npm run lint     # ESLint
```

## Architecture

This is a single-component React app — all state and UI lives in `src/App.jsx`. There are no separate components, hooks, or services yet.

**Known intentional issues (course exercises):**
- **Bug:** `amount` is stored as a string in state, so `reduce` concatenates instead of summing — `totalIncome` and `totalExpenses` are wrong. Fix: parse with `parseFloat` when adding or when reducing.
- **UI:** minimal styling, no delete button wired up (`.delete-btn` CSS exists but no handler or button in JSX).
- **Code quality:** all logic is in one monolithic component — the course refactors this into smaller pieces.

**State shape:** each transaction has `{ id, description, amount (string), type ("income"|"expense"), category, date }`.

**Categories** are a hardcoded array: `["food", "housing", "utilities", "transport", "entertainment", "salary", "other"]`.
