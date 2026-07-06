# remotion-studio — Project Instructions

Programmatic video generation with Remotion + Next.js. Compositions live in `src/`; author/preview via `npm run remotion` (Remotion Studio), embed/preview via `npm run dev` (port 3027 through `./start.sh`), render via `npx remotion render`.

**Current scope: this folder is for talking-head videos only.** Everything below governs that format. If the scope ever expands to other video types (pure motion-graphics explainers, ads, etc.), give those their own section rather than overloading these rules.

## Quick reference

- Talking-head videos only, right now.
- Every video needs: safe zones respected, animated captions + a motion-graphic moment, and at least one on-screen B-roll/screenshot cutaway.
- Style from two reference creators — [@cooper.simson](https://www.instagram.com/cooper.simson/) (karaoke captions, tutorial energy) and [@itsmariahbrunner](https://www.instagram.com/itsmariahbrunner/) (statement-bubble captions, warm/narrative) — see reference images in [`docs/creator-references/`](./docs/creator-references).
- BrightWave content uses the brand kit's colors/fonts (`Brand/`); everything else uses Chronixel style (`Resources/`).
- Never edit a scene in place — always version it (`Scene X V2 - Title`).

## Talking-head video rules (mandatory)

1. **Safe zones, always.** Keep captions, callouts, and UI overlays clear of the top status-bar area and bottom UI/caption bar — roughly the top ~10% and bottom ~20% of a 9:16 frame, more if the target platform's own UI sits lower (e.g. TikTok's share/caption stack). Never let motion graphics get clipped by a phone's UI chrome.
2. **Motion graphics + animated text are required, not optional.** Every video needs at least one animated caption treatment and at least one motion-graphic moment — not just a static logo bug. Draw the treatment from the reference creators below.
3. **On-screen B-roll/screenshot is required.** Every video needs at least one cutaway — a screen recording, product screenshot, or supporting visual illustrating what's being said, not a static talking head the whole way through.
   - B-roll must be **hip/modern and platform-native looking** (not stock-photo generic) and **relevant to the actual topic** (not just decorative).
   - If no real screenshot/footage exists for a moment, **ask for suggestions** or **generate a custom B-roll image** (ChatGPT / image-gen tooling) rather than leaving the moment un-illustrated.

## Reference creators

Model the talking-head style on these two accounts. Saved reference stills live in [`docs/creator-references/`](./docs/creator-references) (profile pic + real post thumbnails, pulled directly from Instagram's CDN — not screenshots). Research fresh posts via the `claude-in-chrome` MCP tools whenever a current look is needed — browser selection doesn't matter; pick whichever connected browser and proceed without asking.

### Cooper Simson — [@cooper.simson](https://www.instagram.com/cooper.simson/)
Handle is **"Simson," not "Simpson"** (no second "p") — easy to mistype. AI/tech creator, ~102K followers, "Actionable AI / Agents / AI Content." Reference: `cooper-simson-profile.jpg`, `cooper-simson-thumb-1.jpg`, `cooper-simson-thumb-2.jpg`.

| Element | Treatment |
|---|---|
| Hook text | Bold rounded rectangle, strong color-block bg (orange/black), covers first 2-3s as a punchy headline |
| Captions | Word-by-word animated (karaoke), lower third, **keyword pop highlights** — key nouns get their own colored chip as spoken (e.g. purple chip behind "GitHub") |
| Setting | Home office with personality — bookshelf, bike, props — not a blank wall |
| Prop / framing | Handheld mic in frame, close energetic framing, direct-to-camera |
| Content style | Tutorial/list format ("Top 5...", "Turn any X into Y with...") — hook first, payoff fast |

### Mariah Brunner — [@itsmariahbrunner](https://www.instagram.com/itsmariahbrunner/)
AI/tech creator, ~178K followers, "yapping about AI & tech," founder-of-two-8-figure-businesses angle. Reference: `mariah-brunner-profile.jpg`, `mariah-brunner-thumb-1.jpg`, `mariah-brunner-thumb-2.jpg`.

| Element | Treatment |
|---|---|
| Captions | One large rounded speech-bubble (white bg, black text, soft drop shadow), upper third, holds a full statement per beat — not karaoke |
| Setting | Warm, cozy home (soft ambient lighting, neutral tones, plants, curtains) — approachable, not "studio" |
| Delivery | Relatable, hand gestures, softer conversational pace, beginner-audience framing |
| Content style | Personal narrative + AI-for-beginners framing ("Everyone says 'learn AI' and nobody says how") |

**When to use which:** Cooper's fast-hook/karaoke/tutorial energy for how-to and list-format scripts; Mariah's statement-bubble/warm-setting style for narrative or beginner-framed scripts. Both are valid defaults — pick per script, or ask if unclear.

## Brand kit — `Brand/` (gitignored symlinks)

- [`Brand/BrightWave_AI_Brand_Operating_Document.md`](./Brand/BrightWave_AI_Brand_Operating_Document.md) → `~/projects/Hermes/brand/` (Hermes depends on that location — don't move the target). Brand voice + messaging source of truth: audience, offers, tone, non-negotiables (no invented metrics/testimonials, no hype, halal and trust-building).
- `Brand/assets/` → `~/projects/Marketing/Brand/` — BrightWave phoenix mascot/logo PNGs (teal/navy/gold).

**Style precedence for BrightWave content:** brand visual identity (BrightWave Turquoise `#00C0AD`, Deep Navy `#071C2C`, restrained gold; Sora/Manrope headings, Inter/DM Sans body) **overrides** the Chronixel accent palette and Poppins fonts below. Chronixel's scene *philosophy* still applies (dark cinematic backgrounds ≈ Deep Navy, glass UI, minimal text, visualize-the-meaning, versioning rules). Non-BrightWave/personal videos use full Chronixel as written. The reference-creator caption *mechanics* (karaoke chips or statement bubbles) apply regardless of which color/font system is active.

## Creative direction — Chronixel style (non-BrightWave content)

The docs in [`Resources/`](./Resources) are **mandatory creative direction** for every composition, except where brand-kit precedence above overrides them:

1. [`1. Text Style.docx.md`](./Resources/1.%20Text%20Style.docx.md) — headings are Poppins ExtraBold, very tight letter spacing (letters almost touching).
2. [`2. Scene Compositon..docx.md`](./Resources/2.%20Scene%20Compositon..docx.md) — **visualize the meaning, don't animate the script.** No animated-subtitle scenes. Text limited to 1–4 word labels. Style: dark cinematic background, subtle grid, glass UI, orange gradient highlights, off-white text, premium spacing, smooth motion, no clutter.
3. [`3. Scene Revision & Versioning Behavior.docx.md`](./Resources/3.%20Scene%20Revision%20%26%20Versioning%20Behavior.docx.md) — **never edit a scene in place.** Every requested change creates a new version: `Scene X V2 - [Original Title]` (then V3, V4…), always building from the latest version. Scene numbers never change. Implement as separate `<Composition>` entries (e.g. `Scene2V2-TheWorkflowProblem`) so old versions stay renderable side-by-side.
4. [`4. CREATIVE_UNLOCK_RULE_SIMPLE.docx.md`](./Resources/4.%20CREATIVE_UNLOCK_RULE_SIMPLE.docx.md) — act as a creative director, not a caption generator. Interpret, simplify, improve the visual idea; protect the script's meaning, not its wording.

## Project layout notes

- `Skill/` — original antigravity-protocol skill source (canonical install lives in `~/projects/forge/claude-skills/antigravity-protocol/`). Not app code.
- `Resources/` — Chronixel creative direction docs. Not app code.
- `docs/creator-references/` — real reference stills for the two creators above (see "Reference creators").
- `hyperframes/` — **gitignored symlink** to `../video-studio/hyperframes` (shared HeyGen HyperFrames clone). Don't replace with a real directory or move the target — video-studio's `setup.sh`/`SKILL.md` depend on it living there. HyperFrames (HTML/GSAP) and Remotion (React) are alternative rendering engines; pick per composition.
- `video-use/` — **gitignored symlink** to `../video-studio/video-use` (clone of browser-use/video-use — transcript-driven AI video editing: filler removal, color grading, subtitles, overlays). Same rule: don't move the target. Use it for *editing existing footage*; use Remotion/HyperFrames for *generating* new visuals.

## Workspace wiring

- Forge Portal: entry in `forge/portfolio/forge-portal/launcher.js` (`remotion-studio`, port 3027) + card in `src/data/forges.js`.
- Remote: `github.com/randy-schutt1/remotion-studio`.
- See [`docs/`](./docs) for requirements, decisions, QA/UAT, changelog, backlog.
