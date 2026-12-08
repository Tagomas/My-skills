---
name: threejs-scene-engineering
description: Use when a web project needs a Three.js spatial scene plan or implementation, including scene graph and depth layers, camera movement, renderer lifecycle, resize handling, visibility-aware rendering, or adaptive device quality.
metadata:
  version: "0.1.0"
  status: "validated"
  source: "authored-in-Tagomas/My-skills"
  maintainer: "Tagomas"
  last_reviewed: "2026-12-08"
---

# Three.js Scene Engineering

## Purpose and boundaries

Own the engineering of a Three.js scene: scene graph, spatial camera, object depth and occlusion, renderer lifecycle, resize behavior, one render/update loop, visibility handling, and device-quality fallbacks.

This Skill does not choose the visual direction or painted composition. Defer visual decisions to **Art Direction** and domain-specific guidance such as **Chinese Ink Landscape Design**. It does not author custom GLSL/material effects (use **WebGL / GLSL Shader**), choreograph GSAP timelines (use **GSAP Cinematic Motion**), or decide the story beats driven by scroll (use **Scroll-driven Storytelling**).

A scene made from layered planes can be a valid 2.5D scene when it has explicit depth, perspective, occlusion, and camera motion. Do not describe it as full 3D geometry if it is not.

## Use when

Use this Skill when a request asks to:

- build or review a Three.js scene graph or a real spatial camera;
- translate a layered illustration into scene objects and camera-readable depth;
- coordinate rendering, time, resizing, scene visibility, and teardown;
- assess WebGL capability, mobile quality, or GPU rendering costs.

Do not select it for a static DOM-only page, a shader implementation by itself, a GSAP-only DOM animation, or narrative planning without a Three.js implementation. If the current project stack or target devices are unknown, ask or record them as open inputs before choosing APIs or dependencies.

## Inputs and outputs

### Required inputs

- Existing framework, Three.js version, module/bundler setup, and current renderer code (if any).
- Target browsers and device classes, intended canvas size, and whether a non-WebGL fallback is required.
- Scene brief, source asset dimensions/layers, camera path or interaction contract, and accessibility constraints.
- Performance target or test device; if absent, mark the performance budget as **Open**.

### Produce

A concise scene-engineering plan or review containing:

1. Runtime/version assumptions and verified documentation links.
2. Scene graph and named depth layers, with coordinate/projection choices.
3. Camera model, path or input contract, and evidence that the view changes through space rather than only scaling one image.
4. One owner for each animated property, plus an explicit camera/environment separation.
5. Frame/update, resize, visibility, teardown, reduced-motion, and context-loss approach.
6. Device-quality tiers, fallback behavior, measurement plan, risks, and unresolved decisions.
7. A test matrix that distinguishes code review, API documentation check, and actual browser/device evidence.

## Procedure

1. **Inspect before proposing.** Read the project entry points, dependencies, current Three.js version, renderer setup, and existing animation ownership. Do not add a second renderer, requestAnimationFrame loop, or animation library without a demonstrated need.
2. **Define the scene as spatial objects.** Name each group by role and depth. For an ink landscape, a starter inventory could be far-mountains, mist-bands, middle-shore, pavilion-and-bridge, lake, near-rocks, and foreground-bamboo. These are example layers, not mandatory scene content.
3. **Choose projection and depth intentionally.** For a cinematic push-in, determine whether PerspectiveCamera and world-space camera travel are needed; set plausible near/far bounds and keep depth relationships visible. Use orthographic projection only where the approved design benefits from it. For a 2.5D plane scene, give each plane real separated depth and validate its composition at all camera stops.
4. **Prove camera movement is spatial.** Move the camera through the scene or use a documented rig whose transforms are owned by one controller. Show parallax, changing occlusion, and newly revealed composition. A uniform scale of one full-screen image is not camera travel. If no geometry or asset layers can reveal new views, state that the scene must be re-authored or that the requested push-in is not supported by current assets.
5. **Separate animation ownership.** Keep camera controls (often scroll/timeline driven) separate from environmental simulation (wind, birds, mist, water). Assign one writer to each property. Use a handoff signal or normalized progress value between systems; never have GSAP and the ambient loop write the same camera/object transform. Define the interface explicitly: the scroll/motion layer supplies camera progress or pose, while the scene layer consumes it.
6. **Use one render/update lifecycle.** Maintain one renderer and one frame loop for the scene. Prefer the renderer's documented animation-loop API when compatible with the project version. Use seconds consistently inside simulation: either use Three.js Timer (its update input may be a millisecond timestamp while its delta/elapsed outputs are seconds) or convert a raw frame timestamp from milliseconds to seconds once at the application boundary. Keep deltaSeconds and elapsedSeconds explicit, and keep GSAP durations in seconds; hand off normalized progress or camera pose rather than mixing clocks. Clamp or reset unusually large deltas after inactivity. Keep deterministic inputs injectable when random events must be reviewed.
7. **Handle canvas and resource lifecycle.** Resize the renderer and camera projection when the drawing buffer size changes; cap device pixel ratio using a measured quality policy. On unmount, dispose resources that this scene owns (renderer, geometries, materials, textures, render targets, timers, listeners); do not dispose shared assets still in use elsewhere.
8. **Reduce unnecessary work.** Use IntersectionObserver (or an equivalent visibility signal) and document.hidden as lifecycle inputs: pause or reduce rendering when the scene is outside its chosen visibility threshold or the document is hidden, then restore without a large simulation jump. State the threshold and resume policy for the project rather than assuming one. With no continuous visual change, consider rendering on demand. Visibility must not become a second animation driver.
9. **Plan accessibility and fallback behavior.** Check prefers-reduced-motion before enabling camera travel or continuous environmental animation. Offer a stable still/low-motion view and retain keyboard/touch access to the site's content. If WebGL creation fails or the device cannot sustain the scene, show a coherent poster or CSS/image fallback.
10. **Budget by measured device.** Set a desktop and mobile quality tier for pixel ratio, shadows, post-processing, draw calls, and active effects. Ask for or agree on a target frame-time/FPS budget and representative device matrix; if missing, mark both Open and do not invent pass thresholds. Measure frame time/FPS and GPU pressure where supported; record browser, viewport, device class, scene complexity, sample duration, method, and unsupported metrics. GPU timer queries are optional and device/browser-dependent, so report unavailable when they cannot be used and do not infer GPU time from FPS alone.
11. **Validate the handoff.** Test initial state, camera forward/reverse, layer occlusion/parallax, resize/orientation, reduced-motion still state, offscreen pause/resume, WebGL initialization failure, context loss and recovery/fallback, and disposal/re-entry. Keep planned checks labeled Unverified until run in the actual project and browser/device.

## Technical requirements and evidence labels

Use these labels in the output:

- **Verified against docs** — the linked documentation states the API behavior; this does not claim it ran in this project.
- **Runtime verified** — the behavior was actually exercised; include Three.js version, browser/device, and test method.
- **Recommendation** — a reasoned architecture choice.
- **Unverified** — an assumption, planned check, or behavior not yet reproduced.

### Documentation-verified as of 2026-12-08

- The current Three.js WebGLRenderer documentation says the renderer uses WebGL 2; it also notes WebGL 1 is unsupported since r163. Confirm the installed release and target-browser support before choosing it.
- The PerspectiveCamera documentation describes perspective projection and requires updating its projection matrix after changing camera properties.
- The current Timer API provides one update() per simulation step and delta/elapsed values in seconds; connecting it to a document uses Page Visibility to avoid large inactive-tab deltas. The WebGLRenderer documentation advises using setAnimationLoop() for compatibility instead of a manually managed requestAnimationFrame() loop. The Three.js Clock page marks Clock deprecated since r183, so inspect the target Three.js version instead of copying older Clock examples.
- WebGLRenderer.info exposes renderer statistics such as draw calls and primitive counts, but these are not a complete GPU profiler or a substitute for device performance measurements.
- Dispose owned geometries, materials, and textures when no longer used; Three.js does not automatically release all GPU resources. Track shared resources so one scene does not dispose objects still used by another.

These are documentation checks, not runtime tests of any project.

## Technical limits

- Three.js does not automatically turn a flat image into a navigable world. The scene needs authored geometry, multiple registered image planes, depth data, or another representation that reveals changing views.
- Parallax from separated planes is 2.5D. It can look convincing for a constrained camera path, but exposes asset edges and cannot reveal arbitrary sides or hidden geometry.
- Transparent layered art can increase overdraw and sorting artifacts; depth alone does not guarantee correct blending. Validate the actual composition and material ordering.
- GPU cost depends on device, resolution, fill rate, effects, and browser. Renderer counters are useful diagnostics, not a standalone performance verdict.
- A 3D scene can add download, memory, battery, accessibility, and compatibility costs. Use it only when spatial depth contributes materially to the experience.

## Acceptance case

**Scenario:** A personal ink-landscape site asks for a camera push-in from distant mountains, past a pavilion and bridge, toward a lakeside path. The scene must keep mist and water active while the camera moves, support reverse scrolling, pause offscreen, respect reduced motion, and remain usable on mobile.

**Pass criteria:**

- The plan names multiple depth-separated scene groups and a camera with a real path through that space; it explicitly rejects scaling one full-screen image as equivalent.
- It demonstrates how parallax, occlusion changes, and newly revealed views will be checked.
- Camera and ambient motion have distinct owners; each animated transform/property has one writer.
- One render lifecycle and a single documented time basis are specified, including large-delta handling.
- Resize, resource ownership/disposal, context loss/fallback, offscreen/document-hidden behavior, reduced-motion, mobile quality/fallback, and browser/device measurements are covered; unknown performance thresholds remain Open rather than invented.
- Any API-specific claims are linked to official docs and are labeled documentation-verified; unrun runtime behavior remains Unverified.

## Validation record

A fresh-context baseline scenario first proposed spatial groups and a moving camera, but left the time boundary, visibility recovery, shared-resource ownership, and performance evidence criteria underspecified. After applying this guide to the same ink-garden push-in case, the plan named seven depth-separated groups, required a real camera path with parallax/occlusion/newly revealed views, kept camera and ambient property owners separate, specified a single renderer/update lifecycle and explicit time conversion, and included resize, shared-resource cleanup, offscreen/hidden pause, reduced-motion, context-loss fallback/recovery, mobile tiers, and browser/device checks. Missing target devices, performance thresholds, and actual runtime evidence stayed Open/Unverified.

**Result:** Pass for a guided architecture-planning/review case. This does not validate a Three.js implementation, API compatibility with an unspecified project version, browser behavior, or measured GPU/FPS performance.

## Relationships and handoffs

- **Art Direction** is the single visual decision authority; **Chinese Ink Landscape Design** defines ink-specific visual layers and paper/ink qualities.
- **Visual Asset Pipeline** prepares registered layer exports, dimensions, alpha, crops, naming, and provenance. Report missing or misaligned assets instead of hiding gaps with camera effects.
- **WebGL / GLSL Shader** owns custom shader code and shader-specific GPU effects. Agree on material inputs and performance budgets with this Skill.
- **GSAP Cinematic Motion** owns GSAP timelines and camera motion execution; receive a camera/progress handoff and keep ambient simulation under a separate owner.
- **Scroll-driven Storytelling** chooses narrative stages and scroll-to-stage mapping, not the Three.js camera implementation.
- Existing **GSAP Core**, **Emil animation-performance**, and **Emil review-animations** guides may be consulted for their narrow topics. They do not replace scene, camera, or lifecycle engineering.

## Dependencies, origin, and maintenance

- **Packages:** Three.js is external to this Skill and must already be part of the target project or approved separately. This Skill installs no packages.
- **External tools:** a real browser and representative desktop/mobile devices are needed for runtime and performance validation; not included.
- **Scripts/assets/network:** none included or required by this document.
- **Origin and license:** Original guidance authored for Tagomas/My-skills; no upstream prose or code copied. The repository has no declared license for this file; no reuse license is granted by this file.
- **Official sources reviewed 2026-12-08:** [Three.js WebGLRenderer](https://threejs.org/docs/pages/WebGLRenderer.html), [PerspectiveCamera](https://threejs.org/docs/pages/PerspectiveCamera.html), [Timer](https://threejs.org/docs/pages/Timer.html), [Object3D](https://threejs.org/docs/pages/Object3D.html), [Three.js Cleanup Manual](https://threejs.org/manual/pages/cleanup.html), [Clock](https://threejs.org/docs/pages/Clock.html), [MDN Page Visibility API](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API), [MDN WebGL context loss event](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/webglcontextlost_event).
- **Version:** 0.1.0. **Status:** validated for guided planning/review only; no project runtime or device performance test was run. **Maintainer:** Tagomas.
