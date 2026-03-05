# CONFIG.md - Screenshot Workspace

## Screenshot location

- **Browser saves to**: `C:\Users\HP\.openclaw\media\browser\`

## Browser / Playwright settings

OpenClaw uses Playwright over CDP. These settings reduce duplication and keep width consistent:

- **`browser.headless`**: `true` — runs Chromium without a visible window (good for servers, reduces resource use).
- **`browser.extraArgs`**: `["--window-size=3840,2160", "--disable-gpu"]` — 4K viewport for high-res screenshots (sharp when zoomed).
- **Agent resize**: The agent calls `browser resize 3840 2160` before navigate — 4K viewport.
- **Avoid full-page**: Playwright full-page screenshots have a known bug; use viewport-only screenshots.
- **Resolution**: 3840×2160 (4K) + PNG format for sharp images when zoomed.
- **Docker/headless**: If Chromium fails with sandbox errors, add `browser.noSandbox: true` (reduces isolation; use only when needed)

OpenClaw does not expose Playwright viewport config directly; the agent’s resize action controls it at runtime.

## Integration (Option B)

This project integrates with the main OpenClaw config at `C:\Users\HP\.openclaw\openclaw.json`.

The merge snippet is in `openclaw.merge.json`. The main config has been updated with:

- `screenshot-agent` in `agents.list`
- Binding: `screenshot-agent` ↔ Telegram account `screenshot`
- Telegram account `screenshot` with the configured bot token
