# Design Brief — Remotion Studio

This project uses the stock `create-video@latest` **Next.js SaaS** template as-is. No custom visual design has been applied yet — the scaffold ships with Tailwind v4 and a default landing/player page.

## Visual Style
Default Remotion/Next.js template styling (Tailwind utility classes, system fonts). To be customized per-composition as real use cases emerge.

## Layout / Navigation
Single-page Next.js app embedding the Remotion `<Player>` component; standalone Remotion Studio (`npm run remotion`) provides the full authoring/timeline UI separately.

## Responsive Behavior
Inherited from the template — the Next.js shell is responsive by default; individual video compositions are rendered at fixed pixel dimensions (not responsive, per Remotion's nature).

## States
Default template states (loading player, render progress in Remotion Studio). No custom empty/error states have been added — this is a boilerplate, not a feature-complete product yet.

## Future Design Work
When a concrete use case (e.g. a recurring social template) is built on top of this scaffold, add a use-case-specific design direction here.
