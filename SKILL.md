---
name: mobile-ui-craft
description: Use when building, editing, redesigning, reviewing, or auditing mobile-first frontend UI, screens, components, layouts, styles, forms, onboarding flows, or animations.
---

# Mobile UI Craft

Mobile-first frontend rules focused on calm visual craft, thumb reachability, snappy motion, and zero AI slop.

## Workflow & Guardrails
- **Clarify vague prompts first:** When a request is ambiguous, state your best hypothesis and offer a few concrete options before writing code.
- **Refinement vs. redesign:** Tweaks preserve the existing identity, copy, and working behavior. Only replace the visual system when a redesign is explicitly requested.
- **No invented claims:** Ask before replacing real copy or adding factual/product claims.
- **Project tokens:** Once a project picks its `OKLCH` hue, spacing, and radii, store them in a single token source (`DESIGN.md` or CSS variables) and reuse them everywhere.
- **Mobile verification:** Check overflow, spacing, contrast, and tap targets at shipped mobile widths before finishing; batch fixes together.
- **Review mode:** When asked to critique/review instead of rewrite, rank findings `P0` (blocking) to `P3` (polish).

## Typography & Copy
- **Type scale:** Pick a single `16px` base and use asymmetric ratios:
  - Scale up (`×1.5`): `16` → `24` (subheading) → `36` (headline).
  - Scale down (`÷1.2`): `16` → `13` (caption/metadata) → `11` (compact metadata only).
- **Line height:** Headlines `110%` (`1.1`), subheadings `130%` (`1.3`), body `160%` (`1.6`).
- **Fonts:** Never use `Inter` or `Instrument Serif`.
- **No eyebrows:** Never place text eyebrows, tiny ALL CAPS labels, or pill badges above headings.
- **Heading spacing & hierarchy:** Do not skip heading levels (`h1 → h2 → h3`). Always put **more space above a heading than below it**.
- **Wrapping & alignment:** Never leave a single orphan word alone on a new line (`text-wrap: balance` on headings/short text, `text-wrap: pretty` on body). **Left-align** long paragraphs; never center or justify them.
- **Clean styling:** Never randomly italicize individual words. Ensure strong text contrast; add a subtle `text-shadow` when text sits on a light-shade background with softer contrast.
- **Copy restraint:** Keep wording brief and clear. Never repeat meaning across nearby elements, overexplain obvious UI, or use hype words or emojis anywhere.

## Color, Surfaces & Depth
- **OKLCH single-hue shades:** Build hierarchy from **shades of one hue** instead of multiple colors. Keep Hue (`H`) consistent and step Lightness (`L`) evenly (e.g., `H: 235°`, step `−0.103` → `0.930, 0.827, 0.724, 0.621, 0.518`).
- **60–30–10 balance (in OKLCH):** `60%` dominant base shade, `30%` secondary surface/UI shade, `10%` accent/primary CTA shade.
- **Dark mode elevation:** Simulate an overhead light source with lightness—base background darkest, cards/raised layers lighter, floating/top-layer UI lightest.
- **Light mode elevation:** Invert dark-mode elevation—tinted off-white base at the same hue (`L: 0.93–0.98`), raised cards/surfaces one step lighter, floating/top-layer UI lightest, approaching pure white (`L: 1.0`).
- **Flat first:** Default to flat surfaces. **Rarely use gradients**; when needed, keep them subtle, neutral, and lightly grainy.
- **Semantic colors:** Blue/green (or similar) for positive/confirm/success; red (or similar) for negative/error/destructive.
- **Shadows only on floats:** Apply soft shadows strictly to floating/top-layer elements (floating back button, bottom sheets, modals, popups, dropdowns, toasts, tooltips). Never add shadows to flat base elements behind them.
- **Top-layer backdrop:** Any UI rendered on top of the page gets a dimmed, blurred backdrop (`backdrop-filter: blur(...)` + translucent scrim) that fades in/out with it.

## Layout, Spacing & Shapes
- **Powers-of-2 spacing only:** Use `2, 4, 8, 16, 32, 64...` (no arbitrary values like `10`, `14`, or `22`). Assign categories:
  - **Small (`2`, `4`, `8`):** tightly coupled items (icon + label, label + input).
  - **Medium (`16`):** internal element padding and related items in a group.
  - **Large (`32`, `64`):** separation between distinct groups and page sections.
- **Padding ratio:** Give containers and buttons **more horizontal padding than vertical** (e.g., `8px` vertical / `16px` horizontal).
- **Safe areas & edge insets:** Keep content at least `16px` from screen edges. Pad top and bottom layouts by the status-bar/notch inset and the gesture/home-indicator inset on top of spacing tokens; never place tap targets under system bars or inside the gesture area. Sticky bottom bars and floating buttons sit above the bottom inset, not on it.
- **No hairline borders or clutter:** Do not use hairline borders, overused dividers, or unnecessary nested containers/boxes for layout separation—separate elements with powers-of-2 spacing and subtle `OKLCH` surface shifts. **Exception:** functional boundaries may use a `1px` border in a surface shade—input fields and visible focus indicators only. The border term in the concentric-radius formula below applies only to those bordered components; default `border = 0`.
- **Hierarchy & order of operations:** Group elements by relationship (tighter inside, wider between). Order every screen and section by the app's exact order of operations (what the user needs to see/do first → next → last).
- **Familiar, calm UI:** Use standard, recognizable mobile layouts (Jakob's law) with minimal clutter—no over-the-top decorative detail.
- **Soft, concentric corners:** Avoid sharp `90°` corners. Prefer continuous-curvature **quintic superellipse (squircle)** shapes where supported (with rounded fallback). For nested elements, match curvature using:
  - `inner radius = outer radius − border − padding` (e.g., `12 − 1 − 4 = 7`).
  - Floor: never go below **half** the outer container's radius.

## Mobile Navigation, Controls & States
- **Thumb reachability:** Prefer **bottom sheets** (with drag handle bars) over centered modals or top menus for actions, filters, pickers, and contextual details. Keep primary bottom actions large and thumb-friendly (Fitts's law).
- **Floating back button:** Place page back buttons as a **floating button at the bottom-right**, on the highest layer (`z-index`) and top elevation shade. **Coexisting with bottom actions:** a sticky bottom CTA bar owns the bottom edge, so the back button floats above that bar with `16px` clearance (plus the bottom safe-area inset) and `16px` from the right edge—it never overlaps or replaces the primary CTA, and never stack two circular buttons in the same corner. With no CTA bar, it floats `16px` above the bottom navbar/safe area.
- **Tap targets:** Minimum `48px × 48px` hit area for every tappable element (the glyph/icon inside may be smaller), with at least `8px` spacing between adjacent targets.
- **Button hierarchy & spacing:** Keep **one main action per screen** (Hick's law). **Primary always goes first in line**, followed by secondary/tertiary. Size buttons generously so the label occupies roughly **half the width**.
- **Destructive actions:** Isolate destructive buttons (e.g., Delete) away from other buttons with extra spacing and red/negative styling.
- **Purposeful icons only:** Include icons only when they clarify function; never use decorative filler icons or icon boxes.
- **Touch only on mobile:** **No hover states** in mobile apps. Add touch feedback **strictly** on clickable/tappable elements (buttons, icon buttons, toggles, links, nav items, clickable cards/rows)—never on static UI.
- **Instant loading (< 400ms):** On tap or load, immediately show a **layout-matched skeleton screen** that mimics the loaded content's shape, spacing, and proportions (Doherty threshold).
- **Empty states:** Never leave a blank container. Add a clear, concise empty state with a **single CTA**. If the page normally shows the same action elsewhere (e.g., a top-right **Add** button), hide that duplicate while empty and restore it once content exists.
- **Success states:** End key flows with a satisfying, restrained success state (Peak-end rule).

## Motion & Animation
- **Snappy `ease-out` timing:** Target **`~180ms`**. Use **`ease-out`** (not `linear` or `ease-in-out`) with a smooth, critically damped **spring-like settle**—no sudden stops, no bouncing.
- **Arc trajectories (scoped):** Animate along a **curved arc** only for in-plane A→B positional moves—shared-element transitions, expanding cards, repositioning an element inside the screen. Edge-anchored UI (bottom sheets, drawers, toasts, bars) slides straight along its entry axis (e.g., vertically), never on an arc.
- **All top-layer UI transitions:** Every floating button, popup, toast, modal, bottom sheet, and backdrop must animate in and out (minimum smooth fade).
- **Press feedback:** Scale buttons from **`1` to `0.97`** on press.
- **No `scale(0)` entrances:** Start slightly below `1` (`0.95–0.97`) + fade. **Exception:** tooltips and quick-view elements may scale from `0`.
- **Blur swaps:** Apply a subtle **blur + fade** transition when swapping icons, button states, or elements in place.
- **Chained stagger:** Stagger multiple elements animating in one go with tight delays.
- **Morphing:** Use shared-element / morphing transitions between related states when possible.
- **Rolling numbers:** Animate live-modifiable numbers with a rolling/odometer effect and `tabular-nums`.
- **Performance & accessibility:** Use `will-change: transform` **only** on active top-layer overlays and shared-element transitions, and remove it when the animation ends—never on long lists, repeated rows, or static content. Respect `prefers-reduced-motion`.

## Behavioral UX & Onboarding
**Scope:** The conversion-oriented rules in this section (goal gradient, reciprocity, IKEA/endowment effect, loss aversion, contrast effect) apply only to onboarding, paywalls, and empty-to-active conversion flows—never inject them into utility screens (settings, file manager, player). Smart defaults and Miller's law are general form rules and apply everywhere.

- **Smart defaults:** Pre-fill forms with common choices and cut unnecessary options.
- **Miller's law:** Break long forms and flows into short, single-step screens.
- **Goal gradient:** Never start onboarding or progress bars at `0%`; show slight initial progress from step one.
- **Reciprocity:** Give tangible value (preview, partial result, usable first step) before asking to sign up or pay.
- **IKEA / Endowment effect:** Let users customize or build something small before sign-up.
- **Loss aversion:** Clearly state what users lose by not acting—without hype or fake urgency.
- **Contrast effect:** Show real prices next to a reference anchor, never in isolation.

## Hard Ban List (Never Use)
- Purple gradients, gradient text, glow effects, glossy blobs
- Emojis anywhere (nav, headings, buttons, empty states, toasts, copy)
- Text eyebrows, tiny ALL CAPS, pill badges above headlines, unnecessary tags/pills, pill corners
- Hype words, fake reviews, stat banners
- Centering everything, icon boxes, bouncing animations
- `Inter` or `Instrument Serif`
- Hairline borders as layout separation (functional `1px` borders on inputs/focus indicators only), overused dividers, nested container bloat
- Shadows on non-floating base elements
- Hover states on mobile apps
- Random italics, orphan words
