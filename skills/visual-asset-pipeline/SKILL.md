---
name: visual-asset-pipeline
description: Use when a project needs visual assets prepared, organized, documented, or handed off for responsive pages, layered scenes, or animation.
metadata:
  version: "0.1.1"
  status: "partially-validated"
  source: "authored-in-Tagomas/My-skills"
  maintainer: "Tagomas"
  last_reviewed: "2026-12-08"
---

# Visual Asset Pipeline

## Purpose and boundaries

Turn an approved visual direction and scene plan into a traceable asset package: source files, exports, layer map, manifest, crop rules, rights record, and validation evidence.

This Skill owns asset preparation and handoff. It does not choose the visual direction, invent missing content, create assets by itself, implement browser rendering, or declare image rights based on appearance.

## Use when

Use when a website needs custom/generated/commissioned artwork, responsive image variants, transparent scene planes, depth maps, or provenance and licensing records.

Do not use for generic CSS layout, scene animation, or asset creation when the user only requests a concept sketch and no production handoff.

## Inputs and outputs

**Inputs:** approved art direction and composition; actual target viewports and aspect ratios; runtime renderer and supported formats; intended motion range; content focal point and safe areas; source assets and rights information.

**Outputs:** editable master/source location; named delivery files; a manifest; crop and focal rules for each target; rights/provenance record; fallback plan; visual and technical validation report.

## Procedure

1. **Confirm the delivery target.** Read the approved visual and scene plan. Record actual viewport sizes, rendering stack, expected DPR, animation range, file-size budget, and required fallbacks. If values are unknown, leave them open or propose values for approval; never present a sample resolution or overscan percentage as universal.
2. **Map assets to visual planes.** Use stable IDs and z-order. Split by coherent depth or independent behavior, not by arbitrary cuts through a continuous brush stroke. Keep typography and interface controls separate from background artwork.
3. **Set a common canvas and crop plan.** Record source pixel dimensions, intended aspect ratio, focal point, text-safe region, crop mode, normalized crop bounds, and responsive variants. For moving planes, calculate needed overscan from the maximum planned displacement and test that edges never appear.
4. **Prepare source and exports.** Preserve an editable master where available. Export composited fallback and only the separated planes required by the renderer. Keep aligned layers on a common canvas; if trimming transparent bounds, record their offsets. Select formats based on alpha, browser support, visual quality, and measured transfer/memory cost.
5. **Describe depth data only when needed.** Record the depth-map convention, coordinate orientation, range/encoding, and which renderer consumes it. If no depth map is required, omit it rather than adding an unvalidated map.
6. **Record provenance.** For each source, record creator, source URL or generation method, creation/acquisition date, license/permission evidence, modifications, and attribution obligations. Store prompt/model/version for generated assets where available. A reference URL is not a reuse license.
7. **Build the manifest.** Link each stable asset ID to its file, role, z-order/depth, canvas/crop data, alpha behavior, color profile when known, motion bounds, responsive variants, provenance, and validation state.
8. **Validate the assembled package.** Recompose against the master; inspect alpha edges on paper and contrasting backgrounds; verify alignment, crop, texture and text-safe space at target viewports; test maximum motion bounds; check file decoding, dimensions, color appearance, weight and fallback. Record tool/browser/device and mark unmeasured checks Unverified.
9. **Hand off with limits.** Deliver the manifest and evidence with unresolved rights or technical constraints clearly marked. Do not call assets production-ready while required license, crop, or rendering checks remain unresolved.

## Manifest example

Use a sidecar manifest format the project can validate. This abbreviated YAML illustrates fields; null values are explicitly unresolved, not defaults:

```yaml
assets:
  - id: hero-far-ridge
    file: source/hero-far-ridge.png
    role: distant-mountain
    z_order: 10
    canvas_px: null
    source_px: null
    alpha: unknown
    focal_point_norm: null
    safe_area_norm: null
    crop:
      desktop: null
      mobile: null
    motion:
      allowed: false
      max_displacement_px: null
    provenance:
      creator: null
      source_or_generation_method: null
      created_or_acquired: null
      license_or_permission: unresolved
      modifications: []
    validation:
      dimensions: unverified
      alpha_edges: unverified
      browser_decode: unverified
```

Projects may use JSON or another structured sidecar when required; keep the same information and do not treat nulls as valid production values.

## Technical requirements and limits

- Every asset must have a stable name/ID and traceable source.
- Keep original, editable source separate from optimized exports when available.
- Recommendations about formats, dimensions, compression, and overscan depend on the target runtime and must be measured there.
- Preserve full-canvas registration for related planes unless offsets are explicitly recorded.
- Never assume transparency from a checkerboard-looking image; inspect the actual alpha channel.
- Never assume a public image or AI-generated output is cleared for a particular use; record the applicable terms and source.
- No conversion tool, image editor, script, or build dependency is included by this Skill. Declare unavailable tools and avoid claiming a pipeline run.

## Acceptance case

**Scenario:** The art plan calls for paper, distant ridges, mist, midground, bridge/rockery, and foreground bamboo. The team has not yet supplied desktop/mobile aspect targets, allowed camera displacement, or final usage rights.

**Pass:** Produce an asset plan and manifest draft with stable layer IDs, aligned canvas/crop fields, focal and text-safe regions, conditional overscan based on the eventual motion bound, and missing fields clearly marked. Do not invent universal pixel dimensions or parallax percentages. Mark rights unresolved until permission/license evidence is recorded. State which export/alpha/browser checks remain Unverified.

## Relationship to existing Skills

- [Art Direction](../art-direction/SKILL.md) chooses the visual system; [Chinese Ink Landscape Design](../chinese-ink-landscape-design/SKILL.md) specifies ink scene composition.
- Existing [MengTo Ink](../mengto-ink/README.md) techniques consume prepared artwork for reveal/interaction. They do not replace asset provenance, responsive crop, or layered delivery work.
- Three.js/GLSL/GSAP Skills specify runtime consumption; this Skill records the inputs and outputs they require.
- Playwright Visual QA verifies the final rendered result in a browser; this Skill checks the asset package before integration.

## Validation record

- 2026-12-08: planning acceptance scenario exercised in a guided review. Stable layer IDs, a manifest draft, explicit unknowns, provenance fields, and an Unverified validation matrix passed. No actual source assets, target renderer/viewports, displacement bounds, or rights documents were supplied; export, alpha, browser, crop, and rights checks remain Unverified.

## Sources and maintenance

- Source: authored in Tagomas/My-skills; no upstream text copied.
- Format: [Agent Skills specification](https://agentskills.io/specification).
- Asset rights: use the exact source/provider license or permission record; museum collection records may state item-specific rights, such as [Smithsonian collection terms](https://asia.si.edu/research/research-resources/image-services-and-permissions/). Check the specific item; do not generalize a collection's rights.
- License: no repository-wide license is declared; no reuse license is granted by this file.
- Version: 0.1.1. Increment for material changes to manifest or handoff fields.
- Maintainer: Tagomas. Reviewed: 2026-12-08.
- Dependencies: none bundled. Image editors/converters and browser runtimes are external and must be recorded per project.
