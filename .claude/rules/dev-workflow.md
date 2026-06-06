---
description: Development environment setup and CLI commands for running, building, and linting the app
---

Node 20+ is required (Vite 7 requires Node 20.19+ or 22.12+). Activate the right version with nvm before running any npm command:

```bash
source ~/.nvm/nvm.sh && nvm use 20
```

## Commands

| Command | Purpose |
|---|---|
| `npm install` | Install dependencies |
| `npm run dev` | Dev server at http://localhost:5173 |
| `npm run build` | Production build |
| `npm run lint` | ESLint |

Always run `npm run lint` before considering a code change complete.
