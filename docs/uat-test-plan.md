# UAT Test Plan — Remotion Studio

App Name: Remotion Studio
Version: 0.1.0
Tester: Randy
Test Date: 2026-07-05

## Purpose
Confirm the scaffolded Remotion project is launchable and ready to build real video compositions on top of.

## Pre-Test Setup
- Browser: Chrome/Safari (for Next.js dev server + Remotion Studio UI)
- Local URL: http://localhost:3027 (dev), Remotion Studio via `npm run remotion`
- Required setup: `npm install` (already run once)

## Test Scenarios

| ID | Scenario | Steps | Expected Result | Actual Result | Status | Notes |
|---|---|---|---|---|---|---|
| UAT-001 | Launch dev server | `./start.sh` | Next.js app opens without error on port 3027 | Verified in this session | Pass | |
| UAT-002 | Open Remotion Studio | `npm run remotion` | Remotion authoring UI opens | Not yet run | — | Follow-up: run before first real composition |
| UAT-003 | Render a composition | `npx remotion render` | Video file renders to disk | Not yet run | — | No custom composition exists yet — deferred until a real use case |
| UAT-004 | Forge Portal launch | Click the Remotion Studio card | App opens via portal | Not yet run | — | Requires launcher.js/forges.js wiring (done) + manual click-through |

## Final UAT Decision
- [x] Approved with minor issues (render/portal click-through pending real use)
