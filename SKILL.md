---
name: ui-design-system
description: >-
  Establish, customize, apply, and audit a professional UI design system synthesized
  from Apple HIG (primary usability, depth, and accessibility authority), Material
  Design 3, Fluent 2, IBM Carbon, Atlassian Design System, and Ant Design. Enforces
  a single non-conflicting 8px/4px spacing scale, responsive layout grids, semantic
  typography, WCAG/HIG accessibility standards, and tiered 3D, motion craft, and
  interactive web video patterns. Use when designing, building, or styling interfaces,
  creating project design profiles or tokens, choosing 3D/motion libraries, or auditing
  UI consistency and accessibility.
---

# UI Design System Skill

Build and maintain consistent, accessible, professional interfaces grounded in six industry design systems:

- **Primary Usability & Accessibility Authority:** Apple Human Interface Guidelines (HIG)
- **Layout, Responsive & Adaptive Architecture:** Material Design 3 (window size classes, canonical layouts), Fluent 2 (320px zoom floor, sentence-case clarity), Ant Design (workspace shells)
- **Spacing, Density & Token Discipline:** IBM Carbon (2x grid, Productive vs. Expressive modes, gutter modes), Atlassian Design System (semantic design tokens, layout primitives)

> Full six-system comparison: [references/design-systems-comparison.md](./references/design-systems-comparison.md)
> Complete token specs & density presets: [references/tokens-and-presets.md](./references/tokens-and-presets.md)
> Creative 3D, motion & interactive video playbook: [references/creative-3d-motion-media.md](./references/creative-3d-motion-media.md)
> Project customization templates: [assets/templates/project-design-profile.md](./assets/templates/project-design-profile.md) and [assets/templates/design-tokens.css](./assets/templates/design-tokens.css)

---

## Modes of Operation

Choose the mode that fits the user's request:

1. **Configure Mode (New or Unconfigured Project):** Lock a single project design profile (density preset, platform target, grid columns, typography mode, token format) before building UI.
2. **Design & Build Mode:** Implement screens, layouts, and components using the locked profile and the non-negotiable rules below.
3. **Audit Mode (Existing UI / Codebase):** Inspect existing styles/components for spacing-scale conflicts, typography drift, broken responsive breakpoints, and Apple HIG usability/accessibility violations.

---

## Core Non-Negotiable Rules (Apple HIG Authority)

These usability and accessibility rules apply to **every** project regardless of density preset or visual brand:

### 1. Usability Principles (Apple HIG)
- **Clarity:** Content is legible at every viewing distance; icons are unmistakable or paired with visible labels; hierarchy is immediately scannable top-to-bottom, leading-to-trailing.
- **Deference:** Chrome and containers stay quiet so user content and primary actions lead; use translucent layered materials (`backdrop-filter`) rather than heavy opaque bars when appropriate.
- **Depth & Tactile Craft:** Use distinct visual layers, elevation, subtle 3D perspective, responsive spring motion, and tactile micro-interactions (hover lift, specular sheen, active press compression, sliding active indicators) to make interfaces feel alive, direct, and physically grounded, never flat or wireframe-raw.
- **User Control & Forgiveness:** Provide immediate, fluid feedback for every interaction (hover, press, loading, success, error), clear affordances, reversible actions (Undo), and explicit confirmation before destructive actions.
- **Structural Hierarchy:** Use alignment to show peer relationships and indentation/containment to show parent-child hierarchy. Use CSS logical properties (`margin-inline`, `padding-block`) to support RTL localization cleanly.

### 1b. Motion, Depth & Visual Polish Standards (Gated by Reduce Motion)
Good spacing and accessibility are the **floor**, not the ceiling. Unless the user requests a minimal wireframe, every production interface MUST apply purposeful visual and interactive polish under `@media (prefers-reduced-motion: no-preference)`:
- **Fluid Spring Physics:** Use expressive easing (`--ease-spring` for tactile toggles/drawers/modals, `--ease-decelerate` for entrances, `--ease-standard` for state shifts) instead of abrupt jumps or linear easing.
- **Tactile Interactive Controls:** Replace raw native widgets with crafted semantic controls (e.g., animated sliding-pill segmented controls, buttons with hover elevation + crisp active press scale `0.97` + subtle shine/state transitions).
- **Spatial Depth & 3D Interaction:** Apply multi-layered elevation, frosted glass surfaces (`backdrop-filter: blur(16px) saturate(180%)`), subtle 3D perspective tilt + pointer-tracked specular light on featured cards/hero showcases, and scroll-choreographed staggered entrances.
- **Real Visual Craft:** Use art-directed imagery, bespoke SVG illustrations, live canvas visualizations, and intentional editorial typography pairings, never raw geometric placeholder boxes.
- **Tiered 3D, Motion & Interactive Video Stack:** Choose the lightest tier that achieves the creative goal (details in [references/creative-3d-motion-media.md](./references/creative-3d-motion-media.md)):
  - *Tier 1 (Default, zero deps):* Native CSS 3D (`perspective`, `preserve-3d`), CSS Scroll-Driven Animations, WAAPI.
  - *Tier 2 (Choreography & Physics):* **Motion** (`motion` / Framer Motion) for React; **GSAP + ScrollTrigger** for timelines and scroll-scrubbing.
  - *Tier 3 (Real-Time 3D & Interactive Vectors):* **Three.js**, **React Three Fiber + `@react-three/drei`**, **Spline**, **Rive**, or **Theatre.js**.
  - *Tier 4 (Cinema 3D & Interactive Web Video):* **Blender** (`.glb`/`.gltf` or pre-rendered frame sequences/alpha WebM) + **HyperFrames** (`heygen-com/hyperframes`, HTML/CSS/GSAP video-as-code) paired with cue-synced, accessible DOM overlays.
- **Graceful Degradation:** All 3D tilt, WebGL scenes, scroll-scrubbed videos, spring bounces, and scroll reveals MUST collapse cleanly to static posters or subtle `≤ 150ms` opacity fades when `prefers-reduced-motion: reduce` is active.

### 2. Accessibility Floor (Zero Exceptions)
- **Color Contrast:**
  - Normal text & essential icons (`< 24px` regular or `< 18.67px` bold): minimum **4.5:1** contrast ratio.
  - Large text (`≥ 24px` regular or `≥ 18.67px` bold) & non-text UI boundaries/focus states: minimum **3:1** contrast ratio.
  - Support `prefers-contrast: more` (High Contrast / Increased Contrast).
- **Interactive Hit Targets:**
  - Touch and hybrid UIs: minimum **44×44px** (`48×48px` if mobile-first / Android-primary). If a visual icon is smaller (e.g., `20px` or `24px`), expand its hit area with transparent padding.
  - Maintain at least **8px** (`--space-2`) between adjacent interactive targets to prevent mis-taps.
  - Pointer-only dense desktop workspaces may render `32px` visual control heights only when touch is not targeted and keyboard/hit-area ergonomics remain clear.
- **Dynamic Type, Zoom & Reflow:**
  - Define font sizes in relative units (`rem`, `sp`, or native Dynamic Type styles), never fixed pixels that block user text scaling.
  - Support **200% text scaling** without text clipping, overlap, or lost functionality, and reflow cleanly down to **320px viewport width** (400% zoom on 1280px displays) with zero horizontal page scroll.
  - Stack horizontal rows/toolbars vertically when enlarged text exceeds container width.
- **Differentiate Without Color:** Never communicate status, errors, selection, or chart series by color alone; always pair with an icon, text label, border, or pattern.
- **Reduce Motion:** Respect `prefers-reduced-motion: reduce`; replace parallax, zoom, and spring motion with subtle opacity fades (`≤ 150ms`) or instant transitions.
- **Keyboard & Assistive Tech:** All interactive controls must be reachable and operable via keyboard (Tab, Shift+Tab, Enter, Space, Escape, Arrow keys for composite widgets) with a visible focus ring (`≥ 2px` outline, `≥ 3:1` contrast, `2px` offset) and accurate semantic roles/labels/states for screen readers (VoiceOver, NVDA, TalkBack).
- **Safe Areas:** Pin persistent navigation and critical actions inside safe area insets (`env(safe-area-inset-*)`) on mobile and notched/rounded displays.

---

## Rule of One: Never Mix Conflicting Spacing Scales

Mixing spacing scales (e.g., combining Fluent's `6px`/`10px`/`20px` nudges with Carbon's `8px`/`12px`/`16px`/`24px` scale or arbitrary pixel tweaks) destroys visual rhythm and causes CSS bloat.

### The Single Unified Spacing Scale (Default)
Built on an **8px (`0.5rem`) base unit** with a **4px (`0.25rem`) sub-grid** for tight micro-spacing (`2px` strictly reserved for optical hairline alignment):

| Token | Value (`px`) | Value (`rem`) | Base Unit (`8px`) | Primary Use |
| :--- | :--- | :--- | :--- | :--- |
| `--space-0` | `0px` | `0` | `0u` | Reset / flush |
| `--space-0-5` | `2px` | `0.125rem` | `0.25u` | Optical hairline nudge only (badges, border offsets) |
| `--space-1` | `4px` | `0.25rem` | `0.5u` | Tight inline icon-to-label gap, micro padding |
| `--space-2` | `8px` | `0.5rem` | **`1u`** | Base unit: tightly related controls, minimum target gap |
| `--space-3` | `12px` | `0.75rem` | `1.5u` | Compact control padding, dense list gaps |
| `--space-4` | `16px` | `1rem` | **`2u`** | Standard element gap, mobile margin, compact card padding |
| `--space-6` | `24px` | `1.5rem` | **`3u`** | Group separation, tablet/desktop pane gap, standard card padding |
| `--space-8` | `32px` | `2rem` | **`4u`** | Major block gap, desktop margin, wide grid gutter |
| `--space-10` | `40px` | `2.5rem` | `5u` | Sub-section vertical rhythm |
| `--space-12` | `48px` | `3rem` | `6u` | Major section separation |
| `--space-16` | `64px` | `4rem` | `8u` | Page-level / editorial section break |
| `--space-20` | `80px` | `5rem` | `10u` | Hero / landmark spacing |
| `--space-24` | `96px` | `6rem` | `12u` | Expressive / marketing section spacing |

### Anti-Mixing Enforcement
- **Forbidden values** in the unified scale: `6px`, `10px`, `14px`, `18px`, `20px`, `22px`, `28px`, `36px`, or arbitrary magic numbers.
- **Changing density does NOT change the scale:** Switch between **Productive**, **Standard**, and **Expressive** density by remapping semantic spacing aliases (`--gap-stack`, `--pad-card`, `--gap-section`) to smaller or larger steps on this **exact same scale**.
- **Host-Framework Lock Exception:** If the project *mandates* a native third-party token library (e.g., Atlassian `@atlaskit/tokens` or Fluent UI React v9), lock the project strictly to that host library's scale in the project profile and **do not** introduce the unified scale alongside it.

---

## Unified Responsive Grid & Breakpoints

Adopt Material 3's window-size-class mindset (design for available viewport width, not device brand) combined with Fluent 2's 320px floor and Carbon's gutter discipline:

| Tier | Breakpoint (`min-width`) | Columns | Outer Margin | Default Gutter | Navigation & Pane Pattern |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`xs` (Compact)** | `0px` (test at `320px`) | `4` | `16px` (`--space-4`) | `16px` (`--space-4`) | Single pane; bottom nav bar or drawer |
| **`sm` (Medium)** | `600px` | `8` | `24px` (`--space-6`) | `16px` (`--space-4`) | Single pane + collapsed navigation rail |
| **`md` (Expanded)** | `840px` | `12` | `24px` (`--space-6`) | `24px` (`--space-6`) | 2-pane (List-Detail or Supporting Pane) + rail |
| **`lg` (Large)** | `1200px` | `12` | `32px` (`--space-8`) | `24px` (`--space-6`) | 2–3 panes or workspace shell; max-width container for reading |
| **`xl` (Extra-Large)** | `1600px` | `12` | `32px+` (`--space-8`) | `24px–32px` | Max 3 panes or capped container (`1280px–1440px`) |

- **Optional Enterprise Grids:** Only override to `16` columns (Carbon) or `24` columns (Ant Design) when building high-density analytical dashboards, and record it once in the project design profile.
- **Gutter Modes (Carbon pattern):** Use **Standard** (`24px` desktop / `16px` mobile) by default, **Narrow** (`16px`) for dense dashboards, or **Condensed** (`8px` or `1px`) for data tile matrices.
- **Canonical Layouts (M3 + Ant):** Prefer proven structural templates: **List-Detail**, **Supporting Pane**, **Feed / Card Grid**, or **Workspace Shell** (top bar + collapsible left sidebar + main canvas).

---

## Unified Semantic Typography

Always use semantic type roles with composite properties (size + line-height + weight + tracking) so vertical rhythm locks to the **4px line-height grid**:

- **Choose ONE Typography Mode per project** (full tables in [references/tokens-and-presets.md](./references/tokens-and-presets.md)):
  - **Productive Mode** (enterprise apps, consoles, tables, forms): `14px / 20px` body (`0.875rem / 1.25rem`), compact fixed headings (`16px`–`32px`).
  - **Standard Mode** (general web apps, consumer SaaS): `16px / 24px` body (`1rem / 1.5rem`), balanced headings (`18px`–`40px`).
  - **Expressive Mode** (marketing, editorial, documentation): `16px–18px` body (`1.5×` line-height), responsive fluid headings scaling up to `48px–64px`.
  - **Apple Native Override** (iOS/iPadOS): Defer to system Dynamic Type (`17pt` Body default, `11pt` minimum).
- **Universal Typography Rules:**
  - **Minimum Size Floor:** Never smaller than `12px` (`0.75rem`) on web (`11pt` iOS / `10pt` macOS).
  - **Readable Measure:** Cap long-form prose containers at `45ch–75ch` (`~65ch` optimal).
  - **Sentence Case:** Use sentence case for headings, buttons, tabs, and labels (Fluent 2 / Apple HIG / Atlassian).
  - **Tabular Numerals:** Apply `font-variant-numeric: tabular-nums` on tables, KPIs, timestamps, and prices.

---

## Workflow

### Mode 1: Configure a Project Design Profile
1. Read [references/tokens-and-presets.md](./references/tokens-and-presets.md) for the preset tables.
2. Ask the user (or infer from the existing project and confirm) these 5 customization decisions:
   - **Platform target:** Web responsive, Mobile touch-first, Native iOS/macOS, or Desktop workspace
   - **Density & Typography mode:** `Productive` (14px base), `Standard` (16px base), or `Expressive` (16–18px base + fluid display)
   - **Grid & Shell:** `4/8/12` standard grid (default), `16-col` (Carbon-style), or `24-col` (Ant-style) + canonical layout pattern
   - **Scale lock:** Unified 8px/4px scale (default) OR locked to a single host framework (e.g., Tailwind aligned to 8px/4px, Atlassian, Fluent, Material, Carbon, Ant)
   - **Brand & Creative Stack Overrides:** Primary typeface, monospace typeface, color palette / dark mode, border radius style, and optional 3D/motion tier (`Tier 1` CSS 3D through `Tier 4` Blender + HyperFrames)
3. Copy and populate [assets/templates/project-design-profile.md](./assets/templates/project-design-profile.md) into the project's docs (e.g., `docs/DESIGN_PROFILE.md` or merge into `docs/DESIGN_SYSTEM.md`).
4. Generate the project's token stylesheet from [assets/templates/design-tokens.css](./assets/templates/design-tokens.css) (or adapt to Tailwind/CSS-in-JS tokens while preserving the exact locked scale).

### Mode 2: Design & Build UI
1. Check if the project already has a `DESIGN_PROFILE.md` or `DESIGN_SYSTEM.md`. If so, strictly follow its locked scale, grid, and typography mode. If not, apply **Standard Mode** with the **Unified 8px/4px Scale** and state that default clearly.
2. Build layouts with semantic layout primitives (`Stack`, `Inline`, `Grid`, `Container`, `Pane`) mapped exclusively to spacing tokens, with no raw arbitrary spacing pixels.
3. Verify every component covers all interactive and content states: **default, hover, focus-visible, active, disabled, loading, empty, and error**.

### Mode 3: Audit an Existing UI
Run through this verification checklist and report concrete file/line fixes:
1. **Spacing Integrity:** Flag any off-scale spacing values (e.g., `6px`, `10px`, `14px`, `18px`, `20px`, arbitrary margins/paddings) or mixed token systems.
2. **Grid & Reflow:** Verify clean breakpoints down to `320px` width (no horizontal overflow), consistent outer margins, and coherent multi-pane adaptation.
3. **Typography Discipline:** Verify single base body size per mode, `4px`-grid line heights, `≥ 12px` floor, `rem`/relative units, `45–75ch` prose measure, and `tabular-nums` in data views.
4. **Apple HIG Usability & Accessibility Gate:**
   - Contrast ≥ 4.5:1 (normal text) / ≥ 3:1 (large text & UI boundaries) in both light and dark modes
   - Interactive hit targets ≥ 44×44px (touch/hybrid) with ≥ 8px spacing between targets
   - Full keyboard navigation + visible focus rings (`:focus-visible`)
   - No color-only state indicators
   - `prefers-reduced-motion` respected
   - 200% text scaling tested without clipping or overlapping
   - Safe area insets respected on mobile layouts
