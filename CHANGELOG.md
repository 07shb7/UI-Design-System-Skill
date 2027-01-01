# Changelog

All notable changes to the `ui-design-system` skill will be documented in this file.

## [v2.0] - 2027-01-01

### Added
- **4-Tier Task-to-Toolstack Decision Table (`SKILL.md`):** Surfaced the full signature toolstack directly in `SKILL.md` (CSS transitions/CSS 3D/Scroll-Driven Animations/WAAPI, Motion, GSAP + ScrollTrigger, Lenis, Anime.js, dotLottie, Three.js, React Three Fiber + `@react-three/drei`, glTF-Transform, Spline, Rive, Theatre.js, Web Audio / Tone.js, Blender Cycles/OIDN/AgX + optional `ahujasid/mcp-for-blender`, HyperFrames, Remotion, and Motion Canvas) so models reading only `SKILL.md` never miss the skill's capabilities.
- **Interaction Demonstrates Research (`SKILL.md`, `references/cinematic-scroll-interfaces.md`):** Added the evidence-led interactive demo pattern with falsifiable baseline, single meaningful intervention, shared derived state, counterexample/limitation, reversible reset, source link, and static/reduced-motion verification.

### Changed
- **Task-Matched Defaults & Stronger Router (`SKILL.md`, `README.md`, `references/`, `assets/templates/`):** Replaced passive "optional" / "lightest tier" phrasing with explicit task-matched rules across `SKILL.md`, `README.md`, `references/creative-3d-motion-media.md`, `references/motion-production-workflows.md`, `references/tokens-and-presets.md`, and `assets/templates/project-design-profile.md` (Tier 1 for plain CRUD/utility UI with zero bloat; Tier 2–4 for showcases, landing pages, 3D animations, and launch videos; never deny missing Tier 3/4 tools, ask before installing or step down cleanly by one tier). Strengthened the Quick Router so models load `references/creative-3d-motion-media.md` and `references/motion-production-workflows.md` for tool and workflow questions as well as implementation.

## [v1.2] - 2026-12-28

### Added
- **Composable Modes and Cinematic Scroll Guide (`SKILL.md`, `references/cinematic-scroll-interfaces.md`):** Added Mode 5 with explicit trigger boundaries, complementary routing, `understanding → change → handoff` scene storyboards, native reversible scroll, shared real data state, and portable static/reduced-motion/runtime verification.
- **Scroll and Motion QA Contracts (`references/creative-3d-motion-media.md`, `references/motion-production-workflows.md`):** Added reversible native-scroll guidance and made visual production gates deliverable-scoped.

### Changed
- **Project-Fit Motion and Scoped Production Gates (`SKILL.md`, `references/tokens-and-presets.md`, `references/creative-3d-motion-media.md`, `references/motion-production-workflows.md`):** Treat motion timings and easing as project-profile values or adaptable token defaults; keep GPU compositing, springs, staggering, autoplay, and loops optional; allow combined playbooks and scope approval/visual QA to user review and deliverable risk. Preserved v1.1 token values and the unified spacing scale.
- **Documentation (`README.md`):** Documented five complementary modes and scroll-story routing.

## [v1.1] - 2026-12-27

### Added
- **Agent-Portable Quick Router & Mode 4 (`SKILL.md`):** Added a top-level Task → Mode → Reference File router for progressive disclosure across any AI model/environment, standardized all modes with `Inputs → Steps → Gates → Outputs`, added **Mode 4 (Motion, 3D & Launch-Film Production)** with deliverable-scoped gates/outputs, and added **Gate 5 (Motion & Visual Craft)** plus explicit `pass` / `fail` / `not applicable` / `blocked` audit statuses to Mode 3.
- **Motion Choreography Tokens & Reduced-Motion Reset (`references/tokens-and-presets.md`, `assets/templates/design-tokens.css`):** Added `--ease-accelerate` (asymmetric exits), `--duration-screen` (`500ms`), `--stagger-tight` (`30ms`), `--stagger-base` (`50ms`), an authoritative Interaction → Token → Reduced-Motion lookup table, zeroed CSS delays/staggers under `prefers-reduced-motion: reduce`, and aligned documented responsive/glass aliases (`--pad-page`, `--grid-gutter`, `--glass-blur`) with `design-tokens.css`.
- **Agent Motion & 3D Production Playbook (`references/motion-production-workflows.md`):** Added an environment capability probe (with a text-only/read-only handoff branch), canonical production folder, manifest-keyed resumable rendering and concrete `jumps`/`flicker` verification contracts, 5 production playbooks (*Interface Launch Film*, *Studio 3D Product Showcase*, *Exploded "How It Works"*, *Reference Rhythm & Curve Extraction*, *3D Realism Rescue*), **Playbook 6 (Independent Visual Critic Protocol)** as the shared Mode 3/Mode 4 QA stage, and a security-gated companion skills/MCP adoption directory.
- **Expanded Tier 1–4 Decision Tables & 3D/Audio Craft (`references/creative-3d-motion-media.md`):** Added Goal → Pick → Fallback tables covering `Lenis`, `Anime.js`, `dotLottie`, `transitions.dev`, `glTF-Transform`, `pmndrs/postprocessing`, `n8ao`, `camera-controls`, `paper-design/shaders`, `lygia`, `spark`, `rapier`, `three-gpu-pathtracer`, `Remotion`, `Motion Canvas`, `mcp-for-blender`, `Tone.js`, `jsfxr`, and `wavesurfer.js`; added interface choreography rules, physical lighting/AgX/bevel/contact-shadow realism craft, exploded-view rules, and launch-film audio mixing guardrails.
- **Template & Docs Updates (`assets/templates/project-design-profile.md`, `README.md`):** Added Video-as-Code engine, Companion Skills/MCP, and Asset License Log fields plus a Motion & Visual Craft pre-release sign-off checklist.

## [v1.0] - 2026-12-25

### Added
- **Main Skill Runbook (`SKILL.md`):** Configure, Design & Build, and Audit workflows anchored on Apple HIG usability, depth, and accessibility standards.
- **Six-System Comparative Study (`references/design-systems-comparison.md`):** Full comparison matrix and conflict-resolution rules across Apple HIG, Material Design 3, Microsoft Fluent 2, IBM Carbon, Atlassian Design System, and Ant Design.
- **Unified Tokens & Presets (`references/tokens-and-presets.md`):** Single locked `8px/4px` spacing scale (zero off-scale mixing), Productive/Standard/Expressive density and typography presets on a `4px` line-height grid, responsive `4/8/12` window size classes, motion tokens, and Apple HIG verification matrix.
- **Creative 3D, Motion & Interactive Video Playbook (`references/creative-3d-motion-media.md`):** 4-tier library selection guide (CSS 3D/WAAPI, Motion/GSAP ScrollTrigger, Three.js/R3F/Spline/Rive/Theatre.js, and Blender + HyperFrames interactive web video pipelines) plus proven accessible 3D and Web Audio interaction patterns.
- **Project Customization Templates (`assets/templates/`):** Ready-to-use `project-design-profile.md` and `design-tokens.css` drop-in templates.
- **Repository Hygiene:** MIT `LICENSE`, `.gitattributes` LF normalization, and agent-agnostic installation and usage documentation.
