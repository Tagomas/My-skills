---
name: gsap-cinematic-motion
description: Use when a website needs GSAP timelines for cinematic camera or scene motion, scroll-scrubbed sequences, reversible narrative transitions, or coordinated interaction and motion cleanup.
metadata:
  version: "0.1.0"
  status: "validated"
  source: "authored-in-Tagomas/My-skills"
  maintainer: "Tagomas"
  last_reviewed: "2026-12-08"
---

# GSAP Cinematic Motion

## Purpose and boundaries

Own GSAP animation execution: timelines, ScrollTrigger scrubbing, timing/easing, property ownership, responsive/reduced-motion setup, refresh, and cleanup. For spatial scenes, this Skill owns the motion playhead or normalized path progress, while the scene's camera rig owns applying that progress to the actual camera pose.

This Skill does not choose the visual language or story stages. **Art Direction** is the single visual decision owner; **Chinese Ink Landscape Design** supplies ink-specific visual guidance; **Scroll-driven Storytelling** defines stages and what each beat means. **Three.js Scene Engineering** owns the scene graph, spatial camera rig, renderer, and lifecycle. **WebGL / GLSL Shader** owns material code. GSAP must not also write camera transforms or environmental properties that another system owns.

This is a motion implementation guide, not a website framework or animation-library selection guide. For isolated tweens and core API topics, use the existing **GSAP Core** guide.

## Use when

Use this Skill when a project needs a multi-beat GSAP timeline, ScrollTrigger-controlled motion, reversible progress, camera-path progress handoff, responsive motion variants, or safe teardown.

Do not use it for defining the scroll narrative, building a Three.js scene/camera rig, authoring shaders, or a single uncomplicated CSS transition. If GSAP/ScrollTrigger is not already approved or available, identify it as an external dependency and request technical approval before adding it.

## Inputs and outputs

### Required inputs

- Installed GSAP version, bundler/framework, ScrollTrigger availability/registration, and existing animation owners.
- Approved narrative beat IDs and scroll boundaries, desired scroll/interaction input, scene handoff interface, and normal/reduced-motion behavior. If stage names or boundaries have not been approved, keep them as open placeholders.
- Responsive breakpoints, page layout and content-loading behavior, supported browsers/devices, and interaction accessibility needs.
- Expected performance evidence and whether the motion is decorative, navigational, or required to understand content.

### Produce

A motion implementation or review plan containing:

1. Timeline labels/sequence mapped to approved story beats.
2. ScrollTrigger start/end, scrub/pin/snap decisions and reason; use native scroll unless a separate smooth-scroll system is explicitly approved.
3. One-writer-per-property table and any scene/ambient/shader handoff contract.
4. Click/touch/keyboard behavior that uses the same progress source as scroll.
5. Reduced-motion and responsive setup, resize/refresh strategy, and cleanup lifecycle.
6. Runtime test matrix with browser/device evidence; unrun behavior stays **Unverified**.

## Procedure

1. **Read the existing motion system.** Inspect GSAP version, imports, registered plugins, framework mount/unmount lifecycle, scroll container, and any other code that animates the targets. Do not create parallel timelines or duplicate property owners.
2. **Consume the approved story map.** Take stage IDs, sequence, boundaries, and meaning from Scroll-driven Storytelling. Use the supplied IDs as timeline labels; if they are missing, keep labels/boundaries as placeholders and do not invent narrative beats.
3. **Choose the single progress driver.** For scroll-linked movement, let ScrollTrigger drive one timeline's progress. For a camera path, have that timeline publish exactly one normalized value in the 0–1 range to the scene rig (for example, setCameraPathProgress(progress)); the rig applies it to the actual camera pose. Do not also tween camera position/rotation directly or let ambient simulation update those properties.
4. **Build a readable master timeline.** Use labels for major beats; overlap only when the design calls for it. Use GSAP's timeline position parameter intentionally. Keep duration and scrub-smoothing values in seconds. For scrubbed motion, ensure moving forward and backward through the same progress reveals the same state without jumps.
5. **Choose ScrollTrigger behavior deliberately.** Specify trigger, start, end, scroller, scrub, pin, and snap separately. Use pinning only when it improves comprehension and test its spacer/layout effects. Avoid scroll-jacking; do not require users to scroll at a forced speed. ScrollTrigger recalculates on resize; the content/layout owner should request a refresh after relevant images, fonts, or async content settle, and avoid repeated unnecessary refresh calls.
6. **Route click through the same driver.** Make an enter/skip control a real link to a scene or content-stage anchor, using native page scrolling so ScrollTrigger remains the sole progress source. If the design requires a direct play control instead, model it as an explicit state/ownership change and ensure scroll cannot concurrently drive the same timeline.
7. **Respect device and motion preferences.** Use gsap.matchMedia() for responsive and prefers-reduced-motion conditions. In the reduce branch, do not create the cinematic scrub/pin path; land on a stable, readable scene and preserve direct content navigation. Use native touch/keyboard scrolling and buttons/links with visible focus; never make hover the only trigger. Mobile may use a shorter or simplified scene, with thresholds decided by the project.
8. **Keep ambient motion independent.** The renderer/environment system owns its time-driven mist, water, birds, and plants. The GSAP timeline may hand it a documented progress or state value, but no property gets written by both systems. When the scene is offscreen, the renderer lifecycle owner—not this timeline—decides whether rendering pauses; avoid adding a second visibility loop.
9. **Scope and clean up.** Scope selectors and animations to the component/scene root. On unmount or setup replacement, revert the owned GSAP context/matchMedia setup and remove custom listeners, observers, and callbacks. Do not kill unrelated page animations or every global ScrollTrigger instance.
10. **Check refresh and interruption.** Confirm refresh preserves the intended stage, responsive conditions rebuild without duplicate triggers, fast/reversed scrolling stays coherent, and a click while scrolling cannot start a competing camera animation. Use markers only for development diagnostics and remove them for final acceptance.
11. **Verify in a real browser.** Check normal and reverse scroll, stage boundaries, click-to-enter, keyboard and touch, reduced motion, narrow/wide layouts, asset/font load and resize refresh, cleanup/re-entry, and ambient motion continuing during camera travel. Record GSAP version, browser/device, viewport, method, and observed issues. Separate API docs review from runtime evidence.

## Technical requirements and evidence labels

- **Verified against docs** means the linked GSAP docs state the API behavior; it does not mean the animation ran in this project.
- **Runtime verified** means the named browser/device executed the integrated motion; record version, viewport, and test method.
- **Recommendation** means a design/engineering choice, not an API guarantee.
- **Unverified** means proposed behavior, compatibility, or test not exercised.

### Documentation-verified as of 2026-12-08

- GSAP timelines sequence tweens and can be controlled as a unit; official docs describe labels and reverse/seek behavior.
- ScrollTrigger supports scroll-scrubbed timelines, reverse scroll progress, configurable starts/ends, optional pin/snap, refresh, and cleanup via kill/revert. A numeric scrub value is a catch-up duration in seconds; it is not the same as the page's scroll distance.
- ScrollTrigger recalculates trigger positions on resize and exposes refresh methods; asynchronous layout changes may require an explicit refresh after layout settles.
- gsap.matchMedia() and gsap.context() are documented as added in GSAP 3.11.0. matchMedia can create condition-specific animations/ScrollTriggers and automatically revert those created in the handler when the condition stops matching; GSAP docs demonstrate a prefers-reduced-motion media condition. context can collect created animations/ScrollTriggers and revert them together.
- gsap.context() scopes selector text and provides revert cleanup for recorded animations. Confirm exact behavior against the project's GSAP release.
- ScrollTrigger requires plugin setup consistent with the project's module/runtime configuration. Follow official setup for the installed version.

These are documentation checks only. No project timeline, scene rig, or browser behavior was run.

## Technical limits

- ScrollTrigger maps scroll position to animation progress; it does not create a spatial world, camera path, landscape layers, or natural environment simulation.
- Scroll-scrubbed timeline progress is reversible. Any one-time side effect must be made idempotent or handled separately; do not use callbacks to spawn irreversible visual state on every scroll crossing.
- Pinning changes layout flow through pin spacing. It can create mobile, nested-scroller, and refresh issues; use only when justified and tested.
- A scroll-driven cinematic can be inaccessible or tiring if content is hidden behind a long forced sequence. Keep direct navigation and a reduced-motion route.
- Smooth scrub can continue briefly after scrolling stops. Choose it based on the desired camera feel and verify interruption/reversal rather than assuming it feels cinematic.
- GSAP/ScrollTrigger package access, version/license, and plugin availability are project-specific. This Skill does not install or bundle them.

## Acceptance case

**Scenario:** A five-beat ink-garden camera journey moves from distant mountains past a pavilion and bridge into an inner garden. Scroll down advances; scroll up reverses; a click/tap on the welcome area enters the same journey. Mist, water, and plants continue through a separate environment loop.

**Pass criteria:**

- The five approved beats appear as timeline labels without the motion Skill inventing the narrative.
- ScrollTrigger is the sole scrub progress driver; click/tap scrolls to an anchor or takes an explicit exclusive-control path. No parallel camera tween exists.
- GSAP outputs one normalized path progress value; the scene rig is the only writer of actual camera transforms; ambient motion has separate owners.
- Forward/reverse, layout refresh, responsive rebuild/cleanup, and interruption are covered.
- prefers-reduced-motion bypasses cinematic scrub/pinning, leaves the scene readable, and keeps direct navigation available.
- Keyboard/touch operation, focus, direct content access, ambient motion continuity, and real-browser checks are included.
- GSAP/plugin versions and doc-check versus runtime evidence are recorded; no runtime pass is claimed without a browser run.

## Validation record

A no-guidance baseline correctly proposed one labeled timeline, reversible ScrollTrigger progress, native click-to-anchor navigation, independent ambient motion, responsive/reduced-motion behavior, refresh, and scoped cleanup. It left the stage handoff, single camera owner, and some lifecycle details open. Applying this guide to the same five-beat garden journey produced a single ScrollTrigger-driven timeline, explicit stage IDs/boundaries (left as placeholders when not supplied), one normalized 0–1 cameraPathProgress handoff to the scene rig, and no competing tween of camera transforms. It also covered the same anchor for click/tap, matchMedia branches, reduced-motion bypass, async-layout refresh ownership, scoped revert/cleanup, keyboard/touch operation, and browser checks.

**Result:** Pass for guided cinematic-motion planning/review. The guide and case were not executed in a target GSAP version or browser; runtime compatibility, scroll behavior, accessibility, and motion feel remain Unverified.

## Relationships and handoffs

- **Scroll-driven Storytelling** owns beats and their scroll narrative meaning; this Skill implements those beats in GSAP.
- **Three.js Scene Engineering** supplies the camera-rig interface and owns actual camera transforms, renderer, time loop, and offscreen rendering lifecycle.
- **WebGL / GLSL Shader** owns shader code; **Visual Asset Pipeline** owns registered painting/mask assets.
- **Art Direction** and **Chinese Ink Landscape Design** govern visual personality; this Skill must preserve that approved direction.
- Existing **GSAP Core** covers simple tweens, core settings, and general API fundamentals. This guide is narrower: cinematic sequencing, ScrollTrigger, scene handoff, preferences, refresh, and lifecycle.
- Existing MengTo ink reveal guidance covers an illustrated reveal technique; it does not define a spatial camera journey or replace this Skill.

## Dependencies, origin, and maintenance

- **Packages:** GSAP and ScrollTrigger are external project dependencies; this Skill installs nothing. Confirm version, package access/license, and plugin registration in the project.
- **External tools:** a real browser and desktop/touch device are needed for runtime acceptance; none are included.
- **Scripts/assets/network:** no code, helper scripts, or assets are included. Official documentation links require network access when consulted.
- **Origin and license:** Original guidance authored for Tagomas/My-skills; no upstream prose/code copied. The repository has no declared license for this file; no reuse license is granted by this file.
- **Official sources reviewed 2026-12-08:** [GSAP Timeline](https://gsap.com/docs/v3/GSAP/Timeline/), [ScrollTrigger](https://gsap.com/docs/v3/Plugins/ScrollTrigger/), [gsap.matchMedia()](https://gsap.com/docs/v3/GSAP/gsap.matchMedia/), [gsap.context()](https://gsap.com/docs/v3/GSAP/gsap.context/), [GSAP Core](https://github.com/Tagomas/My-skills/blob/main/skills/gsap-core/SKILL.md).
- **Version:** 0.1.0. **Status:** validated for guided planning/review only; no project timeline or browser behavior was runtime-tested. **Maintainer:** Tagomas.
