# remotion-studio — Project Instructions

Programmatic video generation with Remotion + Next.js. Compositions live in `src/`; author/preview via `npm run remotion` (Remotion Studio), embed/preview via `npm run dev` (port 3027 through `./start.sh`), render via `npx remotion render`.

## Creative direction — binding rules

The docs in [`Resources/`](./Resources) are **mandatory creative direction** for every composition built in this project. Read them before designing any scene:

1. [`1. Text Style.docx.md`](./Resources/1.%20Text%20Style.docx.md) — headings are Poppins ExtraBold with very tight letter spacing (letters almost touching).
2. [`2. Scene Compositon..docx.md`](./Resources/2.%20Scene%20Compositon..docx.md) — **visualize the meaning, don't animate the script.** No animated-subtitle scenes. Text limited to 1–4 word labels. All scenes stay inside the Chronixel style: dark cinematic background, subtle grid, glass UI, orange gradient highlights, off-white text, premium spacing, smooth motion, no clutter.
3. [`3. Scene Revision & Versioning Behavior.docx.md`](./Resources/3.%20Scene%20Revision%20%26%20Versioning%20Behavior.docx.md) — **never edit a scene in place.** Every user-requested change creates a new composition version named `Scene X V2 - [Original Title]` (then V3, V4…), always building from the latest version. Scene numbers never change.
4. [`4. CREATIVE_UNLOCK_RULE_SIMPLE.docx.md`](./Resources/4.%20CREATIVE_UNLOCK_RULE_SIMPLE.docx.md) — act as a creative director, not a caption generator. Interpret, simplify, and improve the visual idea; protect the script's meaning, not its wording.

Practical implication for Remotion: implement scene versions as separate `<Composition>` entries (e.g. `Scene2V2-TheWorkflowProblem`) so old versions stay renderable side-by-side.

## Brand kit — `Brand/` (gitignored symlinks)

- [`Brand/BrightWave_AI_Brand_Operating_Document.md`](./Brand/BrightWave_AI_Brand_Operating_Document.md) → `~/projects/Hermes/brand/` (Hermes depends on that location — don't move the target). This is the **brand voice + messaging source of truth**: audience, offers, tone, non-negotiables (no invented metrics/testimonials, no hype, halal and trust-building).
- `Brand/assets/` → `~/projects/Marketing/Brand/` — BrightWave phoenix mascot/logo PNGs (teal/navy/gold).

**Style precedence for BrightWave content:** the brand's visual identity (BrightWave Turquoise `#00C0AD`, Deep Navy `#071C2C`, restrained gold; Sora/Manrope headings, Inter/DM Sans body) **overrides** the Chronixel accent palette and Poppins fonts from `Resources/`. Chronixel's scene *philosophy* still applies (dark cinematic backgrounds ≈ Deep Navy, glass UI, minimal text, visualize-the-meaning, versioning rules). For non-BrightWave/personal videos, full Chronixel style applies as written.

## Project layout notes

- `Skill/` holds the original antigravity-protocol skill source (canonical install lives in `~/projects/forge/claude-skills/antigravity-protocol/`). Not app code.
- `Resources/` is creative direction, not app code. Both are safe to keep out of builds.
- `hyperframes/` is a **gitignored symlink** to `../video-studio/hyperframes` (the shared HeyGen HyperFrames clone). Don't replace it with a real directory, and don't move the target — video-studio's `setup.sh`/`SKILL.md` depend on it living there. HyperFrames (HTML/GSAP) and Remotion (React) are alternative rendering engines; pick per composition.
- `video-use/` is likewise a **gitignored symlink** to `../video-studio/video-use` (clone of browser-use/video-use — transcript-driven AI video editing: filler removal, color grading, subtitles, overlays). Same rule: don't move the target; video-studio depends on it. Use it when the task is *editing existing footage*; use Remotion/HyperFrames when *generating* new visuals.

## Workspace wiring

- Forge Portal: entry in `forge/portfolio/forge-portal/launcher.js` (`remotion-studio`, port 3027) + card in `src/data/forges.js`.
- Remote: `github.com/randy-schutt1/remotion-studio`.
- See `docs/` for requirements, decisions, QA/UAT, changelog, backlog.
