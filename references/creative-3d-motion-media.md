# Creative 3D, Motion & Interactive Media Playbook

> **Read this when:** Building Tier 2–4 UI choreography, interactive 3D product/hero showcases, WebGL shaders, tactile web audio, or code-driven launch films (Mode 2 with rich motion or Mode 4). For step-by-step production workflows and QA gates, also load [motion-production-workflows.md](./motion-production-workflows.md).

---

## 1. Environment-Aware Tier 1–4 Selection Matrix

Always probe the workspace first and pick the **lightest tier** supported by the current environment that achieves the creative goal. Lock the selected stack in `DESIGN_PROFILE.md` so motion libraries never conflict or bloat bundles.

| Tier | Use When | Required Environment | Primary Stack | Fallback if Unavailable | Reduced-Motion Fallback |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tier 1: Native UI Depth** *(Default)* | Tactile cards, 3D cover decks, frosted glass, sliding pills, scroll reveals | Browser CSS/JS only (zero deps) | **CSS 3D** (`perspective`, `preserve-3d`), **CSS Scroll-Driven Animations**, **WAAPI** | Always available | Disable 3D tilt/parallax; `≤ 150ms` opacity fade |
| **Tier 2: Choreography & Physics** | Shared-element transitions, smooth scroll storytelling, Lottie/micro-interactions, complex timelines | Node / bundler or CDN | **Motion** (`motiondivision/motion`), **GSAP + ScrollTrigger**, **Lenis**, **Anime.js**, **dotLottie**, **transitions.dev** | Drop to Tier 1 WAAPI + CSS transitions | `MotionConfig reducedMotion="user"` or `gsap.matchMedia()` |
| **Tier 3: Real-Time 3D, Shaders & Vectors** | Interactive 3D product viewers, custom shaders, Gaussian splats, physics toys, state-machine vectors | WebGL/WebGPU browser + bundler | **Three.js** / **R3F + drei**, **glTF-Transform**, **pmndrs/postprocessing** + **n8ao**, **camera-controls**, **paper-design/shaders**, **lygia**, **spark**, **rapier**, **Spline**, **Rive**, **Theatre.js** | Pre-rendered WebP/AVIF sequence or high-res interactive DOM hotspots | Static high-res poster frame + keyboard-accessible DOM controls |
| **Tier 4: Cinema 3D & Code-Driven Video** | Photorealistic product reveals, exploded hardware films, deterministic UI launch films, cue-synced video chapters | Headless browser + FFmpeg (+ Blender + GPU for Cycles 3D) | **Blender** (Cycles/OIDN/AgX + optional Blender MCP) + **HyperFrames** / **Remotion** / **Motion Canvas** | Render interactive Tier 3 WebGL scene or Tier 2 HTML launch demo | Static keyframe chapter gallery with full text & keyboard navigation |

---

## 2. Goal → Tool Decision Tables (Pick One per Job)

Use these lookup tables to make a single deterministic library choice without bloat:

### A. UI Motion & Choreography (Tier 2)
| Goal | Recommended Pick | Lighter Fallback | Notes |
| :--- | :--- | :--- | :--- |
| React springs, layout & shared-element motion | `motiondivision/motion` | CSS transitions + View Transitions API | Always wrap app in `<MotionConfig reducedMotion="user">` |
| Framework-agnostic timelines & scroll scrubbing | `greensock/GSAP` (+ ScrollTrigger) | CSS Scroll-Driven Animations | Clean up inside `gsap.matchMedia()` |
| Silky inertial smooth scrolling for editorial pages | `darkroomengineering/lenis` | Native CSS smooth scroll | Disable under `prefers-reduced-motion: reduce`; never hijack native keyboard/a11y scroll |
| Lightweight staggered JS choreography | `juliangarnier/anime` | WAAPI | Great when React/GSAP isn't needed |
| Crafted UI micro-transitions & easing presets | `Jakubantalik/transitions.dev`, `gre/bezier-easing` | Design-system CSS easing tokens | Use exact cubic-bezier curves instead of hand-tuned approximations |
| Lightweight vector micro-animations / state machines | `LottieFiles/dotlottie-web` (playback) or `rive-app/rive-wasm` (interactive states) | Inline animated SVG | Prefer Rive for interactive state machines; dotLottie for compact After Effects exports |

### B. Real-Time 3D, Shaders & Physics (Tier 3)
| Goal | Recommended Pick | Lighter Fallback | Notes |
| :--- | :--- | :--- | :--- |
| Core browser 3D scene | `mrdoob/three.js` or `pmndrs/react-three-fiber` + `pmndrs/drei` | CSS 3D cards | Lazy-load via `IntersectionObserver`; pause off-screen rAF loops |
| Compress & optimize `.glb`/`.gltf` assets | `donmccurdy/glTF-Transform` | Blender glTF Draco export | Target `< 3MB` hero models and `≤ 50k` triangles with Draco + KTX2/WebP textures |
| Contact shadows & cinematic post-processing | `N8python/n8ao` (soft contact AO) + `pmndrs/postprocessing` | Baked ambient occlusion texture | Contact shadows eliminate the "floating 3D object" look immediately |
| Smooth damped camera orbit & focus presets | `yomotsu/camera-controls` | Three.js `OrbitControls` | Always pair with accessible keyboard `<button>` camera presets |
| Animated shader backgrounds & GLSL building blocks | `paper-design/shaders` (ready backgrounds) / `patriciogonzalezvivo/lygia` (GLSL library) | CSS radial/conic mesh gradients | Cap DPR (`Math.min(devicePixelRatio, 2)`) to protect mobile battery |
| Photorealistic real-time product path tracing | `gkjohnson/three-gpu-pathtracer` | Baked studio HDRI + PMREM | Best for interactive studio hardware configurators |
| Scanned real-world spaces (3D Gaussian Splats) | `sparkjsdev/spark` (Three.js splats) + `playcanvas/supersplat` (cleanup) | Photogrammetry `.glb` or video orbit | Gate behind visibility + static poster for LCP |
| Browser rigid-body / cloth / interactive physics | `dimforge/rapier` (WASM) | Spring physics (`motion`) | Keep simulation steps deterministic (`fixed timestep`) |
| Keyframe timeline over live Three.js/DOM | `theatre-js/theatre` | GSAP timeline | Ideal when designer-tuned curves drive camera + UI together |

### C. Code-Driven Video & Cinema 3D (Tier 4)
| Goal | Recommended Pick | Why |
| :--- | :--- | :--- |
| HTML/CSS/JS/GSAP scenes rendered to frame-accurate MP4 | `heygen-com/hyperframes` | Native HTML/CSS/GSAP (`data-start`, `data-duration`) + built-in `check` & headless FFmpeg render |
| Launch films built directly from React UI components | `remotion-dev/remotion` | Reuses live React components and design tokens with frame-exact `useCurrentFrame()` clock |
| Programmatic technical explainers & architecture diagrams | `motion-canvas/motion-canvas` | Generator-based procedural choreography ideal for step-by-step diagrams |
| Studio-grade 3D modeling, lighting & path-traced renders | `blender/blender` (Cycles + OIDN + AgX) + optional `ahujasid/mcp-for-blender` | Physical light, real motion blur, and scriptable Python reproducibility; source scans via `Poly-Haven/Public-API` |

### D. Tactile Web Audio & Sound (Optional)
| Goal | Recommended Pick | Fallback |
| :--- | :--- | :--- |
| Procedural/adaptive UI synths & layered audio | `Tonejs/Tone.js` | Native `AudioContext` |
| Ultra-lightweight tactile micro-clicks & UI hits | `chr15m/jsfxr` | Short pre-rendered WebM/MP3 sprites |
| Interactive audio waveform player & scrubber | `katspaugh/wavesurfer.js` | Native `<audio>` + custom accessible range slider |

---

## 3. Interface Motion Choreography Rules

Apply these concrete rules to every Tier 1–4 interface animation and UI launch film:

1. **Single-Focus Attention:** Move one primary focal element at a time. When multiple elements must appear together, group them with tight directional staggers (`30–60ms`) rather than independent competing motions.
2. **Asymmetric Easing:**
   - **Entering:** Decelerate into place (`--ease-decelerate`).
   - **Exiting:** Accelerate cleanly out of view (`--ease-accelerate`).
   - **State shifts:** Smooth standard curve (`--ease-standard`) or controlled spring (`--ease-spring`).
   - **No linear UI motion:** Reserve `linear` strictly for continuous scroll/video scrubbing, progress bars, or constant-velocity ambient loops.
3. **Timing Bounds (Authoritative Table in [tokens-and-presets.md](./tokens-and-presets.md)):**
   - Micro press/icon feedback: `100ms` (`--duration-micro`).
   - Small UI elements (tooltips, popovers, buttons, list items): `150–250ms` (`--duration-fast` `180ms`).
   - Compound controls, tab/pill glides & modal exits: `250–320ms` (`--duration-moderate` `280ms`).
   - Whole-screen, modal, or launch-film entrances: `400–600ms` (`--duration-expressive` `480ms` / `--duration-screen` `500ms`).
   - Neighbor/sibling staggers: `30–60ms` (`--stagger-tight` `30ms` / `--stagger-base` `50ms`). Always zero out stagger delays in both CSS and JS timelines (GSAP/Motion/WAAPI) when `prefers-reduced-motion: reduce` is active.
4. **Natural Pointer & Camera Motion (Launch Demos):**
   - Animate demo cursors or touch indicators along a gentle curve, pause briefly on target hover (`80–150ms`), then compress (`scale(0.97)`) on click/tap.
   - Move the camera closer to the active interaction rather than hard-cutting away from it.
   - Keep every word readable at mobile/phone scale before exporting.
5. **Deterministic Single-Clock Architecture:**
   - Write all choreographed timelines as pure functions of elapsed time (`seek(time)`) driven by one clock/file. Any frame `t` must render identically in live scrubbing, screenshot capture, and headless video export.

---

## 4. 3D Visual Realism & Studio Product Craft

Prevent "flat plastic 3D" in Three.js, R3F, Spline, and Blender scenes by enforcing these rules in priority order:

1. **Light Before Detail (Highest Visual Impact):**
   - Never rely on a flat camera-mounted light. Use **one primary key light from the side** (soft studio box or low warm sun ~`10°` above horizon) + a **subtle rim/edge light** + a **reflection card/cool sky fill** so metals and curves read clearly.
   - Use physical light proportions (`0.53°` angular sun size for outdoor scenes so contact shadows stay crisp near the base and soften with distance).
   - Enable **AgX** filmic tone mapping (`THREE.AgXToneMapping` in Three.js / AgX View Transform in Blender) so specular highlights roll off smoothly instead of clipping to harsh white.
   - Anchor every object to its ground plane with **contact shadows** (`N8python/n8ao`, `<ContactShadows />` in drei, or physical Cycles bounce).
2. **Geometry & Physical Materials:**
   - **Micro-bevel every hard edge:** Nothing in the physical world has a razor-sharp `0px` edge; bevels catch light and sell realism immediately.
   - **Material directionality & micro-wear:** Brushed metal needs anisotropic direction; plastics need subtle micro-roughness grain; glass needs physical thickness/IOR. Place micro-wear or smudges only at real contact points (handles, seams, edges), never uniform procedural dirt.
   - **Real data over invented shapes:** Prefer real PBR scans/HDRIs (Poly Haven, ambientCG) and break visible texture tiling by mixing 2–3 rotated texture scales. Log every third-party asset and its license in `sources.md`.
3. **Product & Exploded-View Motion Rules:**
   - **One motion idea per shot:** Move the light *or* open the hardware *or* perform one calm camera orbit, never all three simultaneously.
   - **Move from frame 0:** Start already in gentle motion, decelerate into the hero angle, hold for `~0.5s`, and seamlessly loop last frame back to first where appropriate.
   - **Exploded "How It Works" geometry:** Separate parts strictly along their real mount axes (outer shells first, fasteners/screws rotating as they exit). Keep exploded gaps tight: a compact stack feels precision-engineered, while a wide floating cloud looks broken.

---

## 5. Interactive Web Video & Blender Pipelines (Tier 4)

Combine **Blender** (Cycles/OIDN/AgX) with **HyperFrames**, **Remotion**, or **Motion Canvas** using one of three production architectures:

### Architecture A: Scroll-Scrubbed 3D Product Storytelling (Apple Product Page Pattern)
1. **Author & Render 3D Motion:** Animate camera/materials/lighting in Blender (Cycles with real `180°` shutter motion blur and Open Image Denoise using **albedo + normal passes** so fine textures don't smear). Export either a numbered **WebP/AVIF sequence** (instant forward/reverse canvas scrubbing) or dense-keyframe **alpha WebM / all-intra MP4** (`ffmpeg -g 1 -movflags +faststart`).
2. **Composite UI Layer (Optional):** Overlay typography, callouts, and brand transitions in HyperFrames/Remotion and verify contrast.
3. **Bind Scrubbing on the Web:** Draw frames onto `<canvas>` (or scrub `video.currentTime`) via **GSAP ScrollTrigger** (`scrub: true`) or pointer drag, syncing accessible DOM headlines and CTA buttons to scroll progress thresholds.

### Architecture B: Cue-Synced Interactive & Branching Video
1. **Separate Pixels from Interactive Controls:** Never bake clickable buttons into video pixels.
2. **Sync Accessible DOM Overlays to Cue Points:** Store cue timestamps (`start`, `end`, `x%`, `y%`, `action`) matching your video-as-code markers. Mount real HTML `<button>` hotspots, tooltips, and chapter drawers via `timeupdate` / `requestVideoFrameCallback`.
3. **Interactive Branching & Chapters:** Clicking hotspots or chapter pills seeks cleanly (`video.currentTime = targetSec`) or swaps clips with full keyboard access, `≥ 44×44px` hit targets, and screen-reader labels.

### Architecture C: Dual-Output Shared Composition (Live 3D + Exportable Video)
1. **Optimize Real-Time Assets:** Export Blender scenes as `.glb` compressed via **`glTF-Transform`** (Draco + KTX2/WebP, `< 3MB` hero target).
2. **Single-Clock Timeline:** Mount in **Three.js / R3F** and drive camera keyframes + HTML overlays from a single deterministic `seek(time)` clock (GSAP / Theatre.js).
3. **Ship Both Targets:** Interactive web orbit/hotspots + deterministic headless MP4 render (HyperFrames / Remotion / Playwright + FFmpeg) from one codebase.

---

## 6. Proven Interactive Patterns & Tactile Sound Craft

- **3D Raycasted Beacons + Keyboard Camera Presets:** Pair direct WebGL drag-to-orbit and raycasted 3D hotspots with a keyboard-focusable row of `<button>` chapter/camera pills (`01`, `02`, `03`) and an **Explode / Assemble** toggle so mouse, touch, and keyboard users have equal control.
- **Scroll-Progress Spine & Reading Meter:** Anchor a `4px` (`--space-1`) GPU-composited progress bar (`transform: scaleX(...)`) at the viewport or reader drawer top for quiet spatial orientation.
- **User-Initiated Web Audio & Launch-Film Sound Craft:**
  - Initialize Web Audio (`AudioContext`, `Tone.js`, `jsfxr`) **strictly on an explicit user click/tap**; never auto-play audio on page load.
  - Always expose **Play/Pause**, **Mute/Unmute**, **Scrubber**, and **Captions/Transcript** controls.
  - For launch films or studio demos: build 3-layer impacts (transient contact + tonal body + short room tail), maintain a subtle continuous room/ambient bed underneath, drop ambient volume ~`1s` before the hero reveal, cap peaks under `-1 dB`, roll off inaudible sub-bass for phone speakers, and verify loudness shifts align with key visual events.

---

## 7. Performance & Apple HIG Accessibility Guardrails

- **GPU-Composited Properties Only:** Animate `transform`, `opacity`, and `clip-path`. Avoid per-frame layout-thrashing animations (`width`, `height`, `top`, `left`, heavy `box-shadow` repaints).
- **Asset & Frame Budgets:**
  - Lazy-load WebGL canvases, `.glb` models, and non-hero videos via `IntersectionObserver`.
  - Provide a lightweight static `poster` image for every video and 3D canvas so LCP stays fast.
  - Pause off-screen `requestAnimationFrame` loops and WebGL renderers when scrolled out of view or when `document.hidden === true`.
- **Apple HIG Accessibility Parity (Non-Negotiable):**
  - Every interactive 3D hotspot or video cue MUST map to a real keyboard-focusable `<button>` with visible `:focus-visible` ring, `≥ 44×44px` hit target, and descriptive `aria-label`.
  - Under `@media (prefers-reduced-motion: reduce)`, freeze scroll-scrubbed videos on their keyframe poster, disable 3D tilt/auto-orbit/smooth-scroll hijacking, reset CSS and JS stagger delays to `0ms`, and convert chapter transitions into instant or `≤ 150ms` opacity swaps.
