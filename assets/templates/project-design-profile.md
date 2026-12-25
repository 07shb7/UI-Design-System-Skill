# Project Design Profile

> Generated with the `ui-design-system` skill. Edit the **Project Choices** below to customize this project without mixing conflicting scales or breaking Apple HIG usability and accessibility floors.

## 1. Project Choices (Locked Once per Project)

| Setting | Selected Value | Allowed Options |
| :--- | :--- | :--- |
| **Project Name** | `<Project Name>` | Custom project title |
| **Target Platform(s)** | `<Web Responsive / Mobile-First / Desktop Workspace / Native iOS-macOS>` | Pick primary + secondary |
| **Density Preset** | `<Productive / Standard / Expressive>` | Maps semantic spacing aliases on the single scale |
| **Typography Mode** | `<Productive (14px) / Standard (16px) / Expressive (16–18px) / Apple Dynamic Type>` | Pick ONE |
| **Spacing Scale Lock** | `Unified 8px/4px Scale` | `Unified 8px/4px` OR a single host framework (never mix) |
| **Grid Columns** | `4 / 8 / 12` | `4/8/12` (default), `4/8/16` (Carbon), or `24` (Ant) |
| **Grid Gutter Mode** | `<Standard (24px) / Narrow (16px) / Wide (32px) / Condensed (8px/1px)>` | Pick ONE default |
| **Canonical Layout** | `<Workspace Shell / List-Detail / Supporting Pane / Feed>` | Primary structural pattern |
| **Max Content Width** | `<1280px / 1440px / Full-Bleed>` | Reading prose always capped at `65ch` |
| **Hit Target Floor** | `<44×44px (HIG) / 48×48px (Mobile-First) / 32px desktop pointer-only>` | Touch/hybrid MUST be `≥ 44px` |
| **3D & Motion Tier** | `<Tier 1 CSS 3D / Tier 2 Motion-GSAP / Tier 3 Three.js-R3F-Spline-Rive / Tier 4 Blender + HyperFrames>` | Pick lightest tier needed; gate with `prefers-reduced-motion` |

---

## 2. Brand & Theme Customization

- **UI Sans Font:** `<e.g., Inter, SF Pro, Segoe UI, IBM Plex Sans, system-ui>`
- **Monospace Font:** `<e.g., JetBrains Mono, SF Mono, IBM Plex Mono>`
- **Supported Modes:** `Light` / `Dark` / `High Contrast (prefers-contrast: more)`
- **Semantic Color Tokens:**
  - `--color-bg-canvas`: `<hex>`
  - `--color-bg-surface`: `<hex>`
  - `--color-text-primary`: `<hex>` *(≥ 4.5:1 vs canvas & surface)*
  - `--color-text-secondary`: `<hex>` *(≥ 4.5:1 vs canvas & surface)*
  - `--color-border-subtle`: `<hex>`
  - `--color-border-strong`: `<hex>` *(≥ 3:1 for interactive inputs)*
  - `--color-accent`: `<hex>` *(≥ 4.5:1 with text on accent)*
  - `--color-status-success` / `warning` / `danger` / `info`: `<hex>` *(always paired with icons + text)*
- **Border Radius Scale** *(aligned to 4px grid)*:
  - `--radius-sm`: `4px` (badges, chips, dense inputs)
  - `--radius-md`: `8px` (buttons, cards, standard inputs)
  - `--radius-lg`: `12px` or `16px` (modals, sheets, panels)
  - `--radius-full`: `9999px` (pills, avatars)

---

## 3. Scale & Consistency Guardrails

- **Allowed Spacing Tokens Only:** `0, 2*, 4, 8, 12, 16, 24, 32, 40, 48, 64, 80, 96` (`px`). (`2px` for optical alignment only.)
- **Disallowed Spacing Values:** `6px`, `10px`, `14px`, `18px`, `20px`, `22px`, `28px`, `36px`, or ad-hoc pixel offsets.
- **Line-Height Grid:** All line heights stay on multiples of `4px`.
- **Copy Style:** Sentence case across headings, buttons, navigation, and labels.
- **Data Numerals:** `font-variant-numeric: tabular-nums` on tables, counters, metrics, and currency.

---

## 4. Apple HIG Accessibility Gate (Pre-Release Sign-Off)

- [ ] Contrast verified ≥ 4.5:1 (normal text) and ≥ 3:1 (large text, borders, icons, focus rings) across Light/Dark/High Contrast
- [ ] All touch/hybrid interactive targets ≥ 44×44px with ≥ 8px separation
- [ ] Clean reflow at `320px` width and `200%` text scaling with zero clipping or horizontal scroll
- [ ] Full keyboard navigation with visible `:focus-visible` indicator and zero focus traps
- [ ] No state or error communicated by color alone
- [ ] `prefers-reduced-motion: reduce` disables parallax/zoom/spring transitions
- [ ] Screen reader landmarks, heading hierarchy, form labels, and `aria-live` statuses verified
- [ ] Mobile safe area insets (`env(safe-area-inset-*)`) applied to fixed/sticky chrome
