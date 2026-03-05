# TOOLS.md - Screenshot Workspace

Tools used by the screenshot agent. You have access to all of these.

## Required tools

- **browser** — Navigate, search, take screenshots. Use profile "openclaw". **Each action once** — duplicate navigate/open calls cause page duplication. Call format: (1) `act` resize 3840×2160 **first** (4K viewport — sharp when zoomed), (2) `navigate` to url, (3) optional `wait` with loadState, (4) `screenshot` with `fullPage: false`, `type: "png"`. No `screenshot.path` — output goes to `C:\Users\HP\.openclaw\media\browser\`. Ensure browser is started first.
- **message** — Send screenshots to the Telegram user.
- **read** — Read workspace files when needed.
- **write** — Save files when needed.

## When image generated in browser folder

The browser saves to `C:\Users\HP\.openclaw\media\browser\`. Send that file directly via the message tool with `media: "<path-to-browser-file>"`. Do not add any text message after — one image only.
