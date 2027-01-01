# Unified Tokens, Density Presets & Accessibility Specs

Use this reference when configuring a project's design profile, generating CSS/Tailwind/JS design tokens, or auditing an implementation.

---

## 1. Single Canonical Spacing Scale (Non-Conflicting)

Base unit = **`8px` (`0.5rem`)**. Sub-grid = **`4px` (`0.25rem`)**. Hairline exception = **`2px` (`0.125rem`)** (optical alignment only).

| Token | `px` | `rem` | Multiple of `8px` | Semantic Guidance |
| :--- | :--- | :--- | :--- | :--- |
| `--space-0` | `0px` | `0` | `0u` | Flush / reset |
| `--space-0-5` | `2px` | `0.125rem` | `0.25u` | Optical micro-offset only (focus ring offset, badge border nudge) |
| `--space-1` | `4px` | `0.25rem` | `0.5u` | Icon-to-text micro gap, label-to-input tight stack |
| `--space-2` | `8px` | `0.5rem` | **`1u`** | Tight related controls, chip gaps, minimum gap between hit targets |
| `--space-3` | `12px` | `0.75rem` | `1.5u` | Compact control vertical padding, dense form field gaps |
| `--space-4` | `16px` | `1rem` | **`2u`** | Standard element gap, mobile outer margin, compact card padding |
| `--space-6` | `24px` | `1.5rem` | **`3u`** | Related group gap, standard card padding, tablet/desktop pane gap |
| `--space-8` | `32px` | `2rem` | **`4u`** | Major block gap, desktop outer margin, wide grid gutter |
| `--space-10` | `40px` | `2.5rem` | `5u` | Sub-section separation |
| `--space-12` | `48px` | `3rem` | `6u` | Major section separation |
| `--space-16` | `64px` | `4rem` | `8u` | Page-level / editorial section rhythm |
| `--space-20` | `80px` | `5rem` | `10u` | Hero padding / major landmark break |
| `--space-24` | `96px` | `6rem` | `12u` | Expressive / marketing section break |

> **Zero-Mixing Rule:** Never add `6px`, `10px`, `14px`, `18px`, `20px`, `22px`, `28px`, or `36px` spacing tokens to this scale.

---

## 2. Semantic Density Presets (Mapped to the SAME Scale)

Switch project density by changing these semantic alias bindings, never by altering the underlying scale:

| Semantic Token | Productive *(Enterprise / Data)* | Standard *(SaaS / Consumer)* | Expressive *(Editorial / Marketing)* |
| :--- | :--- | :--- | :--- |
| `--gap-micro` | `--space-1` (`4px`) | `--space-1` (`4px`) | `--space-2` (`8px`) |
| `--gap-inline` | `--space-2` (`8px`) | `--space-2` (`8px`) | `--space-3` (`12px`) |
| `--gap-stack` | `--space-3` (`12px`) | `--space-4` (`16px`) | `--space-6` (`24px`) |
| `--gap-group` | `--space-4` (`16px`) | `--space-6` (`24px`) | `--space-8` (`32px`) |
| `--gap-section` | `--space-6` (`24px`) | `--space-12` (`48px`) | `--space-16` – `--space-24` (`64–96px`) |
| `--pad-control-x` | `--space-3` (`12px`) | `--space-4` (`16px`) | `--space-6` (`24px`) |
| `--pad-control-y` | `--space-2` (`8px`) | `--space-3` (`12px`) | `--space-3` (`12px`) |
| `--pad-card` | `--space-4` (`16px`) | `--space-6` (`24px`) | `--space-8` (`32px`) |
| `--pad-page` *(`xs` / `sm` / `lg+`)* | `--space-4` / `--space-6` / `--space-6` (`16/24/24px`) | `--space-4` / `--space-6` / `--space-8` (`16/24/32px`) | `--space-4` / `--space-6` / `--space-12` (`16/24/48px`) |
| `--grid-gutter` *(`xs–sm` / `md+` / `lg+`)* | `--space-4` / `--space-4` / `--space-4` (`16px`, Narrow) | `--space-4` / `--space-6` / `--space-6` (`16→24px`, Standard) | `--space-4` / `--space-6` / `--space-8` (`16→32px`, Wide) |

---

## 3. Unified Typography Scales (4px Line-Height Grid)

Every line-height is a multiple of `4px` so text baselines and vertical spacing stay mathematically aligned. All sizes use `rem` (assuming `1rem = 16px` root default; never set `html { font-size: 62.5% }` in a way that breaks third-party or user font scaling).

### A. Productive Mode (Enterprise Consoles, Dashboards, Tables, Forms)
Inspired by IBM Carbon Productive, Atlassian ADS, Fluent 2, and Ant Design.

| Role | Size (`px` / `rem`) | Line Height (`px` / `rem`) | Weight | Tracking | Usage |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `heading-xl` | `32px` / `2rem` | `40px` / `2.5rem` | `600` | `-0.02em` | Major dashboard or workspace title |
| `heading-lg` | `24px` / `1.5rem` | `32px` / `2rem` | `600` | `-0.015em` | Page title, primary view header |
| `heading-md` | `20px` / `1.25rem` | `28px` / `1.75rem` | `600` | `-0.01em` | Section header, modal title |
| `heading-sm` | `16px` / `1rem` | `24px` / `1.5rem` | `600` | `0` | Card header, panel title |
| `body-lg` | `16px` / `1rem` | `24px` / `1.5rem` | `400` | `0` | Long-form descriptions, docs inside app |
| **`body`** *(default)* | **`14px` / `0.875rem`** | **`20px` / `1.25rem`** | `400` | `0` | Default UI text, table cells, form inputs |
| `label` | `14px` / `0.875rem` | `20px` / `1.25rem` | `500` | `0` | Buttons, tabs, form labels, nav items |
| `caption` | `12px` / `0.75rem` | `16px` / `1rem` | `400` | `0.01em` | Helper text, timestamps, badges, metadata |
| `code` | `13px` / `0.8125rem` | `20px` / `1.25rem` | `400` | `0` | Inline code, IDs, terminal/log snippets |

### B. Standard Mode (General Web Apps, Consumer SaaS, Hybrid Mobile-Web)
Inspired by Material Design 3, Apple HIG clarity, and modern web readability.

| Role | Size (`px` / `rem`) | Line Height (`px` / `rem`) | Weight | Tracking | Usage |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `display` | `48px` / `3rem` | `56px` / `3.5rem` | `700` | `-0.025em` | Onboarding / feature hero |
| `heading-xl` | `36px` / `2.25rem` | `44px` / `2.75rem` | `700` | `-0.02em` | Major page hero title |
| `heading-lg` | `28px` / `1.75rem` | `36px` / `2.25rem` | `600` | `-0.015em` | Primary page heading (`h1`) |
| `heading-md` | `22px` / `1.375rem` | `28px` / `1.75rem` | `600` | `-0.01em` | Section heading (`h2`) |
| `heading-sm` | `18px` / `1.125rem` | `24px` / `1.5rem` | `600` | `0` | Card/modal title (`h3`) |
| **`body`** *(default)* | **`16px` / `1rem`** | **`24px` / `1.5rem`** | `400` | `0` | Standard body copy & form controls |
| `body-sm` | `14px` / `0.875rem` | `20px` / `1.25rem` | `400` | `0` | Secondary descriptions, dense list subtext |
| `label` | `14px` / `0.875rem` | `20px` / `1.25rem` | `500` | `0.005em` | Buttons, tabs, form field labels |
| `caption` | `12px` / `0.75rem` | `16px` / `1rem` | `400` | `0.01em` | Footnotes, timestamps, badges (hard floor) |
| `code` | `14px` / `0.875rem` | `20px` / `1.25rem` | `400` | `0` | Monospace code & technical values |

### C. Expressive Mode (Marketing Sites, Editorial, Documentation Portals)
Uses Standard Mode for UI controls + fluid responsive display headings (`clamp()`):

| Role | Mobile (`xs`) | Desktop (`lg+`) | Line Height Ratio | Weight |
| :--- | :--- | :--- | :--- | :--- |
| `display-lg` | `40px` (`2.5rem`) | `64px` (`4rem`) | `1.1` – `1.15` | `700` |
| `display-sm` | `32px` (`2rem`) | `48px` (`3rem`) | `1.15` – `1.2` | `700` |
| `heading-lg` | `24px` (`1.5rem`) | `36px` (`2.25rem`) | `1.2` – `1.25` | `600` |
| `body-lead` | `18px` (`1.125rem`) | `20px` (`1.25rem`) | `1.5` – `1.6` | `400` |
| `body` | `16px` (`1rem`) | `16px–18px` | `1.5` – `1.6` | `400` |

### D. Native Apple Platform Override (iOS / iPadOS / macOS)
When building native SwiftUI/UIKit/AppKit apps, map directly to system Dynamic Type text styles rather than fixed rem scales:
- **iOS/iPadOS Default:** Large Title `34pt/41`, Title 1 `28pt/34`, Title 2 `22pt/28`, Title 3 `20pt/25`, Headline `17pt/22` (Semibold), Body `17pt/22`, Callout `16pt/21`, Subheadline `15pt/20`, Footnote `13pt/18`, Caption 1 `12pt/16`, Caption 2 `11pt/13` (hard floor `11pt`).
- **macOS Default:** Body `13pt`, hard floor `10pt`.

---

## 4. Responsive Breakpoints & Canonical Layouts

### Breakpoints (Mobile-First)
```css
/* xs (Compact):   0px – 599px   (design & test down to 320px for 400% zoom) */
/* sm (Medium):    min-width: 600px  (37.5rem) */
/* md (Expanded):  min-width: 840px  (52.5rem) */
/* lg (Large):     min-width: 1200px (75rem)   */
/* xl (X-Large):   min-width: 1600px (100rem)  */
```

### Canonical Structural Patterns
1. **List-Detail:** Single view pushing to detail on `xs`/`sm`; split `320–400px` list + flexible detail pane on `md`+.
2. **Supporting Pane:** Main canvas on `xs`/`sm` with bottom sheet/drawer for secondary tools; persistent `280–360px` collapsible right inspector on `md`+.
3. **Feed / Card Grid:** `1` column (`xs`), `2` columns (`sm`), `3` columns (`md`), `3–4` columns (`lg`/`xl`) using CSS Grid `auto-fit` or locked column spans.
4. **Workspace Shell:** Top utility bar (`48–64px` height) + collapsible left navigation rail (`64–72px` collapsed, `240–264px` expanded) + fluid main canvas.

---

## 5. Motion, Depth & Interactive Craft Tokens

Match motion to the task tier: keep plain utility/CRUD UI calm and direct at **Tier 1**, and apply **Tier 2–4** motion when it serves the showcase, narrative, or interaction. When used, respect `prefers-reduced-motion: reduce` with a static or concise state alternative; do not hide essential content behind animation. The tokens below are defaults to adapt to the project's needs, not mandatory animation quotas.

### Core Motion Tokens

| Token | Value | Purpose |
| :--- | :--- | :--- |
| `--duration-micro` | `100ms` | Optional brief button or icon feedback |
| `--duration-fast` | `180ms` | Small state transitions when movement improves feedback |
| `--duration-moderate` | `280ms` | Compound transitions when needed; no requirement for pill motion, tilt, or spring settle |
| `--duration-expressive` | `480ms` | Modals, drawers, 3D cover flips, staggered section reveals (`400–600ms` band) |
| `--duration-screen` | `500ms` | Full-view page transitions, launch-film scene transitions (`400–600ms` band) |
| `--stagger-tight` | `30ms` | Dense sibling stagger (chips, compact list rows, grid tiles; `30–60ms` band) |
| `--stagger-base` | `50ms` | Standard sibling stagger (cards, nav items, launch-film reveals; `30–60ms` band) |
| `--ease-standard` | `cubic-bezier(0.2, 0, 0, 1)` | General on-screen property & state transitions (M3/HIG) |
| `--ease-decelerate` | `cubic-bezier(0, 0, 0.2, 1)` | **Entrances:** elements entering view slow smoothly to rest |
| `--ease-accelerate` | `cubic-bezier(0.3, 0, 1, 1)` | **Exits:** elements leaving view speed away cleanly (asymmetric from enter) |
| `--ease-spring` | `cubic-bezier(0.22, 1.2, 0.36, 1)` | Optional spring-like feedback when it clarifies a state |
| `--glass-blur` | `blur(16px) saturate(180%)` | Optional frosted-glass material; use only when appropriate and supported |
| `--perspective-stage` | `1200px` | Optional CSS 3D depth effects when they serve the content |

### Motion Selection Defaults (Adapt to Project Profile)

| Interaction Type | Duration Token | Easing Token | Reduced-Motion Behavior |
| :--- | :--- | :--- | :--- |
| Button press / tap feedback | `--duration-micro` (`100ms`) | `--ease-standard` | Instant color/border shift (no scale) |
| Small UI enter (tooltip, menu, chip) | `--duration-fast` (`180ms`, `150–250ms` band) | `--ease-decelerate` | `≤ 150ms` opacity fade only; `0ms` delay |
| Small UI exit (dismiss toast/popover) | `--duration-fast` (`180ms`, `150–250ms` band) | `--ease-accelerate` | Instant or `≤ 120ms` opacity fade; `0ms` delay |
| Sibling list / card cascade | Project-fit duration; optional `--duration-moderate` (`280ms`) and stagger defaults (`30ms` / `50ms`) | Project-fit easing; `--ease-decelerate` is an optional default | Zero nonessential stagger (`0ms` delay in CSS & JS); single simultaneous fade |
| Segmented pill / active tab indicator | Project-fit duration; `--duration-moderate` (`280ms`) is an optional default | Project-fit easing; `--ease-spring` is optional | Instant active-state swap |
| Modal / sheet / full-screen enter | `--duration-expressive` (`480ms`) / `--duration-screen` (`500ms`, `400–600ms` band) | `--ease-decelerate` | `≤ 150ms` opacity fade only; `0ms` delay |
| Modal / sheet / full-screen exit | `--duration-moderate` (`280ms`, `250–320ms` band) | `--ease-accelerate` | Instant or `≤ 120ms` opacity fade; `0ms` delay |
| Scroll-linked scene / progress | Directly mapped to native scroll progress | `linear` when the value tracks progress | Static content or discrete state when motion is reduced |

---

## 6. Apple HIG Accessibility Verification Matrix

| Check | Requirement | Test Method |
| :--- | :--- | :--- |
| **Text & Essential Icon Contrast** | `≥ 4.5:1` normal text & small/essential standalone icons (`< 24px`); `≥ 3:1` large text (`≥ 24px` reg / `≥ 18.67px` bold) | Contrast checker on Light, Dark, and High Contrast themes |
| **UI Component Contrast** | `≥ 3:1` for input borders, active toggles, large/non-essential icons (`≥ 24px`), focus outlines | Inspect default, hover, focus, error, and selected states |
| **Hit Target Area** | `≥ 44×44px` touch/hybrid (`≥ 48×48px` mobile-first); `≥ 8px` target gap | Measure computed bounding box + padding in DevTools |
| **Reflow & Zoom** | Zero horizontal scroll at `320px` width; no clipping at `200%` text size | Browser zoom 200%/400% + `320px` viewport emulation |
| **Keyboard Flow** | Logical DOM/tab order; zero keyboard traps; visible `:focus-visible` ring | Complete primary user journey with keyboard only |
| **Non-Color Redundancy** | Status/errors include icon + text label (not red/green dot alone) | Grayscale / color-blindness filter check |
| **Reduced Motion** | Non-essential animations disabled/cross-faded under `prefers-reduced-motion: reduce` | Toggle OS / DevTools reduced motion emulation |
| **Screen Reader Semantics** | Landmarks (`main`, `nav`, `header`), single `h1`, labeled inputs/buttons, `aria-live` errors | VoiceOver / NVDA / Accessibility tree inspection |
| **Safe Areas** | Sticky headers/footers/FABs include `env(safe-area-inset-*)` | Test notched mobile viewport in portrait & landscape |
