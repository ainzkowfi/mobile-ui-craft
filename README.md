# mobile-ui-craft

A personal skill for building mobile-first frontend UI. It gives an AI
coding agent a shared set of rules for layout, typography, color, spacing,
motion, and mobile interaction patterns, so screens come out calm and
consistent instead of improvised on every prompt.

## When to use it

Load this skill when building, editing, redesigning, reviewing, or
auditing mobile-first UI such as:

- screens, components, and layouts
- styles and design tokens
- forms and onboarding flows
- animations and touch interactions

## What's inside

| File | Purpose |
| --- | --- |
| [`SKILL.md`](./SKILL.md) | The skill itself: workflow guardrails, typography, color, spacing, navigation, motion, behavioral UX, and a hard ban list. |

`SKILL.md` is the source of truth. This README is only an introduction;
if the two ever disagree, follow `SKILL.md`.

## Install

Copy the skill into your agent's skills directory. For OpenCode:

```text
~/.config/opencode/skills/mobile-ui-craft/SKILL.md
```

On Windows this is:

```text
C:\Users\<you>\.config\opencode\skills\mobile-ui-craft\SKILL.md
```

Start a new session after installing so the agent discovers it, then
mention it by name or describe a mobile UI task — the description in
`SKILL.md` tells the agent when to load it.

## Usage

Once installed, prompts like these trigger the skill:

```text
Use mobile-ui-craft to build the onboarding screen for this app.
```

```text
With mobile-ui-craft, redesign this settings page. Keep the existing copy.
```

```text
Review this screen with mobile-ui-craft and rank findings P0 to P3.
```

## Core principles

A short summary — the full rules are in `SKILL.md`:

- **Workflow first.** Clarify vague prompts before coding, preserve
  existing copy and identity on tweaks, invent no product claims, and
  verify overflow, spacing, contrast, and tap targets at shipped mobile
  widths. Reviews rank findings `P0` (blocking) to `P3` (polish).
- **Tokens first.** Pick one OKLCH hue, step its lightness evenly in a
  60–30–10 balance, and store the palette, spacing, and radii in a
  single token source (`DESIGN.md` or CSS variables).
- **Type with a system.** 16px base, asymmetric scale up and down,
  line-height 1.1 / 1.3 / 1.6, left-aligned body text, more space above
  headings than below, no eyebrows.
- **Powers-of-two spacing.** Only 2, 4, 8, 16, 32, 64 — no arbitrary
  values. Keep at least 16px from screen edges and pad for the
  status-bar/notch and gesture-bar insets. Separate with spacing and
  surface shifts, not hairline borders or dividers (a functional 1px
  border is allowed on inputs and focus indicators only).
- **Flat and calm.** Flat surfaces first, soft concentric corners,
  shadows only on floating top-layer UI. Elevation is by lightness in
  both modes: dark mode runs darkest base to lightest floats; light
  mode runs a tinted off-white base (`L: 0.93–0.98`) toward pure white
  (`L: 1.0`) for floats.
- **Thumb-friendly controls.** One primary action per screen, minimum
  48×48px tap targets with at least 8px between adjacent targets,
  bottom sheets over centered modals. The floating back button sits at
  the bottom-right — above any sticky bottom CTA bar with 16px
  clearance plus the bottom inset, never overlapping the primary action.
- **Snappy motion.** Around 180ms ease-out, press feedback at scale
  0.97, entrances from 0.95–0.97 (never 0), reduced motion respected.
  Curved arcs are only for in-plane moves (shared-element transitions,
  expanding cards); sheets, drawers, and toasts slide straight.
  `will-change: transform` is only for active top-layer overlays and
  shared-element transitions, removed when the animation ends.
- **Scoped behavioral rules.** Conversion-oriented tactics (goal
  gradient, reciprocity, IKEA effect, loss aversion, contrast effect)
  apply only to onboarding, paywalls, and empty-to-active flows —
  never to utility screens. Smart defaults and Miller's law are general
  form rules and apply everywhere.
- **No AI slop.** No purple gradients, emojis, glow effects, hype words,
  pill badges, bouncing animations, or hover states on mobile.

## License

No license file is included yet; treat this repository as personal notes
until one is added.
