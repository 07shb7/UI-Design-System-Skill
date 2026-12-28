# Composable Design Guides & Cinematic Scroll Interfaces

> **Read this when:** Scroll position intentionally reveals, explains, compares, or transforms content as a guided narrative or data story. Ordinary page scrolling alone does not trigger this guide. Combine it with the applicable configure, build, motion/3D, and audit guidance; modes are complementary, not exclusive or sequential.

## 1. Decide Whether Scroll Is the Story

Use scroll-linked scenes only when the reader's movement through the document helps explain a sequence, relationship, or change. Keep conventional content in normal document flow. Prefer native scrolling and CSS scroll timelines when supported; use a small JS progress mapping when browser coverage or scene logic requires it. Do not add smooth-scroll hijacking, mandatory pinned sections, forced snap, autoplay audio, or scroll interception. Preserve browser history, URL fragments, keyboard scrolling, touch gestures, and expected restoration.

One focal interaction at most should move at a time. Motion must explain the content: expose a relationship, show a transition, or locate the reader. Do not animate merely to make a page feel active. Tilt, glass, spring physics, parallax, and stagger are optional and should be omitted unless they clarify the subject.

## 2. Storyboard the Reading Experience

For each scene, write a compact storyboard with these fields:

| Field | Record |
| :--- | :--- |
| Scene / purpose | The content and the one thing the reader should understand |
| Entry / change | What becomes visible or changes as progress advances |
| Hold / settle | A readable stable state and how it resolves before handoff |
| Handoff | What the next scene inherits, and the next question it answers |
| Reversal | What the reader sees when scrolling back through the same interval |
| Static baseline | Equivalent content and order when animation is absent |
| Data state | Source, units, transformation, and timestamp/version when applicable |

Story order should describe `understanding → change → handoff`, not just an animation timeline. Use one scene to set context, establish the initial state, show a meaningful change, and hand off its consequence. Keep labels, legends, controls, and essential explanatory copy stable; update values without moving the reading target unexpectedly. Prefer a concise scene sequence over a long pinned experience.

A storyboard is a working map, not an approval ritual. Request key-still approval only for a deliverable with meaningful production cost, high visual risk, or an explicit user review gate. For ordinary web scenes, implement and verify directly.

## 3. Reversible Scroll State

Model animated scene output as a function of normalized progress, not accumulated scroll events. The same scroll position must produce the same visual state whether approached forward, backward, by a fast fling, via a fragment, or by restoration. Use native scroll position as the source of truth; do not replace wheel/touch/keyboard behavior.

- Define scene boundaries from the actual layout and viewport. Derive progress from the scene's observed start and end, clamp it, and handle zero/short ranges safely.
- Make partial entry and exit coherent. Do not require a specific scroll velocity or a one-way trigger to reveal essential content.
- Test forward and reverse traversal, mid-scene entry, a quick direction reversal, and settling after motion. State should remain deterministic and never accumulate transforms or event side effects.
- Keep content and controls available if the animation API, JavaScript, GPU, or media fails. Use an in-flow static baseline; progressive enhancement may add visual transitions.
- Avoid layout changes that shift the scroll position during a scene. Reserve media dimensions and keep fonts/controls stable through loading and state changes.
- Restore the reader to the same meaningful content after reload, browser back/forward, or a fragment jump. Do not force the opening scene or reset scroll without an explicit user action.

Use `seek(progress)` or equivalent only where direct mapping helps reproducibility. A native CSS scroll timeline can be sufficient. If a JS timeline is necessary, synchronize from current scroll state and honor visibility/lifecycle changes rather than maintaining a separate clock.

## 4. Data Narratives: One State, Multiple Views

Bind the chart, dial, map, annotation, and displayed numbers to the same real, named data state. Do not independently animate labels and graphics toward separately authored values. Document the source, unit, scale/domain, rounding, missing-data behavior, and whether values are live, sampled, or illustrative. Never present invented values as observed data.

Keep a semantic text summary and accessible table or equivalent when graphical values matter. Use text labels or patterns in addition to color. Provide a stable legend and controls; announce only meaningful user-triggered updates rather than every scroll frame. For reduced motion or no script, show a representative static state and the complete essential explanation.

## 5. Portable Build and QA Contract

Before implementation, check capabilities and permission. Do not install tools without approval. In a text-only/read-only environment, deliver the storyboard, data contract, implementation blueprint, and exact handoff checks; mark unrun checks `blocked` instead of claiming success. Use the smallest available stack that meets the goal.

Record checks relevant to the actual deliverable:

| Check | Evidence to record |
| :--- | :--- |
| Static baseline | Content order, meaning, and controls remain usable without motion or JavaScript |
| Intermediate progress | Readable state at intermediate positions, not only endpoints |
| Direction and settle | Forward, reverse, quick reversal, and settled state agree at the same progress |
| Viewport | Short viewport plus widths immediately below and above each breakpoint actually used |
| Input | Keyboard and touch scrolling retain native behavior; controls remain operable |
| Restoration | Fragment, reload, and back/forward return to the expected scene without a forced reset |
| Reduced motion | No essential information depends on movement; static/instant alternative is clear |
| Layout stability | No content jump, overflow, clipped copy, or obscured controls during loading or scene changes |
| Data consistency | Graphic and numeric representations derive from the same source state and agree |

Report `pass`, `fail`, `not applicable`, or `blocked` per relevant check and name the evidence. A screenshot cannot prove keyboard behavior, restoration, or assistive-technology announcements. Do not apply video render budgets, frame-by-frame flicker gates, or film-specific gates to an ordinary scroll interface; use those only for deliverables that actually render video or frame sequences.
