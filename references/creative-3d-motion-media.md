# Creative 3D, Motion & Interactive Video Playbook

Use this reference when designing expressive, flagship web experiences that combine disciplined spacing and Apple HIG accessibility with rich 3D depth, physics-driven motion, and interactive video.

---

## 1. Tiered 3D & Motion Library Selection Matrix

Pick the **lightest tier** that achieves the creative goal. Lock the chosen stack in `DESIGN_PROFILE.md` so animation libraries do not clash or bloat the bundle.

| Tier | Best For | Recommended Libraries | Bundle / Perf Profile | Reduced-Motion Fallback |
| :--- | :--- | :--- | :--- | :--- |
| **Tier 1: Native UI Depth** *(Default)* | Tactile cards, 3D cover decks, frosted glass, sliding pills, scroll reveals | **CSS 3D** (`perspective`, `preserve-3d`, `rotateX/Y`, `translateZ`), **CSS Scroll-Driven Animations**, **Web Animations API (WAAPI)** | Zero external JS dependencies; 60fps GPU-composited | Disable 3D tilt/parallax; keep `≤ 150ms` opacity fade |
| **Tier 2: Choreography & Spring Physics** | Shared-element page transitions, complex timelines, scroll-pinned storytelling | **Motion** (`motion` / Framer Motion) for React; **GSAP + ScrollTrigger** for framework-agnostic choreography and scrub timelines | Low to medium; tree-shakeable | Set `MotionConfig reducedMotion="user"` or `gsap.matchMedia()` |
| **Tier 3: Interactive State Machines & Real-Time 3D** | Interactive 3D product viewers, custom shaders, interactive vector characters, camera orbits | **Three.js** (vanilla WebGL/WebGPU), **React Three Fiber + `@react-three/drei`** (React), **Spline** (designer-authored 3D), **Rive** (interactive state-machine vectors), **Theatre.js** (keyframe sequencer) | Medium to heavy; lazy-load & Draco/KTX2 compress | Render high-res static poster/still frame with interactive DOM controls |
| **Tier 4: Cinema-Grade 3D & Interactive Web Video** | Photorealistic lighting/simulations, scroll-scrubbed product reveals, interactive video chapters, programmatic trailers | **Blender** (3D modeling, Cycles/Eevee lighting, camera paths) + **HyperFrames** (`heygen-com/hyperframes`, HTML/CSS/GSAP video-as-code) | High visual fidelity with zero client-side GPU bottleneck when pre-rendered | Show static keyframe chapter gallery with full text & keyboard navigation |

---

## 2. Blender + HyperFrames Interactive Web Video Pipelines

**Blender** delivers studio-grade 3D geometry, physically based lighting, and camera animation. **HyperFrames** turns standard HTML, CSS, JavaScript, and GSAP timelines (`data-start`, `data-duration`) into deterministic, frame-accurate video via headless browser stepping and FFmpeg (`npx hyperframes preview`, `check`, `render`).

Combine them using one of three production architectures:

### Architecture A: Scroll-Scrubbed 3D Product Storytelling (Apple Product Page Pattern)
Best for photorealistic hardware reveals, exploded diagrams, and editorial hero storytelling with silky 60fps playback on every device.

1. **Author 3D Motion in Blender:** Animate camera orbits, materials, and lighting (Cycles or Eevee). Export either:
   - A numbered **WebP / AVIF image sequence** (best for instant reverse/forward canvas scrubbing), or
   - A **transparent WebM (VP9/AV1 alpha)** / **all-intra MP4** (encode with dense keyframes, e.g., `ffmpeg -g 1 -movflags +faststart`, so seeking never stalls).
2. **Composite & Validate in HyperFrames (Optional Video Layer):** Layer responsive typography, data callouts, and brand transitions over the Blender pass using HTML/CSS/GSAP, verify WCAG contrast with `npx hyperframes check`, and render the deterministic master or frame sequence.
3. **Bind Scrubbing on the Website:** Draw frames onto a `<canvas>` (or drive `video.currentTime`) via **GSAP ScrollTrigger** (`scrub: true`) or pointer drag, syncing DOM headlines and interactive buttons to exact scroll progress thresholds.

### Architecture B: Cue-Synced Interactive & Branching Video
Best for interactive product tours, shoppable stories, choose-your-path tutorials, and annotated documentaries.

1. **Separate Visuals from Interactive UI:** Render the cinematic 3D base video in **Blender** (optionally composited with title cards and motion graphics in **HyperFrames**). Never bake clickable buttons into the video pixels.
2. **Sync Accessible DOM Overlays to Cue Points:** Store cue timestamps (`start`, `end`, `x%`, `y%`, `action`) matching your HyperFrames `data-start` / `data-duration` markers. Listen to `timeupdate` / `requestVideoFrameCallback` to mount real HTML `<button>` hotspots, tooltips, and chapter drawers directly over the `<video>` element.
3. **Interactive Branching & Chapters:** Clicking a hotspot or chapter button seeks cleanly (`video.currentTime = targetSec`), swaps to a branched clip, or opens a detail panel while keeping full keyboard navigation, `44x44px` hit targets, and screen-reader labels.

### Architecture C: Dual-Output Shared Composition (Live Interactive 3D + Exportable Video)
Best when you want both a live interactive 3D widget on your site and deterministic 4K marketing trailers from a single codebase.

1. **Export Real-Time Assets from Blender:** Export scenes as `.glb` / `.gltf` with **Draco geometry compression** and **KTX2 / WebP textures** (keep hero scenes under `3MB` and `≤ 50k` triangles where possible).
2. **Drive Camera & UI with Three.js + GSAP:** Mount the Blender `.glb` in **Three.js** (or **React Three Fiber**) and animate camera keyframes + HTML overlays using a single GSAP timeline.
3. **Ship Two Targets from One Source:**
   - **Website:** Users orbit, click 3D raycast hotspots, or scrub the GSAP timeline interactively.
   - **Video:** Run `npx hyperframes render --output launch.mp4` on the same HTML/GSAP/Three.js scene to export a deterministic, frame-accurate video with zero duplicate editing.

---

## 3. Proven Interactive UI Patterns (Tier 1 to Tier 4)

- **3D Raycasted Beacons + Keyboard Camera Presets:** Pair direct WebGL drag-to-orbit and raycasted 3D hotspots with an accessible row of keyboard-focusable `<button>` camera/chapter pills (`01`, `02`, `03`) and an interactive **Explode / Assemble layers** toggle so spatial 3D inspection works equally well with mouse, touch, or keyboard.
- **Scroll-Progress Spine & Drawer Reading Meter:** Anchor a thin (`4px` / `--space-1`) GPU-composited progress bar at the top of the viewport or article reader drawer to give quiet spatial orientation without cluttering chrome.
- **User-Initiated Web Audio & Live FFT Visualization:** For media, studio, or editorial audio experiences, initialize Web Audio (`AudioContext` + `AnalyserNode`) strictly on an explicit user click (never on page load), render live frequency bars in a floating frosted-glass dock, and always expose explicit **Play/Pause**, **Mute/Unmute**, **Skip**, **Speed**, and **Scrubber** controls.

---

## 4. Creative Motion & Performance Guardrails

- **GPU-Composited Properties Only:** Animate `transform`, `opacity`, and `clip-path` (avoid animating `width`, `height`, `top`, `left`, or `box-shadow` on every frame).
- **Asset & Frame Budgets:**
  - Lazy-load WebGL canvases, `.glb` models, and non-hero video assets using `IntersectionObserver`.
  - Provide a lightweight `poster` image for every video and 3D canvas so Largest Contentful Paint (LCP) stays fast.
  - Pause off-screen `requestAnimationFrame` loops and WebGL renderers automatically when scrolled out of view or when `document.hidden` is true.
- **Apple HIG Accessibility Parity (Non-Negotiable):**
  - Every interactive 3D hotspot or video cue MUST have a real keyboard-focusable `<button>` with visible `:focus-visible` outline, `≥ 44×44px` hit target, and descriptive `aria-label`.
  - Under `@media (prefers-reduced-motion: reduce)`, freeze scroll-scrubbed videos on their keyframe poster, disable 3D tilt/auto-orbit, and present chapter controls as instant static swaps.
  - Never auto-play audio; provide explicit play/pause, mute, captions/transcripts, and timeline scrubber controls.
