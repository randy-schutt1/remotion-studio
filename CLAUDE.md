# remotion-studio — Project Instructions

Programmatic video generation with Remotion + Next.js. Compositions live in `src/`; author/preview via `npm run remotion` (Remotion Studio), embed/preview via `npm run dev` (port 3027 through `./start.sh`), render via `npx remotion render`.

**Current scope: this folder is for talking-head videos only.** Everything below governs that format. If the scope ever expands to other video types (pure motion-graphics explainers, ads, etc.), split those rules into a new section rather than overloading these.

## Talking-head video rules (mandatory)

1. **Safe zones, always.** Keep all captions, callouts, and UI overlays inside platform safe zones (clear of the top status-bar area and the bottom UI/caption bar — roughly the top ~10% and bottom ~20% of a 9:16 frame, more if the target platform's own UI is known to sit lower, e.g. TikTok's share/caption stack). Never let motion graphics get clipped by a phone's UI chrome.
2. **Motion graphics + animated text are required, not optional.** Every talking-head video needs at least one animated caption treatment and at least one motion-graphic moment (not just a static logo bug). See "Reference creators" below for the two treatments to draw from.
3. **On-screen B-roll/screenshot is required.** Every video needs at least one cutaway — a screen recording, product screenshot, or supporting visual — that illustrates what's being said, not just a static talking head the whole way through.
   - B-roll should be **hip/modern and platform-native looking**, not stock-photo generic, and **relevant to the actual topic** (not just decorative).
   - If no real screenshot/footage exists for the moment, **ask me for suggestions**, or **generate a custom B-roll image** (via ChatGPT / image-gen tooling) and use that as an asset instead of leaving the moment un-illustrated.

## Reference creators

Model the talking-head style on these two accounts. Research them via the Chrome extension (`claude-in-chrome` MCP tools) whenever you need a fresh look at their latest posts — browser selection doesn't matter, just pick one connected browser and proceed (don't stop to ask which).

### Cooper Simson — [@cooper.simson](https://www.instagram.com/cooper.simson/)
Note the handle is **"Simson," not "Simpson"** (no second "p") — easy to mistype. AI/tech creator, ~102K followers, "Actionable AI / Agents / AI Content."
- **Hook text:** bold, high-contrast rounded rectangle (orange bg / black text, or similar strong color-block) covering the first 2-3 seconds, stating the hook as a punchy headline.
- **Captions:** word-by-word animated (karaoke-style) captions in the lower third, with **keyword pop highlights** — key nouns get their own colored rounded-rect chip behind the word as it's spoken (e.g. a purple chip behind "GitHub").
- **Setting:** home office with personality in the background (bookshelf, bike, props) — not a blank wall.
- **Prop:** handheld mic occasionally in frame, close energetic framing, direct-to-camera delivery.
- **Content style:** tutorial/list format ("Top 5...", "Turn any X into Y with...") — hook first, payoff fast.

### Mariah Brunner — [@itsmariahbrunner](https://www.instagram.com/itsmariahbrunner/)
AI/tech creator, ~178K followers, "yapping about AI & tech," founder-of-two-8-figure-businesses angle.
- **Captions:** one large rounded speech-bubble (white bg, black text, soft drop shadow) in the upper third holding the full hook line as a single statement — not word-by-word karaoke, a single held caption per beat.
- **Setting:** warm, cozy home environment (soft ambient lighting, neutral tones, plants, curtains) — approachable rather than "studio."
- **Delivery:** relatable, hand gestures, softer conversational pace aimed at a beginner audience.
- **Content style:** personal narrative + AI-for-beginners framing ("Everyone says 'learn AI' and nobody says how").

**When to use which:** Cooper's fast-hook/karaoke-caption/tutorial energy for how-to and list-format content; Mariah's single-statement-bubble/warm-setting style for narrative or beginner-framed content. Both are valid defaults — pick per script, or ask if unclear.

## Brand kit — `Brand/` (gitignored symlinks)

- [`Brand/BrightWave_AI_Brand_Operating_Document.md`](./Brand/BrightWave_AI_Brand_Operating_Document.md) → `~/projects/Hermes/brand/` (Hermes depends on that location — don't move the target). This is the **brand voice + messaging source of truth**: audience, offers, tone, non-negotiables (no invented metrics/testimonials, no hype, halal and trust-building).
- `Brand/assets/` → `~/projects/Marketing/Brand/` — BrightWave phoenix mascot/logo PNGs (teal/navy/gold).

**Style precedence for BrightWave content:** the brand's visual identity (BrightWave Turquoise `#00C0AD`, Deep Navy `#071C2C`, restrained gold; Sora/Manrope headings, Inter/DM Sans body) **overrides** the Chronixel accent palette and Poppins fonts from `Resources/`. Chronixel's scene *philosophy* still applies (dark cinematic backgrounds ≈ Deep Navy, glass UI, minimal text, visualize-the-meaning, versioning rules). For non-BrightWave/personal videos, full Chronixel style applies as written. The reference-creator caption treatments above (karaoke chips or statement bubbles) apply regardless of which color/font system is active — they're about caption *mechanics*, not brand color.

## Creative direction — binding rules (Chronixel style, non-BrightWave content)

The docs in [`Resources/`](./Resources) are **mandatory creative direction** for every composition built in this project, except where the brand-kit precedence above overrides them. Read them before designing any scene:

1. [`1. Text Style.docx.md`](./Resources/1.%20Text%20Style.docx.md) — headings are Poppins ExtraBold with very tight letter spacing (letters almost touching).
2. [`2. Scene Compositon..docx.md`](./Resources/2.%20Scene%20Compositon..docx.md) — **visualize the meaning, don't animate the script.** No animated-subtitle scenes. Text limited to 1–4 word labels. All scenes stay inside the Chronixel style: dark cinematic background, subtle grid, glass UI, orange gradient highlights, off-white text, premium spacing, smooth motion, no clutter.
3. [`3. Scene Revision & Versioning Behavior.docx.md`](./Resources/3.%20Scene%20Revision%20%26%20Versioning%20Behavior.docx.md) — **never edit a scene in place.** Every user-requested change creates a new composition version named `Scene X V2 - [Original Title]` (then V3, V4…), always building from the latest version. Scene numbers never change.
4. [`4. CREATIVE_UNLOCK_RULE_SIMPLE.docx.md`](./Resources/4.%20CREATIVE_UNLOCK_RULE_SIMPLE.docx.md) — act as a creative director, not a caption generator. Interpret, simplify, and improve the visual idea; protect the script's meaning, not its wording.

Practical implication for Remotion: implement scene versions as separate `<Composition>` entries (e.g. `Scene2V2-TheWorkflowProblem`) so old versions stay renderable side-by-side.

## Project layout notes

- `Skill/` holds the original antigravity-protocol skill source (canonical install lives in `~/projects/forge/claude-skills/antigravity-protocol/`). Not app code.
- `Resources/` is creative direction, not app code. Safe to keep out of builds.
- `hyperframes/` is a **gitignored symlink** to `../video-studio/hyperframes` (the shared HeyGen HyperFrames clone). Don't replace it with a real directory, and don't move the target — video-studio's `setup.sh`/`SKILL.md` depend on it living there. HyperFrames (HTML/GSAP) and Remotion (React) are alternative rendering engines; pick per composition.
- `video-use/` is likewise a **gitignored symlink** to `../video-studio/video-use` (clone of browser-use/video-use — transcript-driven AI video editing: filler removal, color grading, subtitles, overlays). Same rule: don't move the target; video-studio depends on it. Use it when the task is *editing existing footage*; use Remotion/HyperFrames when *generating* new visuals.

## Workspace wiring

- Forge Portal: entry in `forge/portfolio/forge-portal/launcher.js` (`remotion-studio`, port 3027) + card in `src/data/forges.js`.
- Remote: `github.com/randy-schutt1/remotion-studio`.
- See `docs/` for requirements, decisions, QA/UAT, changelog, backlog.
