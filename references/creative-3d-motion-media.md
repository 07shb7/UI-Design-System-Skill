# Creative 3D, Motion & Interactive Media Playbook

> **Read this when:** Building Tier 2–4 UI choreography, interactive 3D product/hero showcases, WebGL shaders, tactile web audio, or code-driven launch films (Mode 2 with rich motion or Mode 4). For step-by-step production workflows and QA gates, also load [motion-production-workflows.md](./motion-production-workflows.md).

---

## 1. Environment-Aware Tier 1–4 Selection Matrix

Always probe the workspace first and match the **task's tier** (`Tier 1–4`): keep plain CRUD/utility UI at **Tier 1** (zero bloat), and target **Tier 2–4** for showcases, landing pages, 3D animations, or launch media (never downgrade creative requests to flat wireframes). If a Tier 3/4 tool (such as **Blender** or **HyperFrames**) is missing locally, state clearly that this skill supports it, ask before installing, or step down cleanly by one tier. Lock the selected stack in `DESIGN_PROFILE.md` so motion libraries never conflict or bloat bundles.

| Tier | Use When | Required Environment | Primary Stack | Fallback if Unavailable | Reduced-Motion Fallback |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tier 1: Native UI Motion & Depth** *(Utility Default)* | Plain CRUD forms, tables, settings, dashboards, fast state transitions, or lightweight CSS depth | Browser CSS/JS only (zero deps) | CSS transitions, **CSS 3D** (`perspective`, `preserve-3d`), **CSS Scroll-Driven Animations**, **WAAPI** | Always available | Static or concise state change; essential content remains available |
| **Tier 2: Choreography & Physics** | Shared-element transitions, smooth scroll storytelling, Lottie/micro-interactions, complex timelines | Node / bundler or CDN | **Motion** (`motiondivision/motion`), **GSAP + ScrollTrigger**, **Lenis**, **Anime.js**, **dotLottie**, **transitions.dev** | Drop to Tier 1 WAAPI + CSS transitions | `MotionConfig reducedMotion="user"` or `gsap.matchMedia()` |
| **Tier 3: Real-Time 3D, Shaders & Vectors** | Interactive 3D product viewers, custom shaders, Gaussian splats, physics toys, state-machine vectors | WebGL/WebGPU browser + bundler | **Three.js** / **R3F + drei**, **glTF-Transform**, **pmndrs/postprocessing** + **n8ao**, **camera-controls**, **paper-design/shaders**, **lygia**, **spark**, **rapier**, **Spline**, **Rive**, **Theatre.js** | Pre-rendered WebP/AVIF sequence or high-res interactive DOM hotspots | Static high-res poster frame + keyboard-accessible DOM controls |
| **Tier 4: Cinema 3D & Code-Driven Video** | Photorealistic product reveals, exploded hardware films, deterministic UI launch films, cue-synced video chapters | Headless browser + FFmpeg (+ Blender + GPU for Cycles 3D) | **Blender** (Cycles + OIDN + AgX, Python scripting, `.glb` export, optional MCP `ahujasid/mcp-for-blender`) + **HyperFrames** / **Remotion** / **Motion Canvas** | Step down one tier to interactive Tier 3 WebGL (Three.js/R3F) or Tier 2 HTML launch demo; ask before installing missing tools | Static keyframe chapter gallery with full text & keyboard navigation |

---

## 2. Goal → Tool Decision Tables (Pick One per Job)

Use these lookup tables to make a single deterministic library choice without bloat:

### A. UI Motion & Choreography (Tier 2)
| Goal | Recommended Pick | Lighter Fallback | Notes |
| :--- | :--- | :--- | :--- |
| React springs, layout & shared-element motion | `motiondivision/motion` | CSS transitions + View Transitions API | Always wrap app in `<MotionConfig reducedMotion="user">` |
| Framework-agnostic timelines & scroll-linked scenes | `greensock/GSAP` (+ ScrollTrigger) | Native CSS scroll timelines or direct progress mapping | Preserve native scroll; clean up inside `gsap.matchMedia()` |
| Optional scroll feel for editorial pages | `darkroomengineering/lenis` | Native browser scrolling (preferred) | Never hijack wheel, touch, keyboard, or browser restoration; omit if it complicates access or reversibility |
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

Apply these rules when motion is relevant to the Tier 1–4 interface or media deliverable. They do not require motion in a static interface:

1. **Single-Focus Attention:** Keep at most one focal interaction moving at a time. Move a coherent group together only when it communicates one idea; stagger is optional.
2. **Asymmetric Easing:**
   - **Entering:** Decelerate into place (`--ease-decelerate`).
   - **Exiting:** Accelerate cleanly out of view (`--ease-accelerate`).
   - **State shifts:** Use a standard curve; spring motion is optional and should clarify the state rather than decorate it.
   - **No linear UI motion:** Reserve `linear` strictly for continuous scroll/video scrubbing, progress bars, or constant-velocity ambient loops.
3. **Project-Fit Timing:** Follow the project's motion profile when present. The values in [tokens-and-presets.md](./tokens-and-presets.md) are adaptable defaults only when no project values exist; tune durations and easing to the interaction, content, platform, and user preference. Stagger is optional; remove nonessential delays under reduced motion.
4. **Natural Pointer & Camera Motion (Launch Demos):**
   - Animate demo cursors or touch indicators along a gentle curve, pause briefly on target hover (`80–150ms`), then compress (`scale(0.97)`) on click/tap.
   - Move the camera closer to the active interaction rather than hard-cutting away from it.
   - Keep every word readable at mobile/phone scale before exporting.
5. **Deterministic Mapping When Needed:**
   - For scroll-linked scenes, derive output directly from current native scroll progress so the same position yields the same state in either direction. Use a pure `seek(time)` clock for rendered timelines or other work that requires frame reproducibility.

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
   - **Motion when useful:** For a rendered film or turntable, choose a deliberate start, settle, and ending; use a seamless loop only when the deliverable calls for one. Interactive scenes need not autoplay, loop, or begin in motion.
   - **Exploded "How It Works" geometry:** When applicable, separate parts along their real mount axes (outer shells first, fasteners/screws rotating as they exit). Keep exploded gaps tight: a compact stack feels precision-engineered, while a wide floating cloud looks broken.

---

## 5. Interactive Web Video & Blender Pipelines (Tier 4)

Combine **Blender** (Cycles/OIDN/AgX) with **HyperFrames**, **Remotion**, or **Motion Canvas** using one of three production architectures:

### Architecture A: Scroll-Linked 3D Product Storytelling
1. **Author the scene:** When rendered 3D is justified, animate camera/materials/lighting in Blender or a real-time scene. Export a sequence or suitable video only when the delivery requires it; otherwise prefer a lightweight live scene or static imagery.
2. **Keep content in the DOM:** Overlay semantic headlines, callouts, and controls in normal document flow and preserve contrast.
3. **Bind scroll without taking it over:** Map native scroll progress to the scene using CSS scroll timelines or a direct progress mapping (GSAP only if needed). Keep content meaningful without script/media and make reverse traversal deterministic.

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

- **Animation Performance:** Prefer `transform` and `opacity` for frequent motion. Avoid per-frame layout work and expensive repaints; choose properties according to the effect and verify on target devices.
- **Asset & Frame Budgets:**
  - Lazy-load WebGL canvases, `.glb` models, and non-hero videos via `IntersectionObserver`.
  - Provide a lightweight static `poster` image for every video and 3D canvas so LCP stays fast.
  - Pause off-screen `requestAnimationFrame` loops and WebGL renderers when scrolled out of view or when `document.hidden === true`.
- **Apple HIG Accessibility Parity (Non-Negotiable):**
  - Every interactive 3D hotspot or video cue MUST map to a real keyboard-focusable `<button>` with visible `:focus-visible` ring, `≥ 44×44px` hit target, and descriptive `aria-label`.
  - Under `@media (prefers-reduced-motion: reduce)`, remove nonessential movement, preserve the reader's current context, and expose a static or concise state alternative. Do not hijack scrolling. Keep essential content and controls available.
