# UI Design System Skill (`ui-design-system`)

A reusable, agent-portable, project-customizable AI agent skill for designing, building, animating, and auditing professional user interfaces. Synthesized from six industry design systems with **Apple Human Interface Guidelines (HIG)** as the primary authority for usability, depth, and accessibility, preserving **one non-conflicting `8px/4px` spacing scale** and composable, environment-aware motion, 3D, and scroll-story workflows.

---

## Six-System Foundation

| System | Primary Contribution |
| :--- | :--- |
| [**Apple HIG**](https://developer.apple.com/design/human-interface-guidelines/) *(Primary Authority)* | Usability pillars (clarity, deference, depth, forgiveness) and non-negotiable accessibility floor (`44×44px` hit targets, `4.5:1`/`3:1` contrast, Dynamic Type scaling, Reduce Motion, Safe Areas) |
| [**Material Design 3**](https://m3.material.io/foundations/layout/layout-overview/overview) | Window Size Classes (`Compact → Extra-Large`), Canonical Layouts (`List-Detail`, `Supporting Pane`, `Feed`), `4/8/12` column scaling, `48dp` mobile-first target upgrade |
| [**Microsoft Fluent 2**](https://fluent2.microsoft.design/layout) | `320px` minimum viewport floor (WCAG 400% zoom reflow), sentence-case UI copy, baseline vertical rhythm |
| [**IBM Carbon**](https://www.carbondesignsystem.com/building-blocks/foundations/spacing/overview) | Strict `2/4/8` spacing discipline (zero odd nudges), Productive vs. Expressive dual modes, Wide/Narrow/Condensed grid gutters |
| [**Atlassian Design System**](https://atlassian.design/foundations/spacing) | Composite semantic tokens, Light/Dark/High Contrast multi-mode themes, compositional layout primitives |
| [**Ant Design**](https://ant.design/docs/spec/layout) | Enterprise workspace shells (top-bottom / left-right / top-left-right), structured responsive gutters, high-density tabular legibility |

---

## Repository Structure

```text
UI-Design-System-Skill/
├── SKILL.md                                     # Lean agent entry point & 5-mode complementary workflow router
├── README.md                                    # Documentation & installation guide
├── CHANGELOG.md                                 # Version history
├── LICENSE                                      # MIT License
├── .gitattributes                               # Cross-platform LF normalization
├── references/
│   ├── design-systems-comparison.md             # Complete 6-system matrix & conflict resolution guide
│   ├── tokens-and-presets.md                    # Canonical spacing scale, density/type presets, motion mapping & a11y specs
│   ├── creative-3d-motion-media.md              # 4-tier motion, 3D, and media toolstack & craft guide
│   ├── cinematic-scroll-interfaces.md            # Reversible scenes, research demos, and portable QA
│   └── motion-production-workflows.md           # Deliverable-scoped production playbooks and QA
└── assets/
    └── templates/
        ├── project-design-profile.md            # Fill-in customization profile (locks 1 scale, grid, mode & motion stack)
        └── design-tokens.css                    # Drop-in unified CSS custom properties + motion & a11y utilities
```

---

## Five Complementary Agent-Portable Modes

Modes are not exclusive choices or a required sequence. Infer all modes that fit, combine their references, and revisit as needed without asking the user to choose. Use progressive disclosure to load applicable references:

1. **Mode 1 (Configure):** Lock one spacing scale, density/typography mode, grid, and task-matched motion/3D/video tier in `DESIGN_PROFILE.md` + `design-tokens.css`.
2. **Mode 2 (Design & Build):** Implement responsive screens and components with semantic layout primitives, task-matched motion (`Tier 1–4`), full interaction states, and Apple HIG accessibility.
3. **Mode 3 (Audit):** Run a 5-gate audit covering Spacing Integrity, Grid & Reflow (`320px`), Typography Discipline, Apple HIG Accessibility, and Motion & Visual Craft.
4. **Mode 4 (Motion, 3D & Launch-Film Production):** Use relevant production playbooks, portable text-only handoff when tools are unavailable, and deliverable-scoped visual QA when needed.
5. **Mode 5 (Composable Design Guides & Cinematic Scroll Interfaces):** Storyboard `understanding → change → handoff`; implement reversible native scroll with stable content, shared data state, static and reduced-motion baselines, and explicit runtime handoff checks.

---

## Key Rules Enforced

1. **Zero Conflicting Spacing Scales (Rule of One):**
   - Strictly locked to `0, 2*, 4, 8, 12, 16, 24, 32, 40, 48, 64, 80, 96` (`px`, authored in `rem`; `2px` restricted to optical hairlines).
   - Off-scale values (`6, 10, 14, 18, 20, 22, 28, 36px`) are banned.
   - Switching density (**Productive**, **Standard**, **Expressive**) remaps semantic aliases (`--gap-stack`, `--pad-card`, `--grid-gutter`) onto the **same** scale.
2. **Task-Matched 4-Tier Motion, 3D Craft & Code-Driven Video:**
   - Match the tool tier directly to the task: keep plain CRUD/utility UI at **Tier 1** (zero bloat), and use **Tier 2–4** for showcases, landing pages, 3D animations, exploded hardware views, or launch videos (never flat wireframe output). If a Tier 3/4 tool (such as Blender or HyperFrames) is missing locally, say so and ask before installing or step down cleanly by one tier.
   - **Tier 1 (Standard UI & Lightweight Depth):** Native CSS transitions, CSS 3D (`perspective`, `preserve-3d`), CSS Scroll-Driven Animations, and WAAPI. Native scroll remains in control.
   - **Tier 2 (Choreographed Motion & Scroll Storytelling):** `Motion` (`motion` / Framer Motion), `GSAP + ScrollTrigger`, `Lenis`, `Anime.js`, `dotLottie`, and `transitions.dev`.
   - **Tier 3 (Real-Time 3D, Shaders & Interactive Vectors):** `Three.js` / `R3F + @react-three/drei`, `glTF-Transform`, `pmndrs/postprocessing` + `n8ao`, `camera-controls`, `paper-design/shaders`, `lygia`, `spark` (Gaussian Splats), `rapier`, `three-gpu-pathtracer`, `Spline`, `Rive`, `Theatre.js`, and `Web Audio / Tone.js`.
   - **Tier 4 (Photorealistic 3D, Exploded Hardware & Code-Driven Video):** `Blender` (Cycles + OIDN + AgX, Python scripting, `.glb` export, optional Blender MCP `ahujasid/mcp-for-blender`) + `HyperFrames` (`heygen-com/hyperframes`), `Remotion`, or `Motion Canvas` paired with cue-synced accessible DOM hotspots and stills-first QA gates.
3. **Apple HIG Accessibility Gate:**
   - `≥ 4.5:1` normal text & small/essential standalone icon (`< 24px`) contrast, `≥ 3:1` large text, large icons (`≥ 24px`), & UI boundaries, `≥ 44×44px` touch targets with `≥ 8px` target gaps, `200%` text scaling + `320px` reflow, non-color status redundancy, full keyboard/focus management, `prefers-reduced-motion` fallbacks, user-initiated audio only, and safe-area insets.

---

## Installation & Usage

This repository follows the open `SKILL.md` skill structure (`SKILL.md`, `references/`, and `assets/templates/`) so it works with any AI coding assistant, agent framework, or manual front-end workflow.

### 1. Global Installation (Available Across All Projects)
Clone this repository into your preferred AI tool's global skills directory (or symlink it so updates stay in sync across tools):

```bash
git clone https://github.com/07shb7/UI-Design-System-Skill.git <your-global-skills-dir>/ui-design-system
```

Or install using the open skills CLI:

```bash
npx skills add 07shb7/UI-Design-System-Skill
```

### 2. Project-Local Installation (Shared With a Repository)
Add the skill inside your project's local skills folder (commonly `.agents/skills/ui-design-system/` or your team's shared conventions folder):

```bash
git clone https://github.com/07shb7/UI-Design-System-Skill.git .agents/skills/ui-design-system
```

### 3. Direct / Manual Usage
- Point any coding assistant or reviewer directly to `SKILL.md` as the project's UI design standard.
- Copy `assets/templates/project-design-profile.md` into your project docs (e.g., `docs/DESIGN_PROFILE.md`) to lock one spacing scale, grid, typography mode, and motion/3D stack.
- Copy `assets/templates/design-tokens.css` into your stylesheet architecture as your base token layer.

### Example Prompts
- *"Use `ui-design-system` in Mode 1 (Configure) to create a `DESIGN_PROFILE.md` and `design-tokens.css` for this SaaS dashboard (Productive mode, 12-col grid)."*
- *"Use `ui-design-system` in Mode 2 to build this product page in Expressive mode with Tier 3 Three.js depth, GSAP scroll choreography, and full Apple HIG accessibility."*
- *"Use `ui-design-system` in Mode 3 (Audit) on `src/styles/` to flag off-scale spacing values, motion easing issues, and contrast or touch-target violations."*
- *"Use `ui-design-system` in Mode 4 (Interface Launch Film playbook) to storyboard and build a 15-second code-driven launch video from our real app screens with stills-first approval."*
- *"Use `ui-design-system` in Mode 4 (3D Realism Rescue playbook) to diagnose why our Three.js product hero looks flat against this studio photo and fix the top 3 lighting/contact/material issues."*
- *"Use `ui-design-system` to tell a scroll-linked data story with reversible scenes, accessible static content, and one shared data state for charts and numbers."*

---

## License

Released under the [MIT License](./LICENSE).
