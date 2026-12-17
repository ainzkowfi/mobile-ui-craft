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

- **Tokens first.** Pick one OKLCH hue and store the palette, spacing,
  and radii in a single token source (`DESIGN.md` or CSS variables).
- **Type with a system.** 16px base, asymmetric scale up and down,
  line-height 1.1 / 1.3 / 1.6, left-aligned body text, no eyebrows.
- **Powers-of-two spacing.** Only 2, 4, 8, 16, 32, 64 — no arbitrary
  values, no hairline borders or dividers to fake separation.
- **Flat and calm.** Single-hue shades, 60–30–10 balance, flat surfaces
  first, soft corners, shadows only on floating top-layer UI.
- **Thumb-friendly controls.** One primary action per screen, minimum
  48px tap targets with safe-area insets respected, bottom sheets over
  centered modals, floating back button at the bottom-right (clear of
  any sticky bottom CTA bar).
- **Snappy motion.** Around 180ms ease-out, press feedback at scale 0.97,
  entrances from 0.95–0.97 (never 0), reduced motion respected.
- **No AI slop.** No purple gradients, emojis, glow effects, hype words,
  pill badges, bouncing animations, or hover states on mobile.

## License

No license file is included yet; treat this repository as personal notes
until one is added.
