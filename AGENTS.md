# AGENTS.md

## Cursor Cloud specific instructions

This is a **Postcard Builder** — a client-side React SPA built with Vite (via `rolldown-vite`). There is no backend, database, or authentication.

### Quick reference

| Action | Command |
|--------|---------|
| Install deps | `npm ci` |
| Dev server | `npm run dev -- --host 0.0.0.0` (port 5173) |
| Lint | `npm run lint` |
| Build | `npm run build` (runs `tsc -b && vite build`) |
| Preview prod build | `npm run preview` |

### Notes

- There are no automated tests configured (`package.json` has no `test` script). Validate changes via lint, build, and manual browser testing.
- The lockfile is `package-lock.json` — always use **npm** (not pnpm/yarn).
- Pre-existing lint issues exist (1 unused-var error in `PostcardEditor.tsx`, 1 exhaustive-deps warning). These are not regressions.
- The Vite dev server defaults to port 5173. Pass `--host 0.0.0.0` when running in a cloud/container environment so it's accessible.
- Google Fonts are loaded via CSS `@import`; if the VM has no internet they degrade to system fonts — the app still works.
