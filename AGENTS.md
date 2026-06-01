# AGENTS.md

Guidance for AI agents working in this repository.

## Cursor Cloud specific instructions

### What this repo is

Pure static front-end **交付计划工作台** (delivery plan workbench). No `package.json`, no build step, no backend. Logic lives in `app.js` and `branch-strategy.js`; data persists in browser `localStorage` only.

### Running locally (required for VM / Cloud Agents)

Serve the repo root over HTTP (avoid relying on `file://` for CDN/fonts):

```bash
python3 -m http.server 5173
```

Open `http://127.0.0.1:5173/index.html` (main workbench) or `http://127.0.0.1:5173/branch-strategy.html` (branch strategy helper).

The VS Code task in `.vscode/tasks.json` assumes port **8766**; README and `CLAUDE.md` use **5173** — either port is fine as long as the server matches the URL you open.

Use a **tmux** session for long-lived dev servers in Cloud Agent VMs (e.g. session name `static-server-5173`).

### Lint / test / build

| Step | Command | Notes |
|------|---------|--------|
| Lint | — | No ESLint or formatter config in repo |
| Test | — | No automated test suite in repo |
| Build | — | Not applicable (no bundler) |
| JS syntax | `node --check app.js` and `node --check branch-strategy.js` | Quick sanity check after edits |
| Smoke (HTTP) | `curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:5173/index.html` | Expect `200` while the static server is running |

### External services (optional but affect full UX)

- **cdn.jsdelivr.net** — `flatpickr`, `html2canvas` (loaded from `index.html`)
- **fonts.googleapis.com** — DM Sans, Noto Sans SC (cosmetic)
- **date.nager.at** — CN public holidays sync (cached in `localStorage`; app works offline with cache or manual markers)

### Hello-world verification

1. Start the static server (above).
2. Open the workbench, use **导入 JSON** with `artifact/delivery-plans-PO20 sprint4.json`, click **刷新甘特图**.
3. Confirm `#gantt` contains `.gantt-bar-slot` elements (not `.gantt-empty`).

Example data path: `artifact/delivery-plans-PO20 sprint4.json` (README may refer to `artifact/delivery-plans.json`, which is not present in this tree).

### macOS shortcut

`launch.command` runs `open index.html` on macOS only; not used in Linux Cloud VMs.
