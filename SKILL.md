---
name: ui-design-system
description: >-
  Establish, customize, apply, and audit a professional UI design system synthesized
  from Apple HIG (primary usability, depth, and accessibility authority), Material
  Design 3, Fluent 2, IBM Carbon, Atlassian Design System, and Ant Design. Enforces
  a single non-conflicting 8px/4px spacing scale, responsive layout grids, semantic
  typography, WCAG/HIG accessibility standards, and agent-portable workflows for
  choreographed UI motion, real-time 3D showcases, and code-driven launch films.
  Use when designing, building, or styling interfaces, creating project design
  profiles or tokens, choosing 3D/motion stacks, producing UI launch films or 3D
  product showcases, or auditing UI consistency, motion craft, and accessibility.
---

# UI Design System Skill

Build, animate, and audit consistent, accessible, professional interfaces grounded in six industry design systems:

- **Primary Usability & Accessibility Authority:** Apple Human Interface Guidelines (HIG)
- **Layout, Responsive & Adaptive Architecture:** Material Design 3 (window size classes, canonical layouts), Fluent 2 (320px zoom floor, sentence-case clarity), Ant Design (workspace shells)
- **Spacing, Density & Token Discipline:** IBM Carbon (2x grid, Productive vs. Expressive modes, gutter modes), Atlassian Design System (semantic design tokens, layout primitives)

---

## Quick Mode & Reference Router (Load Only What You Need)

Pick the matching mode first and read **only** its listed reference files to keep context lean:

| User Goal | Mode | Load These Files |
| :--- | :--- | :--- |
| New or unconfigured project needs tokens/profile | **Mode 1: Configure** | [references/tokens-and-presets.md](./references/tokens-and-presets.md), [assets/templates/project-design-profile.md](./assets/templates/project-design-profile.md), [assets/templates/design-tokens.css](./assets/templates/design-tokens.css) |
| Build or restyle screens, layouts, components | **Mode 2: Design & Build** | Project's `DESIGN_PROFILE.md` (load [references/creative-3d-motion-media.md](./references/creative-3d-motion-media.md) *only* if Tier 2–4 motion/3D/audio is requested) |
| Review/fix existing UI, CSS, motion, or a11y | **Mode 3: Audit** | Target styles/components + [references/tokens-and-presets.md](./references/tokens-and-presets.md) (+ [references/motion-production-workflows.md](./references/motion-production-workflows.md) **Playbook 6** when auditing rendered visuals or motion) |
| Product 3D showcase, exploded view, UI launch film, reference rhythm remake, or 3D realism rescue | **Mode 4: Motion & 3D Production** | [references/creative-3d-motion-media.md](./references/creative-3d-motion-media.md), [references/motion-production-workflows.md](./references/motion-production-workflows.md) (**Playbooks 1–5** for production + **Playbook 6** for QA) |
| Explain or resolve cross-system design conflicts | **Reference** | [references/design-systems-comparison.md](./references/design-systems-comparison.md) |

> **Environment Portability Rule:** This skill is designed for any AI model in any workspace. Never assume specific OS shells, agent harnesses, memory filenames, or installed binaries. Probe available tools in the current environment first, pick the lightest viable tier, and ask the user before installing missing dependencies or external companion skills.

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

- **Single-Focus Choreography:** Move one primary focal point at a time so the eye always knows where to look. Avoid simultaneous competing animations across unrelated regions.
- **Asymmetric Easing:** Entering elements decelerate (`--ease-decelerate`); exiting elements accelerate (`--ease-accelerate`); state transitions use `--ease-standard`; tactile toggles/pills/settles use `--ease-spring`. Never use linear easing for UI state motion (reserve linear strictly for continuous scroll/video scrubs or progress meters).
- **Duration & Stagger Discipline:** Follow the authoritative interaction table in [references/tokens-and-presets.md](./references/tokens-and-presets.md): micro press feedback `100ms` (`--duration-micro`), small UI transitions `150–250ms` (`--duration-fast` `180ms`), compound transitions & modal exits `250–320ms` (`--duration-moderate` `280ms`), whole-screen/modal/launch entrances `400–600ms` (`--duration-expressive` `480ms` / `--duration-screen` `500ms`), and sibling staggers `30–60ms` (`--stagger-tight` `30ms` / `--stagger-base` `50ms`, zeroed under `prefers-reduced-motion: reduce`).
- **Tactile Interactive Controls:** Replace raw native widgets with crafted semantic controls (animated sliding-pill segmented controls, buttons with hover elevation + crisp active press `scale(0.97)` + clear focus/state transitions).
- **Deterministic Single-Clock Motion:** For choreographed timelines, 3D camera moves, and launch videos, drive all motion as pure functions of time (`seek(time)`) from one master clock so every frame is reproducible, scrubbable, and testable.
- **Stills-First Gate (Tier 3 & Tier 4):** Before animating 3D showcases, exploded views, or launch films, lock the storyboard by seconds and get `3–5` key stills approved (lighting and composition first, motion second).
- **Spatial Depth & Real Visual Craft:** Apply multi-layered elevation, frosted glass (`backdrop-filter: blur(16px) saturate(180%)`), subtle 3D perspective tilt + specular light on featured cards/heroes, and art-directed imagery/SVGs/PBR scans, never flat placeholder boxes.
- **Environment-Aware Tiered Stack:** Pick the lightest tier supported by the current workspace (details & fallbacks in [references/creative-3d-motion-media.md](./references/creative-3d-motion-media.md)):
  - *Tier 1 (Default, zero deps):* CSS 3D (`perspective`, `preserve-3d`), CSS Scroll-Driven Animations, WAAPI.
  - *Tier 2 (Choreography & Physics):* `Motion`, `GSAP + ScrollTrigger`, `Lenis`, `Anime.js`, `dotLottie`, `transitions.dev`.
  - *Tier 3 (Real-Time 3D, Shaders & Interactive Vectors):* `Three.js` / `R3F + drei`, `glTF-Transform`, `pmndrs/postprocessing` + `n8ao`, `camera-controls`, `paper-design/shaders` / `lygia`, `spark` (Gaussian Splats), `rapier`, `three-gpu-pathtracer`, `Spline`, `Rive`, `Theatre.js`.
  - *Tier 4 (Cinema 3D & Code-Driven Video):* `Blender` (Cycles/OIDN/AgX + optional Blender MCP) + video-as-code (`HyperFrames` for HTML/CSS/GSAP, `Remotion` for React, `Motion Canvas` for technical explainers) paired with cue-synced, accessible DOM overlays.
- **Graceful Degradation:** All 3D tilt, WebGL scenes, scroll-scrubbed videos, spring bounces, and scroll reveals MUST collapse cleanly to static posters or subtle `≤ 150ms` opacity fades under `prefers-reduced-motion: reduce`.

### 2. Accessibility Floor (Zero Exceptions)
- **Color Contrast:**
  - Normal text & small/essential standalone icons (`< 24px` regular or `< 18.67px` bold): minimum **4.5:1** contrast ratio.
  - Large text (`≥ 24px` regular or `≥ 18.67px` bold), large/non-essential icons (`≥ 24px`), and non-text UI boundaries/focus states: minimum **3:1** contrast ratio.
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
- **Host-Framework Alias Rule:** Prefer mapping any host framework's spacing aliases (e.g., Tailwind, CSS-in-JS) directly onto the locked `8px/4px` scale above. Only when an existing codebase strictly mandates an immutable third-party token runtime (e.g., `@atlaskit/tokens` or Fluent UI React v9) may you lock 100% to that host runtime (recorded explicitly in `DESIGN_PROFILE.md`) with zero mixing of unified-scale tokens.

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
- **Gutter Modes (Carbon pattern):** Use **Standard** (`24px` desktop / `16px` mobile) by default, **Narrow** (`16px`) for dense dashboards, or **Condensed** (`8px` / `--space-2`, or `0px` flush cells separated by `1px` divider borders; never `1px` as a spacing token) for data tile matrices.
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

## Executable Workflows (4 Modes)

### Mode 1: Configure a Project Design Profile
- **Inputs:** Target platform(s), density/typography mode, grid/shell, scale lock, brand + creative/video stack overrides (infer from existing repo when possible; confirm missing choices).
- **Steps:**
  1. Read [references/tokens-and-presets.md](./references/tokens-and-presets.md).
  2. Lock the 5 project decisions:
     - **Platform target:** Web responsive, Mobile touch-first, Native iOS/macOS, or Desktop workspace
     - **Density & Typography mode:** `Productive` (`14px`), `Standard` (`16px`), or `Expressive` (`16–18px` + fluid display)
     - **Grid & Shell:** `4/8/12` (default), `16-col` (Carbon), or `24-col` (Ant) + canonical layout
     - **Scale lock:** Unified `8px/4px` scale (default; map framework aliases onto it; only lock to an immutable third-party token runtime when required, never mix)
     - **Brand & Creative Stack:** Typefaces, color palette / dark + high-contrast modes, radius style, 3D/motion tier (`Tier 1–4`), optional video-as-code engine (`HyperFrames` / `Remotion` / `Motion Canvas`), and any companion skills/MCPs
  3. Populate [assets/templates/project-design-profile.md](./assets/templates/project-design-profile.md) into `docs/DESIGN_PROFILE.md` (or merge into `docs/DESIGN_SYSTEM.md`).
  4. Generate the token stylesheet from [assets/templates/design-tokens.css](./assets/templates/design-tokens.css) (or adapt to Tailwind/CSS-in-JS preserving the exact locked scale).
- **Gate:** Profile locked before building screens.
- **Outputs:** `docs/DESIGN_PROFILE.md` + `design-tokens.css` (or framework token config).

### Mode 2: Design & Build UI
- **Inputs:** Target screen/component spec + project's `DESIGN_PROFILE.md` (if absent, apply **Standard Mode** + **Unified 8px/4px Scale** and state that default explicitly).
- **Steps:**
  1. Build layouts with semantic primitives (`Stack`, `Inline`, `Grid`, `Container`, `Pane`) mapped exclusively to spacing tokens, with zero arbitrary spacing pixels.
  2. Apply Section `1b` motion/depth polish using the locked motion tokens (`--ease-decelerate` on enter, `--ease-accelerate` on exit, `--ease-spring` on tactile controls, `--stagger-*` on sibling reveals). Load [references/creative-3d-motion-media.md](./references/creative-3d-motion-media.md) if Tier 2–4 motion, 3D, shaders, or audio is involved.
  3. Implement all interactive and content states: **default, hover, focus-visible, active, disabled, loading, empty, and error**.
- **Gate:** Verify responsive reflow (`320px`), contrast (`4.5:1` / `3:1`), hit targets (`≥ 44×44px`), keyboard flow, and `prefers-reduced-motion: reduce`.
- **Outputs:** Production components/styles compliant with the locked profile.

### Mode 3: Audit an Existing UI or Motion Implementation
- **Inputs:** Target stylesheets, components, rendered pages, or motion frames.
- **Steps:** Run all 5 verification gates and report concrete file/line fixes (prioritize highest-impact defects first). Mark every check explicitly as **`pass`**, **`fail`**, **`not applicable`**, or **`blocked`** (for example, static code or screenshots alone cannot prove live keyboard focus traps, 200% zoom reflow, or screen-reader announcements; mark those `blocked` with the exact runtime test required rather than guessing `pass`):
  1. **Spacing Integrity:** Verify compliance with the spacing scale lock documented in `DESIGN_PROFILE.md` (default: unified `8px/4px` scale; flag off-scale values `6px`, `10px`, `14px`, `18px`, `20px`, `22px`, `28px`, `36px`, arbitrary offsets, undocumented host-runtime exceptions, or mixed token systems).
  2. **Grid & Reflow:** Verify clean breakpoints down to `320px` width (zero horizontal overflow), consistent outer margins, and coherent multi-pane adaptation.
  3. **Typography Discipline:** Verify single base body size per mode, `4px`-grid line heights, `≥ 12px` floor, `rem`/relative units, `45–75ch` prose measure, sentence case, and `tabular-nums` in data views.
  4. **Apple HIG Usability & Accessibility Gate:**
     - Contrast `≥ 4.5:1` (normal text & small/essential standalone icons `< 24px`) / `≥ 3:1` (large text, large icons `≥ 24px`, borders, focus rings) in Light, Dark, and High Contrast modes
     - Touch/hybrid hit targets `≥ 44×44px` with `≥ 8px` target separation
     - Full keyboard navigation + visible `:focus-visible` ring (`≥ 2px`, `2px` offset)
     - No color-only state indicators; `prefers-reduced-motion` respected (including zeroed delays/staggers); `200%` text scaling without clipping; safe area insets on mobile
  5. **Motion & Visual Craft Gate:**
     - Duration, easing asymmetry, and reduced-motion behavior match the authoritative interaction table in [references/tokens-and-presets.md](./references/tokens-and-presets.md) (`100ms` micro presses, `150–250ms` small elements / default `180ms`, `250–320ms` compound/exits / default `280ms`, `400–600ms` screen entrances / defaults `480–500ms`, and `30–60ms` allowed sibling staggers / default tokens `30ms` & `50ms`, zeroed under reduced motion); GPU-composited properties only
     - Single-focus motion with no competing simultaneous animations
     - When auditing rendered screens, 3D scenes, or motion frames, run **Playbook 6 (Independent Visual Critic)** in [references/motion-production-workflows.md](./references/motion-production-workflows.md) (hero + all four corners at full size, phone-size legibility on launch films, and `sources.md` license hygiene)
- **Outputs:** Prioritized findings list with exact file/line fixes and `pass` / `fail` / `not applicable` / `blocked` status per gate.

### Mode 4: Motion, 3D & Launch-Film Production
- **Trigger:** Interactive 3D product showcases, exploded hardware views, interface launch films, reference-rhythm remakes, or 3D realism rescues.
- **Steps:**
  1. Load [references/creative-3d-motion-media.md](./references/creative-3d-motion-media.md) and [references/motion-production-workflows.md](./references/motion-production-workflows.md).
  2. **Environment Probe:** Detect available local runtimes/tools (Node, Python, FFmpeg, Blender, headless browser, GPU, and image inspection). Select the lightest supported tier; if running text-only or read-only without render tools, follow the **No-Tools Handoff Branch** in `motion-production-workflows.md`. Wait for user approval before installing missing tools.
  3. **Pick & Run One Production Playbook (Playbooks 1–5):** Select the matching workflow (*1: Interface Launch Film*, *2: Studio 3D Product Showcase*, *3: Exploded "How It Works"*, *4: Reference Rhythm & Curve Extraction*, or *5: 3D Realism Rescue*).
  4. **Enforce Deliverable-Scoped Stop Gates & Attach Playbook 6 (QA):**
     - *Gate A (Stills First, Playbooks 1–4):* Storyboard by seconds (`story.md`) → get approval on `3–5` key stills before animating. *(For Playbook 5 still triage, use before/after stills directly.)*
     - *Gate B (Render Budget & Manifest, Multi-Frame Video/Sequence Deliverables Only):* Time 1 full-quality frame, report total render time, and write a manifest-keyed resumable render before multi-frame exports.
     - *Gate C (Quantitative + Independent Visual Critic QA, All Deliverables):* Verify single-clock `seek(time)` continuity and run numerical jump/flicker checks for animated deliverables; run **Playbook 6 (Independent Visual Critic)** on full-res outputs; confirm HIG accessibility & `prefers-reduced-motion` fallbacks (mark checks `blocked` if image inspection or runtime verification is unavailable).
- **Outputs (Scoped to Deliverable):**
  - *Animated Launch Film / Video Sequence:* Reproducible single-clock scene code, `story.md`, `sources.md`, verification sheet/metrics, encoded video (`H.264`, `yuv420p`), and static poster fallback.
  - *Interactive Web 3D / Exploded Showcase:* Optimized `.glb`/scene component, accessible keyboard controls, `sources.md`, and static poster + reduced-motion fallback.
  - *Still-Image Realism Rescue (Playbook 5):* Diagnosed defect list, updated scene/shader edits, side-by-side before/after stills, and Playbook 6 critic report.
  - *No-Tools / Read-Only Environment:* `story.md`, implementation blueprint, and verification handoff checklist with unexecuted checks marked `blocked`.
