# Design System: stephansama

> The brand source-of-truth for the `stephansama` GitHub organization.
> Built on [Catppuccin](https://catppuccin.com) (Mocha + Latte) and [Fira Code](https://github.com/tonsky/FiraCode).

## 1. Visual Theme & Atmosphere

The stephansama brand is **engineered minimalism** — a design language built by and for people who live in terminals, dotfiles, and source trees. The interface feels **dense yet quiet**: information is packed efficiently, but every element earns its place. Nothing is decorative; everything is semantic.

The atmosphere is **terminal-grade**: monospace throughout, sharp rectilinear geometry, no gradients, no drop shadows, no skeuomorphism. Elevation is expressed through background tint, never through depth tricks. Whitespace is generous between sections but tight within components — the visual rhythm of a well-formatted source file rather than a marketing page.

The brand is **dark-first** but achieves full parity in light. Color is functional, not ornamental: the palette is small, the role assignments are strict, and a single accent (`mauve`) carries the brand. The result is calm under high information density — the feeling of `vim` with good colorschemes, of a tiling window manager that just works.

**Key characteristics:**
- Monospace typography for every text surface — body, headings, UI, code.
- Ligatures enabled — `=>`, `!=`, `>=` are part of the brand voice.
- Sharp, rectilinear corners (2–4px max) — no pill shapes, no rounded modals.
- Functional color only — semantic roles, no accent-collecting.
- Flat surfaces with tint-based elevation — no shadows.
- Left-aligned, fixed-width feel — content reads like well-formatted text, not a layout.

## 2. Color Palette & Roles

**Source:** [Catppuccin](https://catppuccin.com). This document does not redefine colors — it maps brand roles to upstream Catppuccin color names. Hex values come from the official packages (see Section 6).

**Flavors used:**
- **Mocha** — dark, primary brand flavor.
- **Latte** — light, paired flavor. Selected automatically via `prefers-color-scheme: light`.

**The other two Catppuccin flavors (Frappé, Macchiato) are not part of the stephansama brand.** Restricting to two flavors keeps the brand identifiable across surfaces.

### Semantic role → Catppuccin name

The same role table applies to both flavors. The flavor swap is transparent at the role layer — components reference roles, never raw colors.

| Brand role             | Catppuccin name |
| ---------------------- | --------------- |
| App background         | `base`          |
| Sunken surface         | `mantle`        |
| Code-block background  | `crust`         |
| Raised surface         | `surface0`      |
| Border / divider       | `surface1`      |
| Strong border          | `surface2`      |
| Body text              | `text`          |
| Secondary text         | `subtext1`      |
| Muted text             | `subtext0`      |
| Disabled / placeholder | `overlay0`      |
| **Brand accent**       | `mauve`         |
| Secondary accent       | `blue`          |
| Success                | `green`         |
| Warning                | `yellow`        |
| Error                  | `red`           |
| Info                   | `sky`           |

### Why `mauve`

`mauve` is the canonical stephansama accent. It is:
- **Distinctive** — instantly recognizable; not the default blue every brand uses.
- **Ubiquitous in Catppuccin tooling** — already familiar to the audience.
- **Cross-flavor consistent** — reads as the same brand mark in both Mocha and Latte without rebalancing.
- **Restrained** — saturated enough to anchor a CTA, soft enough to never shout.

### Color discipline

- **One accent per surface.** `mauve` is the only color that carries brand meaning. `blue` is reserved for non-brand links and secondary affordances.
- **Status colors are status-only.** `green`/`yellow`/`red`/`sky` appear *only* for success/warning/error/info — never decorative.
- **No off-palette colors.** Anything outside the role table above is a regression.

## 3. Typography Rules

**Family:** [Fira Code](https://github.com/tonsky/FiraCode) — variable, weights 300–700.
**Used for:** everything. Headings, body, UI labels, code, captions, numerics. There is no secondary family.

### Fallback stack

```css
font-family: 'Fira Code', 'JetBrains Mono', 'SF Mono', Menlo, Consolas, monospace;
```

### Ligatures

Enabled globally — they are a brand signal, not an opt-in feature.

```css
font-feature-settings: "calt", "ss01";
font-variant-ligatures: contextual;
```

### Weight scale

| Weight | Use                                 |
| ------ | ----------------------------------- |
| 700    | Display headings, large numerics    |
| 600    | H1, H2                              |
| 500    | H3, UI emphasis, button labels      |
| 400    | Body, default UI                    |
| 300    | Muted meta, captions, timestamps    |

### Size scale (modular ~1.25)

| Token   | Size    | Use                          |
| ------- | ------- | ---------------------------- |
| xs      | 0.75rem | Meta, badges, fine print     |
| sm      | 0.875rem | Code, secondary UI          |
| base    | 1rem    | Body text                    |
| md      | 1.125rem | Lead paragraphs, UI emphasis |
| lg      | 1.375rem | H3                           |
| xl      | 1.75rem | H2                           |
| 2xl     | 2.25rem | H1                           |
| 3xl     | 3rem    | Display                      |

### Vertical rhythm

- **Body line-height:** 1.6
- **Heading line-height:** 1.25
- **Code line-height:** 1.5

### Letter spacing

- **Default:** 0 (Fira Code is already well-tuned).
- **Display sizes (2xl, 3xl):** -0.01em (mild tightening).
- **Uppercase labels (badges, nav):** +0.04em (improves monospace-uppercase readability).

## 4. Component Stylings

All component descriptions use role names (`mauve`, `base`, `surface0`). Raw hex is forbidden in this section.

### Buttons

- **Shape:** sharp 2px radius — rectilinear, terminal-feel. Pill shapes and large radii are off-brand.
- **Primary:** `mauve` fill, `base` text, 500 weight, comfortable padding (0.625rem / 1.25rem).
- **Secondary:** transparent fill, 1px `surface1` border, `text` label. Hover steps the border up to `surface2`.
- **Ghost / tertiary:** no border, `subtext0` label, hover shifts to `text`.
- **Hover state:** lighten the surface tint by one step (e.g., `surface0` → `surface1`). No shadow. No translateY.
- **Focus state:** 2px `mauve` outline at 30% opacity, no background change.
- **Disabled:** `overlay0` text on the unchanged surface; do not gray out the fill itself.

### Cards & containers

- **Shape:** 4px radius — gently softened but still rectilinear.
- **Background:** `surface0` on top of `base`.
- **Border:** 1px `surface1` hairline; no drop shadow.
- **Elevation:** if a card must feel "higher," step the background to `surface1` rather than adding shadow.
- **Padding:** 1.5rem internal as default; 1rem for dense lists.

### Inputs & forms

- **Shape:** 2px radius — match buttons for visual cohesion.
- **Border:** 1px `surface2`, `surface0` fill, `text` value, `overlay0` placeholder.
- **Focus:** border shifts to `mauve` with a 2px `mauve` outline at 30% opacity.
- **Error:** border and helper text in `red`; never replace `text` color for the value itself.
- **Padding:** 0.5rem vertical / 0.75rem horizontal — tight, terminal-input feel.

### Code blocks

- **Background:** `crust` (sunken below `base` for visual recess).
- **Text:** Fira Code 0.875rem (`sm`), full ligature set.
- **Shape:** 4px radius, no border.
- **Inline code:** `surface0` background, `text` color, 0.875em (relative), no border.
- **Syntax highlighting:** use the official Catppuccin themes for the rendering engine (Shiki, Highlight.js, Pygments, etc.). Do not invent custom token colors.

### Badges & tags

- **Shape:** 2px radius.
- **Type:** UPPERCASE, +0.04em tracking, 600 weight, `xs` size.
- **Default:** `surface1` fill, `subtext0` text.
- **Status variants:** `green`/`yellow`/`red`/`sky` foreground on `surface1` fill — keep the fill consistent, vary only the foreground.

### Navigation

- **Style:** monospace, either ALL-CAPS with +0.04em tracking or `lower-case-with-dashes`. No title-case.
- **Default:** `subtext0`.
- **Hover:** `text`.
- **Active:** `text` with a 2px `mauve` underline (no fill change).
- **Mobile:** collapse to a `[ menu ]` style trigger — leans into the terminal voice.

### Tables

- **Header row:** 600 weight, `subtext1` text, `surface0` background, 1px `surface1` bottom border.
- **Body rows:** `text` on `base`, hairline `surface1` row dividers.
- **Numerics:** right-aligned, tabular figures (`font-variant-numeric: tabular-nums`).
- **Hover:** row background to `surface0`.

## 5. Layout Principles

### Spacing

- **Base unit:** 8px. Fine adjustments may use a 4px sub-grid.
- **Component spacing:** 1rem within a component, 2rem between related components, 4rem between major sections.
- **Edge padding:** 1rem mobile, 2rem tablet, 3rem desktop.

### Widths

- **Prose / READMEs:** max 1024px content width — keeps line length comfortable for monospace body text.
- **App shells:** max 1280px — narrower than typical web apps, reinforcing the focused/dense feel.
- **Code blocks:** allow horizontal scroll; never wrap code.

### Grid

- 12-column, 16px gutters at all breakpoints.
- **Breakpoints:** mobile < 768px, tablet 768–1024px, desktop 1024–1280px, wide > 1280px.

### Alignment

- **Body and headings:** left-aligned, always. No centered prose.
- **Numerics in tables:** right-aligned, tabular figures.
- **UI labels:** left-aligned with their controls.

### Whitespace philosophy

Tight *within* components, generous *between* sections. The brand reads like a well-formatted source file: dense at the line level, breathable at the block level.

## 6. Adoption — per-platform install recipes

Pull tokens directly from the upstream Catppuccin and Fira Code packages. This document never holds the canonical values — only the role mappings.

### Web — CSS variables

```bash
npm i @catppuccin/palette
```

```css
@import "@catppuccin/palette/css/catppuccin.css";

:root {
  --bg:     var(--ctp-mocha-base);
  --text:   var(--ctp-mocha-text);
  --accent: var(--ctp-mocha-mauve);
}

@media (prefers-color-scheme: light) {
  :root {
    --bg:     var(--ctp-latte-base);
    --text:   var(--ctp-latte-text);
    --accent: var(--ctp-latte-mauve);
  }
}
```

### Web — JS / TS

```ts
import { flavors } from "@catppuccin/palette";

const accent = flavors.mocha.colors.mauve.hex;
```

### Tailwind

```bash
npm i @catppuccin/tailwindcss
```

Then use `bg-ctp-base`, `text-ctp-text`, `border-ctp-surface1`, `bg-ctp-mauve`, etc.

### Python

```bash
pip install catppuccin
```

```python
from catppuccin import PALETTE
accent = PALETTE.mocha.colors.mauve.hex
```

### Fonts — self-hosted

```bash
npm i @fontsource/fira-code
```

```ts
import "@fontsource/fira-code/300.css";
import "@fontsource/fira-code/400.css";
import "@fontsource/fira-code/500.css";
import "@fontsource/fira-code/600.css";
import "@fontsource/fira-code/700.css";
```

### Fonts — CDN

```html
<link
  rel="stylesheet"
  href="https://fonts.googleapis.com/css2?family=Fira+Code:wght@300..700&display=swap"
/>
```

### CLI / terminal

Use the official Catppuccin ports rather than defining ANSI mappings here. The ports are maintained upstream and stay in sync with the palette.

- **Terminal emulators:** Alacritty, kitty, WezTerm, Ghostty, iTerm2 — all listed at https://github.com/catppuccin/catppuccin.
- **Shells:** fish, zsh-syntax-highlighting, bash-it.
- **Dev CLI tools:** `bat`, `delta`, `fzf`, `lazygit`, `btop` — all have first-party themes.

### GitHub READMEs

Shields.io badges cannot import the Catppuccin package, so this is the one place a raw hex appears. Use the brand accent:

```markdown
![status](https://img.shields.io/badge/built_with-stephansama-cba6f7?style=for-the-badge&labelColor=11111b)
```

Code fences in GitHub-rendered markdown automatically use the viewer's GitHub theme — the brand is honored through the syntax-highlighting ecosystem rather than overridden per-repo.

## 7. Stitch / generation prompt language

When prompting design generators (Stitch, v0, Lovable, etc.) for new stephansama screens, lead with these phrases for fidelity:

- **Atmosphere:** "engineered minimalism with terminal-grade density"
- **Color:** "Catppuccin Mocha base with Mauve as the sole brand accent; Latte parity for light mode"
- **Typography:** "Fira Code variable, weights 300–700, ligatures enabled, used for all text"
- **Geometry:** "sharp rectilinear corners, 2–4px radius maximum, no pill shapes"
- **Elevation:** "flat surfaces, elevation via background tint only, no drop shadows"
- **Layout:** "left-aligned, dense within components, generous between sections"

### Component prompts

- "Primary button: `mauve` fill, `base` text, 2px radius, no shadow, Fira Code 500 weight."
- "Card: `surface0` background on `base`, 1px `surface1` hairline border, 4px radius, no drop shadow."
- "Navigation: monospace lowercase-with-dashes, `subtext0` default, `mauve` 2px underline for active."

### Iteration discipline

When refining screens, change one component at a time, refer to roles not hex codes, and never introduce off-palette colors or non-monospace text.
