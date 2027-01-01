---
name: ui-design-system
description: >-
  Establish, customize, apply, and audit a professional UI design system synthesized
  from Apple HIG (primary usability, depth, and accessibility authority), Material
  Design 3, Fluent 2, IBM Carbon, Atlassian Design System, and Ant Design. Enforces
  a single non-conflicting 8px/4px spacing scale, responsive layout grids, semantic
  typography, WCAG/HIG accessibility standards, and agent-portable workflows for
  choreographed UI motion, real-time 3D showcases, and code-driven launch films
  (Motion, GSAP, Three.js, R3F, Blender, HyperFrames, Remotion). Use when
  designing, building, or styling interfaces, creating project design profiles or
  tokens, choosing 3D/motion stacks, producing UI launch films or 3D product
  showcases, or auditing UI consistency, motion craft, and accessibility.
---

# UI Design System Skill

Build, animate, and audit consistent, accessible, professional interfaces grounded in six industry design systems:

- **Primary Usability & Accessibility Authority:** Apple Human Interface Guidelines (HIG)
- **Layout, Responsive & Adaptive Architecture:** Material Design 3 (window size classes, canonical layouts), Fluent 2 (320px zoom floor, sentence-case clarity), Ant Design (workspace shells)
- **Spacing, Density & Token Discipline:** IBM Carbon (2x grid, Productive vs. Expressive modes, gutter modes), Atlassian Design System (semantic design tokens, layout primitives)

---

## Quick Mode & Reference Router (Progressive Disclosure)

Treat modes as complementary lenses, not exclusive choices or a required sequence. Infer and apply every mode that fits the request, combine their references, and revisit a mode when evidence or implementation reveals a need. Do not ask the user to choose a mode. **Read the matching reference file(s) BEFORE answering questions about tools or writing code:**

| User Goal | Apply these modes | Load these files |
| :--- | :--- | :--- |
| Explain tools, capabilities, motion, 3D, **Blender**, or video workflows | Reference lookup (+ applicable modes) | [references/creative-3d-motion-media.md](./references/creative-3d-motion-media.md) and [references/motion-production-workflows.md](./references/motion-production-workflows.md) |
| New project, tokens/profile, or initial screen build | **Mode 1 + Mode 2** | [references/tokens-and-presets.md](./references/tokens-and-presets.md), [assets/templates/project-design-profile.md](./assets/templates/project-design-profile.md), [assets/templates/design-tokens.css](./assets/templates/design-tokens.css) |
| Restyle screens or build UI | **Mode 2**, plus Mode 1 if profile/tokens are missing; Mode 3 for requested review | Project `DESIGN_PROFILE.md`; always load [references/creative-3d-motion-media.md](./references/creative-3d-motion-media.md) for any showcase, landing page, animation, 3D, or media UI |
| Audit or fix existing UI, CSS, motion, or accessibility | **Mode 3**, plus Mode 2 for fixes | Target files + [references/tokens-and-presets.md](./references/tokens-and-presets.md); [references/motion-production-workflows.md](./references/motion-production-workflows.md) Playbook 6 when rendered visuals or motion need review |
| Interactive 3D showcase, launch film, motion-led interface, or scroll narrative | **Mode 2 and/or Mode 4 and/or Mode 5**, as applicable; add Mode 3 to audit | [references/creative-3d-motion-media.md](./references/creative-3d-motion-media.md) and [references/motion-production-workflows.md](./references/motion-production-workflows.md); add [references/cinematic-scroll-interfaces.md](./references/cinematic-scroll-interfaces.md) for scroll-led narrative or research demos |
| Explain or resolve cross-system design conflicts | Applicable mode(s) plus reference | [references/design-systems-comparison.md](./references/design-systems-comparison.md) |

> **Environment Portability Rule:** Probe available tools and permissions, use the lightest viable approach that matches the task tier, and never assume a shell, agent harness, memory filename, or installed binary. Text-only work still produces a useful blueprint and explicit verification handoff. Ask before installing missing dependencies or external companion skills.

---

## 4-Tier Task-to-Toolstack Decision Table

This skill explicitly includes a 4-tier motion, 3D, and video toolstack. Pick the tier that matches the **user's task**, not a flat default. Open [references/creative-3d-motion-media.md](./references/creative-3d-motion-media.md) and [references/motion-production-workflows.md](./references/motion-production-workflows.md) for full selection tables, craft rules, and production playbooks whenever asked about tools, motion, 3D, Blender, or video workflows.

| Tier | Best For (Task-Matched Default) | Signature Toolstack |
| :--- | :--- | :--- |
| **Tier 1: Standard UI & Lightweight Depth** | Plain CRUD forms, data tables, settings, dashboards, admin apps, fast state transitions | Native CSS transitions, CSS 3D (`perspective`, `preserve-3d`), CSS Scroll-Driven Animations, WAAPI |
| **Tier 2: Choreographed Motion & Scroll Storytelling** | Landing pages, onboarding, interactive explainers, editorial scroll narratives, shared-element UI | **Motion** (`motion` / Framer Motion), **GSAP + ScrollTrigger**, **Lenis**, **Anime.js**, **dotLottie** |
| **Tier 3: Real-Time 3D, Shaders & Interactive Vectors** | Interactive 3D product viewers, hero showcases, custom shaders, physics toys, state-machine vectors | **Three.js**, **React Three Fiber + `@react-three/drei`**, **glTF-Transform**, **Spline**, **Rive**, **Theatre.js**, **Web Audio / Tone.js** |
| **Tier 4: Photorealistic 3D, Exploded Hardware & Code-Driven Video** | Studio product reveals, exploded hardware teardowns, launch films, scripted MP4 demos | **Blender** (Cycles + OIDN + AgX, Python scripting, `.glb` export, optional Blender MCP `ahujasid/mcp-for-blender`) + **HyperFrames** (`heygen-com/hyperframes`), **Remotion**, or **Motion Canvas** |

### Task-Matched Defaults (Mandatory)
- **Do NOT bloat plain utility UI:** For CRUD forms, tables, settings, and admin panels, stay at **Tier 1**. Do not add 3D scenes, shaders, or video engines where they do not serve the task.
- **Do NOT default to flat wireframes on creative requests:** When the user asks for a showcase, landing page, 3D animation, exploded hardware view, or launch video, target **Tier 2, 3, or 4**. Never downgrade an explicit visual/motion request into static flat boxes.
- **Missing local tool rule:** If a Tier 3 or Tier 4 tool (such as **Blender** or **HyperFrames**) is not installed locally, state clearly that this skill covers it, report that it is missing in the current environment, and ask before installing or step down cleanly by one tier (for example, Tier 4 to Tier 3 Three.js/R3F, or Tier 3 to Tier 2 CSS 3D/GSAP). **Never** pretend the skill does not include the tool.

---

## Core Non-Negotiable Rules (Apple HIG Authority)

These usability and accessibility rules apply to **every** project regardless of density preset or visual brand:

### 1. Usability Principles (Apple HIG)
- **Clarity:** Content is legible at every viewing distance; icons are unmistakable or paired with visible labels; hierarchy is immediately scannable top-to-bottom, leading-to-trailing.
- **Deference:** Chrome and containers stay quiet so user content and primary actions lead; choose materials that fit the content and environment rather than requiring translucency.
- **Depth & Tactile Craft:** Use hierarchy, contrast, layering, elevation, imagery, or motion when they clarify content. Tilt, glass, specular sheen, and spring motion are task-matched techniques: skip them on dense utility screens (Tier 1), and apply them on showcases or interactive demos (Tier 2–4) when they elevate clarity and craft.
- **User Control & Forgiveness:** Provide immediate, fluid feedback for every interaction (hover, press, loading, success, error), clear affordances, reversible actions (Undo), and explicit confirmation before destructive actions.
- **Structural Hierarchy:** Use alignment to show peer relationships and indentation/containment to show parent-child hierarchy. Use CSS logical properties (`margin-inline`, `padding-block`) to support RTL localization cleanly.

### 1b. Purposeful Motion & Visual Craft (When It Serves the Task)

Motion and depth are design tools, not a polish quota. Keep the default interface usable without motion, then add only movement that communicates state, causality, hierarchy, or progress. Keep one focal interaction at a time; a coherent group may move together when it has one clear purpose. Use the project profile and [references/tokens-and-presets.md](./references/tokens-and-presets.md) for project-specific values rather than prescribing exact timings, fonts, or colors globally.

- Use asymmetric enter/exit easing where it improves comprehension; reserve linear motion for continuous progress or direct scroll/time mapping. Match motion richness to the task tier: keep Tier 1 utility UI calm and direct; apply springs, parallax, shaders, or choreography on Tier 2–4 showcases and narratives when they clarify causality or craft.
- Keep interactive controls semantic, stable, and understandable; do not replace native controls just to animate them.
- Use deterministic `seek(time)` timelines when reproducible scrubbing or rendered output requires them, not for ordinary interface transitions.
- Storyboard and request still approval only for deliverables whose risk or cost justifies it. Scope render budgets, frame metrics, encoding, and visual critic gates to the relevant rendered deliverable.
- Select the matching tier from the **4-Tier Task-to-Toolstack Decision Table** above (and [references/creative-3d-motion-media.md](./references/creative-3d-motion-media.md)), including a clean one-tier step-down or text-only handoff when tools are unavailable.
- Respect reduced motion with static content or a concise state change; never make essential information depend on animation.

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

## Executable Workflows (5 Complementary Modes)

Apply all modes relevant to the task. They are not mutually exclusive and have no mandatory order: combine references, revisit decisions as the work develops, and never ask the user to pick a mode.

### Mode 1: Configure a Project Design Profile
- **Inputs:** Target platform(s), density/typography mode, grid/shell, scale lock, brand + creative/video stack overrides (infer from existing repo when possible; confirm missing choices).
- **Steps:**
  1. Read [references/tokens-and-presets.md](./references/tokens-and-presets.md).
  2. Lock the 5 project decisions:
     - **Platform target:** Web responsive, Mobile touch-first, Native iOS/macOS, or Desktop workspace
     - **Density & Typography mode:** `Productive` (`14px`), `Standard` (`16px`), or `Expressive` (`16–18px` + fluid display)
     - **Grid & Shell:** `4/8/12` (default), `16-col` (Carbon), or `24-col` (Ant) + canonical layout
     - **Scale lock:** Unified `8px/4px` scale (default; map framework aliases onto it; only lock to an immutable third-party token runtime when required, never mix)
     - **Brand & Creative Stack:** Typefaces, color palette / dark + high-contrast modes, radius style, task-matched 3D/motion tier (`Tier 1–4`), video-as-code engine when targeting Tier 4 (`HyperFrames` / `Remotion` / `Motion Canvas`), and any companion skills/MCPs
  3. Populate [assets/templates/project-design-profile.md](./assets/templates/project-design-profile.md) into `docs/DESIGN_PROFILE.md` (or merge into `docs/DESIGN_SYSTEM.md`).
  4. Generate the token stylesheet from [assets/templates/design-tokens.css](./assets/templates/design-tokens.css) (or adapt to Tailwind/CSS-in-JS preserving the exact locked scale).
- **Gate:** Profile locked before building screens.
- **Outputs:** `docs/DESIGN_PROFILE.md` + `design-tokens.css` (or framework token config).

### Mode 2: Design & Build UI
- **Inputs:** Target screen/component spec + project's `DESIGN_PROFILE.md` (if absent, apply **Standard Mode** + **Unified 8px/4px Scale** and state that default explicitly).
- **Steps:**
  1. Build layouts with semantic primitives (`Stack`, `Inline`, `Grid`, `Container`, `Pane`) mapped exclusively to spacing tokens, with zero arbitrary spacing pixels.
  2. Match motion and depth to the task tier: keep plain utility/CRUD UI at **Tier 1** (clean CSS, zero bloat), and target **Tier 2–4** for showcases, landing pages, 3D animations, or launch media. Always load [references/creative-3d-motion-media.md](./references/creative-3d-motion-media.md) for Tier 2–4 work; also apply Mode 5 for cinematic scroll storytelling.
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
     - Motion behavior follows the project profile when present. If no profile exists, use [references/tokens-and-presets.md](./references/tokens-and-presets.md) as adaptable defaults, not exact requirements; select properties for the effect and target devices rather than requiring GPU-composited properties.
     - Single-focus motion with no competing simultaneous animations
     - For rendered deliverables that need image-based visual QA, use **Playbook 6 (Independent Visual Critic)** in [references/motion-production-workflows.md](./references/motion-production-workflows.md). Ordinary screens and scroll interfaces do not require it; scope checks to the deliverable.
- **Outputs:** Prioritized findings list with exact file/line fixes and `pass` / `fail` / `not applicable` / `blocked` status per gate.

### Mode 4: Motion, 3D & Launch-Film Production
- **Trigger:** Interactive 3D product showcases, exploded hardware views, interface launch films, reference-rhythm remakes, or 3D realism rescues.
- **Steps:**
  1. Load [references/creative-3d-motion-media.md](./references/creative-3d-motion-media.md) and [references/motion-production-workflows.md](./references/motion-production-workflows.md).
  2. **Environment Probe:** Detect available local runtimes/tools (Node, Python, FFmpeg, **Blender**, headless browser, GPU, and image inspection). Match the request's tier; if a Tier 3/4 tool (such as Blender or HyperFrames) is missing locally, state clearly that this skill supports it, ask before installing, or step down cleanly by one tier. If running text-only or read-only without render tools, follow the **No-Tools Handoff Branch** in `motion-production-workflows.md`. Never install silently.
  3. **Pick Relevant Production Playbooks (1–5):** Select one or combine workflows as the deliverable requires (*1: Interface Launch Film*, *2: Studio 3D Product Showcase*, *3: Exploded "How It Works"*, *4: Reference Rhythm & Curve Extraction*, or *5: 3D Realism Rescue*).
  4. **Apply Deliverable-Scoped Gates & QA:**
     - *Gate A (Stills, when useful):* Storyboard relevant scenes. Request review only when the user asks or production risk/cost warrants it. For Playbook 5 triage, use before/after stills when visual review is needed.
     - *Gate B (Render Budget & Manifest, Multi-Frame Video/Sequence Deliverables Only):* Time 1 full-quality frame, report total render time, and write a manifest-keyed resumable render before multi-frame exports.
     - *Gate C (Scoped QA):* Use deterministic continuity and jump/flicker checks for rendered animation or sequences that need them; use Playbook 6 for image-based visual QA when relevant. Confirm applicable accessibility and reduced-motion behavior; mark unavailable checks `blocked` rather than inferring a pass.
- **Outputs (Scoped to Deliverable):**
  - *Animated Launch Film / Video Sequence:* Reproducible single-clock scene code, `story.md`, `sources.md`, verification sheet/metrics, encoded video (`H.264`, `yuv420p`), and static poster fallback.
  - *Interactive Web 3D / Exploded Showcase:* Optimized `.glb`/scene component, accessible keyboard controls, `sources.md`, and static poster + reduced-motion fallback.
  - *Still-Image Realism Rescue (Playbook 5):* Diagnosed defect list, updated scene/shader edits, side-by-side before/after stills, and Playbook 6 critic report.
  - *No-Tools / Read-Only Environment:* `story.md`, implementation blueprint, and verification handoff checklist with unexecuted checks marked `blocked`.

### Mode 5: Composable Design Guides & Cinematic Scroll Interfaces

For research, technical writing and evidence-led demos, apply [Interaction demonstrates research](./references/cinematic-scroll-interfaces.md#interaction-demonstrates-research) even when the primary control is not scroll. Make the question testable: baseline, intervention, observable result, limitation, reset and source.

- **Trigger:** Apply when the requested experience uses scroll position to reveal, explain, compare, or transform content as a narrative, guided walkthrough, or data story. This mode complements Modes 1–4; it does not replace them. A page with ordinary document scrolling does not trigger Mode 5.
- **Inputs:** User goal and evidence/data if relevant, content order, existing profile and implementation, supported browsers/devices, and available tooling. Infer the simplest working scope; do not ask the user to choose a mode or effects.
- **Steps:**
  1. Load [references/cinematic-scroll-interfaces.md](./references/cinematic-scroll-interfaces.md) and any applicable profile, token, motion, or production references. Combine applicable modes and revisit them as needed.
  2. Storyboard scenes as `understanding → change → handoff`: what the audience should understand, what changes on scroll, and what is handed to the next scene. Record entry/exit meaning, start/hold/settle states, reversibility, content fallback, and data source for each scene.
  3. Implement native, reversible scrolling. Keep semantic content in normal flow, preserve browser scroll and keyboard/touch behavior, and make scene state a pure, seekable function of scroll progress where animated. Support forward/reverse traversal, partial entry, fast reversal, settle, and restored scroll.
  4. For data stories, derive every visual and numeric representation from the same real state. Keep labels and controls stable while values update; explain the source and meaning of the state.
  5. Check static baseline, reduced motion, short viewport, both sides of actual breakpoints, keyboard/touch scrolling, and restoration. In text-only environments, provide the storyboard and an explicit implementation/verification handoff; mark unavailable runtime checks `blocked`.
- **Gates:** No scroll hijacking, hidden essential content, fake data, forced motion, clipped controls, or project-specific global timing/font/color rules. Use one focal interaction at most; motion must explain content. Scope expensive production gates to the deliverable that needs them.
- **Outputs:** Scene storyboard plus implementation or portable blueprint, source/data mapping where applicable, and a concise verification record with pass/fail/not applicable/blocked status.
