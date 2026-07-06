# Decision Log — Remotion Studio

| Date | Decision | Reason | Tradeoff |
|---|---|---|---|
| 2026-07-05 | Placed in `apps/` (not `infrastructure/` or `clients/`) | Reusable, general-purpose tool with no single client owner; the user wants to use it "anywhere" | None — matches `apps/CLAUDE.md` category definition |
| 2026-07-05 | Named `remotion-studio` | Explicit tech name avoids confusion with the unrelated `video-studio` (footage editor) already in `apps/` | None |
| 2026-07-05 | Scaffolded with `create-video@latest --yes --next` (Next.js SaaS template) | User explicitly chose the Next.js SaaS template over Blank/Hello World for a fuller starting point | Heavier dependency footprint (Next.js + Tailwind + Remotion Lambda deps) than a bare Remotion project |
| 2026-07-05 | Kept as separate project from `apps/video-studio` | Different tech stack (Node/Remotion vs Python/HyperFrames) and different job (generate vs edit) | Two "video" tools exist in `apps/`; documented distinction in both README/requirements to avoid future consolidation confusion |
