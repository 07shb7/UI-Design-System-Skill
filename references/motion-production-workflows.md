# Agent Motion & 3D Production Workflows

> **Read this when:** A deliverable needs production guidance for an interface launch film, studio 3D product showcase, exploded walkthrough, reference-rhythm remake, or 3D realism rescue. Scroll-led interfaces also use [cinematic-scroll-interfaces.md](./cinematic-scroll-interfaces.md); modes complement each other.
>
> **Environment-Portable Design:** Every workflow below is structured as a deterministic state machine (`Inputs → Environment Probe → Steps → Stop Gates → Verification`) that any AI model can execute in any environment without relying on specific OS shells, proprietary agent harnesses, or pre-installed tools.

---

## 1. Environment Capability Probe (Run First)

Before writing scene code or proposing dependencies, inspect what the current workspace already provides:

1. **Check Available Runtimes, Permissions & Inspection Capabilities:**
   - **Workspace Access:** Can this agent write files and run shell commands, or is the environment read-only / text-only?
   - **Visual Inspection:** Can this agent (or a fresh reviewer) open/view rendered PNG/WebP stills at full resolution?
   - **Web / JS:** Node.js + package manager, Playwright or Puppeteer (headless frame capture).
   - **Video & Verification:** `ffmpeg` / `ffprobe`, Python (`numpy`, `scipy`, `opencv-python`) or Node image-diff tooling.
   - **3D & GPU:** `blender` (CLI/headless), available GPU / hardware acceleration.
2. **Select the Task-Matched Tier (or No-Tools Handoff Branch):**
   - Match the request's tier rather than flattening creative work: stay at **Tier 1** for plain utility/CRUD UI, and target **Tier 2–4** for showcases, landing pages, 3D animations, or launch media. If a Tier 3/4 tool (such as **Blender** or **HyperFrames**) is missing locally, state clearly that this skill covers it, report it missing, and ask before installing or step down cleanly by one tier (e.g., Tier 4 → Tier 3 Three.js/R3F, or Tier 3 → Tier 2 CSS 3D/GSAP). **Never** pretend the skill does not cover the tool.
   - **No shell/write access or no render/vision tools (Text-Only / Read-Only Branch):** Do not fabricate visual verification. Produce `story.md`, deterministic single-clock code/token blueprints, and a Playbook 6 verification handoff checklist, and explicitly mark every unexecuted runtime or visual check as **`blocked (environment capability unavailable)`**.
   - Have Node + headless browser + FFmpeg → **Tier 4 Interface Launch Films** (`HyperFrames` / `Remotion` / `Motion Canvas`) or **Tier 2** (`GSAP` / `Motion`).
   - Have WebGL/bundler only → **Tier 2/3 Interactive Web Showcases** (`GSAP` / `Motion` / `Three.js` / `R3F`).
   - Have Blender + Cycles + FFmpeg → **Tier 4 Photorealistic 3D, Exploded Hardware & Scroll-Scrubbed Video**.
3. **Install Gate (Never Install Silently):**
   - If a required tool is missing, present **one concise list** of what is missing (name, approximate size, official source, license) or propose a lighter fallback tier. Wait for explicit user approval before installing anything.

---

## 2. Canonical Production Workspace & Verification Harness

For any multi-frame showcase or launch film, isolate production artifacts in one dedicated directory (e.g., `motion/<project-slug>/`):

```text
motion/<project-slug>/
├── story.md          # Second-by-second timeline: time | what viewer sees | what they understand
├── sources.md        # Every third-party asset, font, HDRI, PBR scan, sound & its exact license
├── scene/            # Single-clock scene code (seek(time) / Blender Python / Remotion / HyperFrames)
├── frames/           # Saved numbered frames (enables resumable rendering)
├── sound/            # Audio mix code + source stems (optional)
├── tools/            # Lightweight project-local verification & export scripts
└── out/              # Stills, 15-frame contact sheets, final MP4 + static poster image
```

### Portable Verification Script Contracts (Implement in Python or Node)
Build only the scripts needed for the active deliverable:
- **`render` (Manifest-Keyed Atomic Resumable):** Write `frames/render-manifest.json` storing a run signature (content hashes of scene code + referenced assets, resolution, FPS, color management, and render/sample settings) plus a per-frame `{ sha256, width, height, runSignature }` entry. Always render each frame to a temporary file (`<frame>.tmp`) and **atomically rename** into place only after write completion. On resume, skip an existing frame **only** when its manifest `runSignature` and `sha256` match **and** a full image decode succeeds at the expected `width × height` dimensions (never rely on file size or header bytes alone); invalidate and re-render any missing, mismatched, or corrupt frame. For slow 3D renders, render **every 2nd frame first** (producing a full 30 fps preview early) before filling in-between frames for 60 fps.
- **`sheet` (Contact Sheet):** Composite `12–15` evenly spaced frames into one grid image for rapid visual pacing review.
- **`jumps` (Reproducible Numerical Continuity Check):** Compute per-frame transform deltas (or pixel-space optical-flow magnitude) across consecutive frames, **excluding cut timestamps and the `±1` adjacent frames declared in `story.md`**. Compare each non-cut frame's delta against `max(3 × rolling_median, min_step_floor)` using a **`5`-frame centered rolling window** and an explicit zero-median floor (`min_step_floor = 0.5%` of viewport diagonal in screen space, or `5%` of the clip's peak planned per-frame speed) so smooth movement starting after a stationary hold does not false-fail. **Fail** the pre-encode gate on any threshold breach or unexpected zero-delta stall (`delta == 0` during a declared active-motion window); fix the curve or document the intentional impulse in `story.md` before encoding.
- **`flicker` (Reproducible Temporal Stability Check, Tier 4 3D):** On optical-flow-aligned consecutive non-cut frame pairs, compute the mean absolute difference of high-pass luminance (`|L - GaussianBlur(L, σ=2)|`, normalized to `[0, 1]`). **Fail** if mean high-pass residual exceeds the reference clip's residual (when a reference exists) or exceeds `0.02` (`2%`) inside low-motion regions (`flow < 0.5 px/frame`). When neither a reference clip nor a static/low-motion background exists, measure the residual across warped non-occluded pixels (`forward-backward flow consistency < 1 px`), flag values `> 0.025`, and pair with a Playbook 6 full-res visual check. Fix denoiser passes (albedo + normal) or sample count first, or apply temporal stabilization only as a last resort; never mask flicker with fake film grain.
- **`encode` (Deterministic Delivery):** Verify contiguous frame numbering (`0..N-1`) with verified manifest signatures and full decode before muxing frames (+ optional audio) to web-ready MP4 (`H.264`, `yuv420p`, `+faststart`, `-1 dB` audio peak ceiling) plus a high-res static `poster.webp` for LCP and `prefers-reduced-motion: reduce`.

---

## 3. Production Playbooks (1–5) & QA Critic Protocol (6)

Use the production playbook(s) relevant to the deliverable; combine this guidance with applicable design, scroll, and audit modes. Use **Playbook 6** for rendered visual QA when the deliverable needs it (and in Mode 3 when auditing rendered visuals or motion), not as a universal gate. Follow deliverable-scoped gates only.

---

### Playbook 1: Interface Launch Film
- **Trigger:** User wants a product launch video, feature teaser, or animated UI showcase built from real app screens in code.
- **Inputs:** Live app URL, component source, or real screenshots; the hero moment; and the requested delivery duration/aspect ratio when specified. Use sensible project-fit defaults if unspecified.
- **Steps:**
  1. Choose the video-as-code engine and state why in 1 line: **HyperFrames** (HTML/CSS/GSAP), **Remotion** (existing React components), or **Motion Canvas** (conceptual/diagrammatic UI).
  2. Write `story.md` as a second-by-second table (`Second | What Viewer Sees | What They Understand`). Use **real copy and real UI states** from the app, never lorem ipsum or invented features.
  3. Generate a small set of key stills appropriate to the film and its risk (for example: opening, setup, hero interaction, payoff, closing).
  4. **STOP GATE A:** Request approval before animation when the user requested review or production risk justifies the checkpoint; otherwise proceed with a documented storyboard.
  5. For rendered film timelines, use one deterministic clock (`seek(time)`). Follow the project profile when present; otherwise adapt the defaults in [tokens-and-presets.md](./tokens-and-presets.md) to the content and interaction. Use one focal movement at a time; pointer paths and camera moves are optional craft choices, not requirements.
  6. Render frame-by-frame (never noisy live screen recording), generate contact sheet, and encode MP4 + static poster.
- **Verification:**
  - Readability check at phone preview width (every label/headline clearly legible).
  - Frame 0 is already visually striking and in motion (no blank fade-in).
  - Run **Playbook 6 (Independent Visual Critic)** on full-res frames.

---

### Playbook 2: Studio 3D Product Showcase
- **Trigger:** User wants a photorealistic 3D product render, interactive Three.js product hero, or looping studio turntable/reveal.
- **Inputs:** Product photos/dimensions from 2–3 angles (if a side is unseen, ask; never invent geometry), target mood (clean seamless backdrop or dark studio surface), interactive WebGL vs. pre-rendered video target.
- **Steps:**
  1. Write down measured proportions, seams, ports, and material zones before modeling or configuring `.glb` assets.
  2. Enforce physical craft: micro-bevel every hard edge, assign physically accurate PBR materials (directional brushed grain, plastic micro-roughness, glass thickness), and add subtle contact wear only where hands touch.
  3. Set up studio lighting **before** adding fine details: 1 large soft side key light, 1 narrow rim/edge light, 1 reflection card for specular metals, AgX tone mapping, and grounded contact shadows.
  4. Generate stills when they help review or de-risk the deliverable.
  5. Request still review only when the user asks or production risk/cost warrants a checkpoint.
  6. If animation is part of the deliverable, use one clear motion idea at a time. Choose an appropriate start, settle, and ending; loop only when the deliverable calls for it. Interactive scenes need not autoplay or loop.
  7. For pre-rendering, time one final-quality frame and report the estimate when useful for planning; seek confirmation only when requested or the render cost/risk warrants it.
- **Verification:**
  - Side-by-side full-res check against reference photos: fix outline/proportions first, lighting second, materials third.
  - For web delivery: optimize `.glb` with `glTF-Transform` (`< 3MB`), verify static poster + `prefers-reduced-motion` freeze.

---

### Playbook 3: Exploded "How It Works" Showcase
- **Trigger:** Interactive or video hardware/architecture teardown where a device opens in space, demonstrates an internal mechanism, and reassembles.
- **Inputs:** Device name + at least 2–3 real reference sources (teardown photos, service diagram, CAD/part list). Never invent internal components; flag unknowns to the user.
- **Steps:**
  1. Write a structured part manifest (`Part Name | Material | Mount Axis | Role`) in `story.md`.
  2. Model/separate every part as an independent named object with its own material and pivot.
  3. Generate representative stills when useful for review or implementation.
  4. Request approval only when the user asks or production risk/cost warrants a checkpoint.
  5. For a rendered sequence, a four-part timeline can show the closed device, disassembly, working mechanism, and reassembly. Stagger only when it clarifies the sequence; looping is optional and only for deliverables that call for it.
  6. For interactive web experiences, expose keyboard-focusable `<button>` camera chapter pills + an **Explode / Assemble** toggle (`≥ 44×44px` hit targets); do not require an autoplaying, looping, or staggered animation.
- **Verification:**
  - For rendered/production deliverables, run **Playbook 6 (Independent Visual Critic)** without providing the part manifest: ask the critic to explain how the device works purely from the frames. If the explanation is wrong, fix the visual staging. For interactive delivery, use an equivalent comprehension check of the live experience instead.

---

### Playbook 4: Reference Rhythm & Curve Extraction
- **Trigger:** User supplies a reference video/clip whose *pacing, motion feel, or visual rhythm* they want to replicate with original content.
- **Inputs:** Reference clip + user's original topic/product/UI.
- **Hard Guardrail:** Extract **craft mechanics only** (timing, easing curves, framing ratios, luminance/color shares). Never copy characters, logos, copy, footage, or audio from the reference.
- **Steps:**
  1. Measure the reference clip programmatically (FFmpeg/OpenCV/Python or frame inspection) and output a structured metrics table:
     - Every cut and motion direction change (to the exact frame/timestamp).
     - Each primary move's travel distance, duration (`ms`), and inferred speed curve.
     - Hero subject viewport share (`%`), focal placement, and negative space ratio.
     - Top 5 color shares plus darkest/mid/brightest luminance tones.
     - Event cadence (seconds between visual changes and longest still hold).
  2. Summarize in `≤ 5` lines *why* the rhythm works.
  3. Map the user's original story onto the measured beat sheet (`story.md`); produce stills when useful for review or implementation.
  4. Request still approval only when the user asks or production risk/cost warrants a checkpoint.
  5. Build the original animation on a single clock (`seek(time)`), then run the **exact same measurement script** on the output and compare both tables side-by-side.
- **Verification:**
  - Fix the largest timing, framing, or tonal variance between reference table and output table before final export.

---

### Playbook 5: 3D Realism Rescue / Triage
- **Trigger:** An existing 3D web scene or render looks flat, synthetic, or "obviously 3D" and needs targeted improvement without starting over.
- **Inputs:** Current render/screenshot + 1 real-world photo or target film frame + scene source file.
- **Steps:**
  1. Place the current render and real reference **side-by-side at full resolution**. Measure darkest, middle, and brightest tones, shadow hue, edge sharpness, contrast, and surface uniformity.
  2. Diagnose defects strictly in **eye-detection priority order** (do not add new objects):
     1. **Light:** Is there one clear side key light with physical size, shadow tint, and AgX highlight roll-off?
     2. **Edges & Contact:** Are hard edges beveled? Are contact shadows (`n8ao` / ground AO) anchoring objects?
     3. **Surfaces:** Are materials too uniform, overly shiny, or showing repeating texture tiles?
     4. **Scale & Atmosphere:** Do depth cues, aerial haze/falloff, and far-element speeds match real scale?
     5. **Lens & Motion:** Are motion blur, depth of field, and camera damping physically plausible?
  3. Fix **Defect #1**, render 1 comparison frame (before vs. after), then **Defect #2**, then **Defect #3**.
  4. **STOP GATE:** Stop after the top 3 highest-leverage fixes and present side-by-side proof to the user before further tuning.
- **Verification:**
  - Run **Playbook 6 (Independent Visual Critic)** comparing the real reference and improved frame to confirm what still reveals 3D; that single top answer defines the next iteration if needed.

---

### Playbook 6: Independent Visual Critic Protocol *(QA Stage for Mode 3 & Mode 4)*
- **Trigger:** Use for key stills, costly renders, and final handoff when an image-based deliverable needs independent visual QA; use in Mode 3 when auditing rendered screens, 3D scenes, or motion frames. It is not required for ordinary UI or scroll work.
- **Execution Mode (Environment-Portable):**
  - *If your environment supports subagents or fresh threads with vision:* Pass **only** the rendered full-resolution stills/frames (and reference photo if applicable) to a **fresh reviewer with zero implementation history**.
  - *If running single-agent with vision:* Perform an explicit cold-read audit directly on the exported image files; never judge from memory or source code alone.
  - *If image inspection is unavailable (text-only environment):* Do not mark visual checks as `pass`; output this checklist for human/external review and record each visual item as **`blocked (image inspection unavailable)`**.
- **Audit Checklist (Inspect at Full Size; Record `pass` / `fail` / `not applicable` / `blocked` per item):**
  1. **Hero Clarity:** Does the focal subject read in `< 1s`? Are text/UI labels legible at mobile width?
  2. **Four Corners & Background:** Inspect all four corners, borders, floor contacts, and far background for clipping, floating shadows, tiling seams, or alignment breaks.
  3. **Realism / Craft Order:** Flag defects in order: `Lighting → Contact/Bevels → Surface Uniformity → Motion Jumps/Flicker`.
  4. **Blind Story Check:** State in 2 sentences what is happening purely from the frames. Any mismatch between intended `story.md` and perceived story is a visual bug to fix in the scene, not with extra text.
  5. **Accessibility & Fallback Check:** Confirm visual contrast (`4.5:1` / `3:1`), `≥ 44×44px` interactive overlays, no baked-in unclickable controls, and static poster parity for `prefers-reduced-motion`. *(Note: Screenshots cannot prove live keyboard focus order, focus traps, or screen-reader announcements; mark runtime-only a11y checks `blocked` unless tested in a live DOM/browser.)*

---

## 4. Curated Companion Skills & MCP Adoption Protocol

When a project needs deep library-specific expertise beyond this core skill, consult this goal-indexed companion directory:

| Project Need | External Skill / MCP Repo | Type | License |
| :--- | :--- | :--- | :--- |
| HTML/CSS/GSAP video-as-code pipeline | `heygen-com/hyperframes` | Tool + Skill | Apache-2.0 |
| Official GSAP timeline & ScrollTrigger mastery | `greensock/gsap-skills` | Skill Pack | MIT |
| Timing, easing & motion choreography rules | `LottieFiles/motion-design-skill` | Skill Pack | MIT |
| Official React video-as-code patterns | `remotion-dev/skills` | Skill Pack | Check repo |
| Crafted UI transitions & micro-interactions | `Jakubantalik/transitions.dev` | Skill Pack | Check repo |
| Rebuild & frame-compare reference animations | `NiazMorshed2007/reanimate` | Skill Pack | MIT |
| Three.js modern API & graphics pipeline | `CloudAI-X/threejs-skills`, `scottstts/Threejs-Awesome-Graphics-Agent-Skills` | Skill Packs | MIT |
| GLSL / WebGL shader authoring & debugging | `gokayfem/shader-skills` | Skill Pack | MIT |
| Headless Blender scripting & render pipelines | `EL4CTEO/blender-skills` | Skill Pack | MIT |
| Live interactive control of an open Blender instance | `ahujasid/mcp-for-blender` | MCP Server | GPL-3.0 |

### Safe External Skill / MCP Adoption Gate (Mandatory)
External skills and MCP servers execute with your environment's permissions. Never install them blindly:
1. **Clone to a temporary directory** first (never straight into an active skills folder).
2. **Read every `SKILL.md` / `README.md` and `LICENSE`** to inspect what shell commands, file writes, or network requests it instructs or performs.
3. **Present a concise summary** to the user (skill name, purpose, license, any command/network privileges) and **wait for explicit approval**.
4. **Copy only approved skills** into the workspace's active skills directory, keep the license file intact, and record the adoption in `DESIGN_PROFILE.md` / `sources.md`.
