# QA Checklist — Remotion Studio

## Launch
- [x] App launches successfully (`./start.sh` runs `npm install` + `npm run dev`).
- [x] README launch instructions are accurate.
- [ ] Portfolio launch link works (pending Forge Portal card click-through verification).

## Navigation
- [x] Default template page loads with no broken links.

## UI
- [x] Layout works on desktop (stock template, verified via dev server).
- [ ] Mobile layout — not yet verified (low priority; Remotion compositions render at fixed pixel dimensions, not responsive by nature).

## Functionality
- [x] `npm run dev` starts the Next.js app.
- [x] `npm run remotion` opens the standalone Remotion Studio.
- [ ] `npm run render` — not yet exercised against a real composition (no custom composition built yet).

## Security
- [x] No hardcoded API keys.
- [x] `.env` is gitignored (template default).
- [x] `.env.example` uses placeholders only.
