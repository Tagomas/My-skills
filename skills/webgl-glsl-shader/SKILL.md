---
name: webgl-glsl-shader
description: Use when a web project needs custom WebGL or GLSL materials, surface effects, shader uniforms, GPU-side deformation, or shader-specific compatibility and performance guidance.
metadata:
  version: "0.1.0"
  status: "validated"
  source: "authored-in-Tagomas/My-skills"
  maintainer: "Tagomas"
  last_reviewed: "2026-12-08"
---

# WebGL / GLSL Shader

## Purpose and boundaries

Own custom shader/material design and implementation: shader language and backend compatibility, vertex/fragment responsibilities, material inputs, uniforms, shader-specific fallback behavior, compilation diagnostics, and GPU cost.

This Skill does not own visual direction; defer to **Art Direction** and **Chinese Ink Landscape Design**. It does not own the scene graph, camera, canvas lifecycle, shared renderer, or general device-quality tiers (use **Three.js Scene Engineering**). It does not own scroll staging or timeline choreography (use **Scroll-driven Storytelling** and **GSAP Cinematic Motion**). Shader code may animate only its assigned material outputs and uniforms; it must not take over camera transforms or the environmental simulation's source state.

## Use when

Use when the request needs custom GPU rendering such as animated ink-like fog, a water-surface ripple, texture distortion, a material treatment, or a vertex effect that is not adequately handled by existing materials or layered assets.

Do not select it for ordinary CSS/SVG motion, camera travel, scene architecture, or purely artistic direction. First check whether a texture, built-in Three.js material, or simpler compositing approach can meet the approved art direction with lower cost.

## Inputs and outputs

### Required inputs

- Renderer and Three.js versions, WebGL context version, supported target browsers/devices, and shader build path.
- Intended surface/pass, geometry/UVs, texture masks, color-space assumptions, alpha/compositing order, and expected output.
- Uniform inputs and their owners, including time/wind/scroll if animated.
- Reduced-motion behavior, fallback appearance, and performance budget/device matrix; missing budgets stay **Open**.

### Produce

A shader implementation or review brief that includes:

1. Backend/GLSL compatibility matrix tied to the target versions.
2. Material/shader boundary and surface inputs, including UV/mask/texture requirements.
3. Uniform contract: name, type, units/range, update cadence, and single owner.
4. Shader code or scoped pseudocode, with precision, compile diagnostics, and failure behavior.
5. Mobile/low-capability variant and a non-shader fallback.
6. Browser/device validation steps and measured frame/GPU evidence, with unrun items marked **Unverified**.

## Procedure

1. **Confirm shader necessity.** Compare a shader to a painted texture, built-in material, or separate compositing layer. Select the simplest path that preserves the approved visual quality.
2. **Pin the target environment.** Read the lockfile and renderer setup. Record Three.js release, WebGL context, shader language version, and target browsers. Never copy GLSL syntax from a different backend without verifying compatibility.
3. **Define one effect and its inputs.** Name the surface/pass, coordinate space, UV or mask source, texture formats/color assumptions, alpha behavior, and blend/order requirements. Keep each shader responsible for one coherent visual effect rather than combining unrelated fog, water, paper, and post-processing into one opaque pass.
4. **Choose shader/material interface.** In Three.js, select ShaderMaterial or RawShaderMaterial deliberately and use the target release's documented GLSL version behavior. List every uniform, its type, range and unit, update owner, and whether it is static or animated.
5. **Assign time and property ownership.** Prefer one existing scene clock. Use seconds for time and delta values unless the selected API explicitly differs; document conversions at the boundary. Environmental simulation owns wind/ripple state; the shader consumes those uniforms. GSAP may own timeline-driven values only when no other system writes those same values. Do not let shader code, GSAP, and the ambient loop compete for a uniform or transform.
6. **Preserve the art direction in the shader.** Use restrained displacement and contrast, paper/brush texture inputs, soft edges and layered masks where they serve the composition. Avoid generic noise, glowing gradients, high-frequency flicker, or uniform full-screen motion that conflicts with the approved painting.
7. **Plan graceful degradation.** Define a lower-resolution or lower-sample variant, fewer effects, and a still image or simpler material fallback. Reduced motion must stop time-driven changes or use an approved static state; keep content readable without the effect. Handle shader compile/link failure and coordinate context-loss fallback/recovery with the scene owner.
8. **Control GPU cost.** Start with the fewest passes and lowest necessary resolution. Watch full-screen overdraw, texture bandwidth, expensive branching/loops, precision and texture sampling. Avoid assuming that an extension or GPU timer query is available. Record unsupported measurements instead of guessing.
9. **Compile and inspect.** Preserve compiler/linker diagnostics during development. Check uniforms are active and correctly named, UVs/masks are registered, transparent edges are clean, and no WebGL errors appear in the browser console. Set shader precision to the effect's numeric needs; where applicable, inspect supported shader precision with getShaderPrecisionFormat or use the language's documented feature checks. Do not blindly lower precision or assume all devices provide identical precision.
10. **Validate the actual output.** Test the effect in the integrated scene at target viewport sizes and devices. Record Three.js/browser/device, shader version, renderer quality tier, duration of measurement, frame time/FPS, and GPU measurement method if supported. Keep docs checks, code inspection, shader compile checks, and visual/runtime checks as distinct evidence.
11. **Verify ownership handoff.** Confirm Three.js Scene Engineering still owns scene/camera/renderer lifecycle; this Skill owns only the shader/material; GSAP/scroll systems provide documented inputs without writing the same material state as environmental simulation.

## Technical requirements and evidence labels

Label claims and evidence as follows:

- **Verified against docs** — the named official documentation supports the API/specification claim; it does not mean it ran in the target project.
- **Compile verified** — the actual shader compiled/linked in the named renderer, version, and device/browser.
- **Runtime verified** — the integrated effect was exercised in the named environment; report test method and device.
- **Recommendation** — reasoned engineering or visual guidance, not an API guarantee.
- **Unverified** — proposed behavior or measurement that was not exercised.

### Documentation-verified as of 2026-12-08

- The current Three.js WebGLRenderer documentation describes a WebGL 2 renderer and notes WebGL 1 is not supported since r163. Check the project's installed release; older releases and other rendering backends may differ.
- Three.js ShaderMaterial is documented for WebGLRenderer, exposes a GLSL version setting, and refreshes uniforms each frame. Its built-in attributes/uniforms differ from RawShaderMaterial; verify the target release before selecting either.
- The WebGL 2 specification accepts shaders written in GLSL ES 1.00 and GLSL ES 3.00, subject to WebGL restrictions. Do not infer that arbitrary desktop GLSL or unrestricted OpenGL ES features are available.
- MDN WebGL best practices recommend conservative GPU memory use, handling context loss, offering lower graphics quality options, reducing back-buffer resolution when useful, batching draw calls, and checking available shader precision when requirements are known. The WebGL getShaderPrecisionFormat API reports precision range/precision for a selected shader stage and numeric type. These are guidance, not a guarantee that a particular effect meets a frame budget.
- The Khronos OpenGL ES Shading Language specifications define versioned language behavior. Use the specification matching the WebGL context and Three.js integration, not a nearby version by assumption.

These are documentation checks only. No shader has been compiled or profiled for a target project.

## Technical limits

- A fragment shader can distort or recolor pixels on its surface; it cannot reveal hidden sides of a scene or create correct parallax/occlusion by itself. Real camera movement and layer depth belong to Three.js Scene Engineering.
- A rippling painted reflection is an approximation unless the scene supplies a reflection/render texture or another explicit source. State which method the effect uses.
- Visual style cannot be repaired by noise alone. If masks, depth-separated exports, clean UVs, or aligned textures are absent, request them from the asset pipeline rather than inventing them in shader code.
- GPU timing extensions and precision support vary by browser/device. Do not claim GPU time from FPS, frame time, or renderer counters alone.
- More passes, higher resolution, and more texture samples can sharply raise fill-rate and bandwidth cost, especially on mobile. Reduce quality or replace the effect when measured targets are missed.

## Acceptance case

**Scenario:** Add restrained, hand-painted mist movement between ink-wash mountain planes and subtle ripples across a lake surface. Camera travel remains spatially owned by Three.js Scene Engineering. GSAP/ScrollTrigger may provide a camera progress signal but must not compete with environmental time or shader state.

**Pass criteria:**

- The brief identifies the target Three.js/WebGL/GLSL versions, surface geometry, UV/mask inputs, alpha order, and one effect per material/pass; unknown inputs are explicitly Open.
- Uniforms list units/ranges and one owner. The shader consumes time/wind/ripple state; it does not own the scene camera or the source environmental state.
- The chosen GLSL syntax matches the documented target backend; precision requirements and target support are checked; claims distinguish docs-verified from compile/runtime verified.
- The effect preserves restrained paper/ink contrast and avoids generic glow/noise; a still/non-shader fallback and reduced-motion state are specified.
- The plan addresses compile diagnostics, context-loss handoff, mobile quality reduction, overdraw/texture cost, and actual browser/device measurements. Unknown performance thresholds remain Open.
- If describing reflections, it states whether they are a distorted painted texture or use a scene-derived reflection input; it does not imply a shader creates geometry or hidden scenery.

## Validation record

A no-guidance baseline recommended dedicated mist and lake shaders, uniform inputs, reduced motion, mobile simplification, and browser checks, but left GLSL directives/precision, compile checks, context loss, texture/mask preparation, and GPU measurement constraints underspecified. After applying this guide to the same case, the plan separated mist and lake surfaces, specified masks/UVs/alpha and time/wind/ripple uniforms with one owner, kept camera and shader responsibilities separate, required a target-version syntax/precision check, compile diagnostics, context-loss handoff, static fallbacks, and measured-device evidence. The precision review added a supported-precision check where applicable and explicitly prohibited unverified precision downgrades.

**Result:** Pass for a guided shader-planning/review case. Neither effect was implemented, compiled, rendered, nor profiled; runtime compatibility and device behavior remain Unverified.

## Relationships and handoffs

- **Art Direction** is the visual decision authority; **Chinese Ink Landscape Design** informs ink wash, paper, contrast, and restrained color.
- **Visual Asset Pipeline** supplies aligned masks, paper textures, UV-ready textures, provenance, and fallback artwork.
- **Three.js Scene Engineering** owns scene graph, camera, renderer, time lifecycle, visibility, and device-quality tiers. Agree on material inputs and resource ownership with it.
- **GSAP Cinematic Motion** owns GSAP timelines and camera animation; **Scroll-driven Storytelling** owns narrative stage mapping. These may pass a documented progress value, not take over shader lifecycle.
- Existing GSAP Core and WebGL/Three.js documentation may be referenced for their narrow API roles; no upstream Skill or shader implementation is copied by this guide.

## Dependencies, origin, and maintenance

- **Packages:** WebGL/GLSL and Three.js are external technologies; this Skill installs no packages.
- **External tools:** a compatible browser/GPU is needed to compile and profile an effect; GPU timer queries are optional and may be unavailable. No scripts, shader assets, or test harness are included.
- **Origin and license:** Original guidance authored for Tagomas/My-skills; no upstream prose or code copied. The repository has no declared license for this file; no reuse license is granted by this file.
- **Official sources reviewed 2026-12-08:** [Khronos WebGL specifications](https://registry.khronos.org/webgl/specs/latest/), [WebGL 2.0 specification](https://registry.khronos.org/webgl/specs/latest/2.0/), [Khronos OpenGL ES registry](https://registry.khronos.org/OpenGL/index_es.php), [GLSL ES 3.00 specification](https://registry.khronos.org/OpenGL/specs/es/3.0/GLSL_ES_Specification_3.00.pdf), [Three.js ShaderMaterial](https://threejs.org/docs/pages/ShaderMaterial.html), [Three.js WebGLRenderer](https://threejs.org/docs/pages/WebGLRenderer.html), [MDN WebGL best practices](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/WebGL_best_practices), [MDN getShaderPrecisionFormat](https://developer.mozilla.org/en-US/docs/Web/API/WebGLRenderingContext/getShaderPrecisionFormat).
- **Version:** 0.1.0. **Status:** validated for guided shader-planning/review only; no shader was compiled or profiled. **Maintainer:** Tagomas.
