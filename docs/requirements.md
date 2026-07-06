# Requirements — Remotion Studio

## App Summary
A general-purpose, reusable Remotion project (programmatic React video generation) that can be used from any context in the workspace — not scoped to a single client or one video job.

## Problem Statement
Video-studio (`apps/video-studio`) edits *existing* footage conversationally. There was no tool for *generating* new video programmatically (data-driven renders, motion graphics, templated social clips) from React/TypeScript code.

## Goals
- Provide a standing Remotion + Next.js project the user can open any time to compose, preview, and render new video compositions.
- Support rendering both via `npx remotion render` (CLI) and the built-in Next.js render pipeline (`deploy.mjs` / Remotion Lambda).

## Non-Goals
- Not an editor for existing footage (use `video-studio` for that).
- Not a hosted SaaS product for external users — this is a personal tool.

## Target User
Randy, working from this workspace or any other project (e.g. personal-os) that needs a rendered video asset.

## User Stories
- As the owner, I want to scaffold a new video composition in React, so that I can generate a video programmatically instead of editing raw footage by hand.
- As the owner, I want to preview compositions live in the Remotion Studio UI, so that I can iterate quickly before rendering.
- As the owner, I want to render a final MP4/WebM, so that I can use the output anywhere (social, personal-os, client deliverables).

## Functional Requirements
- FR-001: The user can run `npm run dev` to open the Next.js app with the embedded Remotion player.
- FR-002: The user can run `npm run remotion` to open the standalone Remotion Studio for authoring/previewing compositions.
- FR-003: The user can run `npm run render` to render a composition to a video file via the Remotion CLI.
- FR-004: The user can add new compositions under `src/` following Remotion's composition conventions.

## Non-Functional Requirements
- NFR-001: No secrets required for local rendering; `.env.example` documents optional keys (e.g. Remotion Lambda / Vercel deploy credentials) with placeholders only.
- NFR-002: Must launch via `./start.sh` from the Forge Portal like every other app in `apps/`.

## MVP / V2 / Future / Out of Scope
- **MVP:** Stock `create-video@latest` Next.js SaaS template scaffold, wired into Forge Portal, launchable via `start.sh`.
- **V2:** Custom compositions/templates for recurring needs (e.g. social clip templates, personal-os video assets).
- **Future:** Automated render pipeline (e.g. triggered from `infrastructure/`), Remotion Lambda deployment for cloud rendering.
- **Out of Scope:** Footage editing (that's `video-studio`'s job).
