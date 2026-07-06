# Release Notes — Remotion Studio

## v0.1.0 — 2026-07-05

### Summary
Initial scaffold: a standing Remotion + Next.js project for programmatic video generation, usable from anywhere in the workspace.

### New Features
- Remotion Studio authoring UI (`npm run remotion`).
- Next.js embedded player (`npm run dev`).
- CLI render (`npm run render` / `npx remotion render`).

### Known Issues
- No custom compositions built yet — this is the stock template.
- Render pipeline (`npm run render`, `deploy.mjs` for Lambda) not yet exercised end-to-end.

### Testing Completed
- Dev server launch verified.
- `npm install` verified with no blocking errors (non-blocking peer-dep warnings only).

### Next Recommended Improvements
- Build a first real composition to replace the stock template content.
- Exercise the full render path once a real composition exists.
