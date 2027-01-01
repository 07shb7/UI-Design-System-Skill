# Project Design Profile

> Generated with the `ui-design-system` skill. Edit the **Project Choices** below to customize this project without mixing conflicting scales or breaking Apple HIG usability and accessibility floors.

## 1. Project Choices (Locked Once per Project)

| Setting | Selected Value | Allowed Options |
| :--- | :--- | :--- |
| **Project Name** | `<Project Name>` | Custom project title |
| **Target Platform(s)** | `<Web Responsive / Mobile-First / Desktop Workspace / Native iOS-macOS>` | Pick primary + secondary |
| **Density Preset** | `<Productive / Standard / Expressive>` | Maps semantic spacing aliases on the single scale |
| **Typography Mode** | `<Productive (14px) / Standard (16px) / Expressive (16–18px) / Apple Dynamic Type>` | Pick ONE |
| **Spacing Scale Lock** | `Unified 8px/4px Scale` | `Unified 8px/4px` (map framework aliases onto it; only lock to an immutable host runtime if required; never mix) |
| **Grid Columns** | `4 / 8 / 12` | `4/8/12` (default), `4/8/16` (Carbon), or `24` (Ant) |
| **Grid Gutter Mode** | `<Standard (24px) / Narrow (16px) / Wide (32px) / Condensed (8px or 0px + 1px divider)>` | Pick ONE default (`1px` is divider border only, never spacing) |
| **Canonical Layout** | `<Workspace Shell / List-Detail / Supporting Pane / Feed>` | Primary structural pattern |
| **Max Content Width** | `<1280px / 1440px / Full-Bleed>` | Reading prose always capped at `65ch` |
| **Hit Target Floor** | `<44×44px (HIG) / 48×48px (Mobile-First) / 32px desktop pointer-only>` | Touch/hybrid MUST be `≥ 44px` |
| **3D & Motion Tier** | `<Tier 1 native CSS or WAAPI / Tier 2 choreography / Tier 3 real-time 3D / Tier 4 cinema 3D & video>` | Task-matched default: Tier 1 for plain utility/CRUD UI; Tier 2–4 for showcases, landing pages, 3D, or launch media; step down one tier if a local tool is missing |
| **Video-as-Code Engine** | `<None / HyperFrames / Remotion / Motion Canvas>` | Select when targeting Tier 4 rendered video or frame-accurate output |
| **Companion Skills / MCPs** | `<None / e.g., gsap-skills, motion-design-skill, mcp-for-blender>` | Inspect `SKILL.md` + license before installing; log in `sources.md` |
| **Asset License Log** | `<N/A / motion/<slug>/sources.md>` | Required when using PBR scans, HDRIs, 3D models, fonts, or audio |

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

- [ ] Contrast verified ≥ 4.5:1 (normal text & small/essential standalone icons `< 24px`) and ≥ 3:1 (large text, large icons `≥ 24px`, borders, focus rings) across Light/Dark/High Contrast
- [ ] All touch/hybrid interactive targets ≥ 44×44px with ≥ 8px separation
- [ ] Clean reflow at `320px` width and `200%` text scaling with zero clipping or horizontal scroll
- [ ] Full keyboard navigation with visible `:focus-visible` indicator and zero focus traps
- [ ] No state or error communicated by color alone
- [ ] `prefers-reduced-motion: reduce` disables parallax/zoom/spring transitions
- [ ] Screen reader landmarks, heading hierarchy, form labels, and `aria-live` statuses verified
- [ ] Mobile safe area insets (`env(safe-area-inset-*)`) applied to fixed/sticky chrome

---

## 5. Motion & Visual Craft Sign-Off *(when applicable)*

- [ ] Motion is purposeful, limited to one focal interaction at a time, and not required for essential meaning
- [ ] Project-specific motion tokens are documented only when motion is used; reduced-motion alternative is verified
- [ ] Scroll-linked scenes preserve native scrolling and map the same position to the same state in both directions
- [ ] Storyboard/stills approval is scoped to deliverables where production cost or visual risk warrants it
- [ ] Deterministic `seek(time)` is used for rendered timelines or where reproducible scrubbing requires it, not by default
- [ ] Visual critic and full-size inspection are completed only for deliverables that require rendered visual QA, or marked `blocked` when unavailable
- [ ] Third-party assets and licenses are logged when assets are used
