# Skill catalog and maintenance rules

This file is the repository index and quality contract. It distinguishes portable Agent Skills, local reference guides, and external tools. For staged project work, see [WORKFLOW.md](WORKFLOW.md).

## Current inventory

The repository contains 45 `SKILL.md` files as of 2026-12-13.

### Video production

- [MoneyPrinterTurbo Video](skills/moneyprinterturbo-video/SKILL.md) — official upstream Skill 1.3.2 for producing narrated MP4 videos from topics or scripts. Includes the helper. See [setup and scope](skills/moneyprinterturbo-video/UPSTREAM.md) for external requirements. Runtime unverified.

### Design and visual guidance

- [Art Direction](skills/art-direction/SKILL.md) — single visual decision owner; **validated 0.1.3** by a guided approval-precedence case.
- [Chinese Ink Landscape Design](skills/chinese-ink-landscape-design/SKILL.md) — ink landscape composition and visual-plane handoff; **validated 0.1.2** by a guided scene-brief case.
- [Taste](skills/taste-skill/SKILL.md) — upstream design taste guidance.
- [Frontend Design](skills/frontend-design/SKILL.md) — frontend page design.
- [UI UX Pro Max](skills/ui-ux-pro-max/SKILL.md) — upstream instruction file; referenced dataset/scripts are not included (see its [scope note](skills/ui-ux-pro-max/UPSTREAM.md)).
- [Impeccable](skills/impeccable/SKILL.md) — upstream UI refinement guidance.
- [Penpot](skills/penpot/SKILL.md) — project-authored tool workflow.
- [shadcn/ui](skills/shadcn-ui/SKILL.md) — upstream content with a scope note.
- [Tailwind CSS](skills/tailwind-css/SKILL.md), [Radix UI](skills/radix-ui/SKILL.md), [Lucide](skills/lucide/SKILL.md), [Magic UI](skills/magic-ui/SKILL.md) — library/tool references; see the corresponding upstream notes where present.

### Motion and interaction

- [GSAP Core](skills/gsap-core/SKILL.md) — GSAP fundamentals.
- [Motion](skills/motion/SKILL.md) — Motion library reference.
- [MotionSites Web Builder](skills/motionsites-web-builder/SKILL.md) — existing website workflow.
- [MengTo Ink](skills/mengto-ink/README.md) — four focused techniques: [landscape reveal](skills/mengto-ink/animate-ink-landscapes/SKILL.md), [ink on scroll](skills/mengto-ink/paint-ink-on-scroll/SKILL.md), [hover reveal](skills/mengto-ink/reveal-ink-on-hover/SKILL.md), [photo-grid ripples](skills/mengto-ink/create-photo-grid-ripples/SKILL.md).
- [Emil Kowalski collection](skills/emil-kowalski/README.md) — its directory currently enumerates 13 Skills: `animate-expo`, `animate`, `animation-performance`, `animation-vocabulary`, `apple-design`, `ask-sonner`, `emil-design-eng`, `find-animation-opportunities`, `improve-animations`, `pick-ui-library`, `prototype`, `review-animations`, and `write-swift`. The root README's older count says 12; that existing text is preserved pending a separately approved correction.

### Scene engineering and rendering

- [Three.js Scene Engineering](skills/threejs-scene-engineering/SKILL.md) — scene graph, spatial camera, depth, renderer lifecycle, visibility, and adaptive quality; **validated 0.1.0** for guided planning/review only. No project runtime or device performance test was run.
- [WebGL / GLSL Shader](skills/webgl-glsl-shader/SKILL.md) — custom GPU materials/effects, shader interfaces, precision, compatibility, and GPU cost; **validated 0.1.0** for guided planning/review only. No shader compilation or profiling was run.

### Motion and story structure

- [GSAP Cinematic Motion](skills/gsap-cinematic-motion/SKILL.md) — ScrollTrigger timelines, camera-progress handoff, reduced motion, refresh, and scoped cleanup; **validated 0.1.0** for guided planning/review only. No project timeline/browser behavior was run.
- [Scroll-driven Storytelling](skills/scroll-driven-storytelling/SKILL.md) — narrative stage structure, progress mapping, reversible content states, and accessible direct navigation; **validated 0.1.0** for guided planning/review only. Final stage names/layout boundaries and browser behavior remain unverified.

### Asset production

- [Visual Asset Pipeline](skills/visual-asset-pipeline/SKILL.md) — visual asset manifest, crops, provenance, and validation handoff; **partially validated 0.1.1** with a planning-only case. Actual exports, browser decoding, and rights checks remain unverified because no assets or target runtime were supplied.

### Browser QA

- [Playwright Visual QA](skills/playwright-visual-qa/SKILL.md) — reproducible visual comparisons, interaction checks, traces, accessibility smoke checks, and evidence-based reporting; **validated 0.1.0** for guided planning/review only. No browser or project was tested.

### Workflow orchestration

- [Website Build Workflow](skills/website-build-workflow/SKILL.md) — routes the shared eight-stage lifecycle, assigns bounded Skill owners, tracks evidence, and holds user approval gates; **validated 0.1.0** for guided planning/handoff only. No website project or runtime was tested.

### Components, visualization, and browser tools

- [dnd kit](skills/dnd-kit/SKILL.md), [Floating UI](skills/floating-ui/SKILL.md), [Recharts](skills/recharts/SKILL.md), [Storybook](skills/storybook/SKILL.md), and [Playwright CLI](skills/playwright-cli/SKILL.md).

The repository README retains the existing provenance and license notes. A library guide is not automatically an Agent Skill for that library; check each source and scope note before reuse. This inventory records files, not whether every Skill has passed the new acceptance process.

## Approved capability roadmap

The approved roadmap entries through Batch 4 are delivered. Batch 2 includes three visual Skills; Batch 3 includes four scene/motion Skills; Batch 4 includes Playwright Visual QA and Website Build Workflow. Their validation is limited to the guided cases recorded below; no project runtime testing is implied.

### Responsibility boundaries

- Art Direction owns the project's visual decisions; Chinese Ink Landscape Design contributes the domain-specific ink language within that direction.
- Scroll-driven Storytelling owns narrative structure and stage mapping; GSAP Cinematic Motion owns the animation implementation.
- Three.js Scene Engineering owns scene graph, camera, depth, rendering, and lifecycle; WebGL / GLSL owns shader/material implementation.
- Visual Asset Pipeline owns asset preparation and provenance, not scene behavior.
- Playwright Visual QA owns browser evidence and measurement procedure, not implementation.
- Website Build Workflow chooses and sequences the above, records stage handoffs and approval evidence, and follows WORKFLOW.md; it does not replace specialist technical guidance or user approval.

## Batch 2 validation record

Validation used fresh-context guided application cases after a no-guidance baseline. These results assess whether the Skills guide planning and review; they do not claim that a website, artwork, or asset conversion was implemented.

| Skill | Expected vs observed | Result and limit |
|---|---|---|
| Art Direction 0.1.3 | Expected one decision owner, fixed approved palette roles, bounded support Skills, proposals for unapproved composition/type, and accessibility/reduced-motion checks. The guided output included all eight contract fields and met these criteria. | **Validated** for direction-sheet guidance. No rendered page was tested. |
| Chinese Ink Landscape Design 0.1.2 | Expected all approved ink-and-color roles, explicit visual planes, bridge/water relation, transition continuity, proposal labels, and no motion mechanics. The guided output included four planes, named all approved color roles, kept behavior implementation in its handoff, and met the case. | **Validated** for scene-brief guidance. No illustration or browser scene was rendered. |
| Visual Asset Pipeline 0.1.1 | Expected a manifest and layer plan while leaving missing viewports, displacement, formats, and rights open; unmeasured rendering checks must stay Unverified. The guided output did so. | **Partially validated** for planning and manifest guidance. Actual assets, crop/export, alpha, browser, and rights checks were unavailable and remain Unverified. |

Scenario iterations tightened the output contracts: Art Direction now separates approved palette from unapproved composition/type; Chinese Ink Landscape Design now separates visual qualities from animation mechanics. These revisions are reflected in the listed Skill versions.

## Batch 3 validation record — completed individually

Validation used a fresh-context no-guidance baseline followed by the same guided application case for each Skill. Results assess planning/review guidance only; no website or shader implementation was executed.

| Skill | Expected vs observed | Result and limit |
|---|---|---|
| Three.js Scene Engineering 0.1.0 | Expected named spatial layers, real camera travel rather than image scaling, parallax/occlusion/reveal checks, separate camera and ambient owners, one time/render lifecycle, resource ownership, visibility/recovery, reduced-motion, context loss, mobile fallback, and measured-device performance criteria. The guided plan included these; missing devices and thresholds stayed Open. | **Validated** for guided planning/review only. No project code, browser, device, or GPU performance was tested; project-version API compatibility and runtime behavior remain Unverified. |
| WebGL / GLSL Shader 0.1.0 | Expected one effect per surface, target backend/version, UV/mask/texture and alpha inputs, uniforms with units/owners, compatible syntax/precision, compile/context-loss/fallback checks, and measured-device limits. The guided mist/lake plan included these after precision review; missing project versions/devices stayed Open. | **Validated** for guided planning/review only. Neither shader was compiled, rendered, or GPU-profiled; actual output and compatibility remain Unverified. |
| GSAP Cinematic Motion 0.1.0 | Expected approved stage inputs, one reversible ScrollTrigger-driven timeline, a normalized 0–1 camera-progress handoff, a single actual-camera pose owner, shared click/scroll progress, reduced-motion and responsive branches, async layout refresh, scoped cleanup, and browser checks. The guided five-beat case included these and left absent stage names as placeholders. | **Validated** for guided planning/review only. No target GSAP release, browser behavior, accessibility, or motion feel was runtime-tested; those remain Unverified. |
| Scroll-driven Storytelling 0.1.0 | Expected meaningful stage IDs/purposes, layout-derived placeholder progress, reversible state, directly reachable content, a shared click/native-scroll destination, reduced-motion/no-script paths, input accessibility, and narrow handoffs to GSAP and Three.js. The guided case kept stage labels/order and final boundaries Open until owner approval. | **Validated** for guided planning/review only. No visitor study, browser/runtime or accessibility test was performed; final stages/boundaries remain Open and runtime behavior Unverified. |

## Batch 4 validation record — completed individually

Validation used a fresh-context no-guidance baseline followed by a guided application case for each Skill. Results assess planning/handoff guidance; they do not claim a website or browser was tested.

| Skill | Expected vs observed | Result and limit |
|---|---|---|
| Playwright Visual QA 0.1.0 | Expected a reproducible candidate/build and browser matrix, named visual states, reviewed screenshot baseline, interaction and reduced-motion cases, evidence/privacy handling, trace/error collection, honest performance measures, and explicit pass/fail/blocked/unrun reporting. The guided ink-garden plan covered those cases and left target browsers, thresholds, approved baselines, and actual-device access Open. | **Validated** for guided QA-planning/review only. No Playwright browser, website, screenshot, accessibility audit, or performance measurement was run; runtime results remain Unverified. |
| Website Build Workflow 0.1.0 | Expected a record for all eight stages, one visual owner and narrow specialist roles, evidence labels, separate Blocked/Unverified/Not run statuses, approvals tied to artifact/revision/stage, dependency pause, and explicit MotionSites conflict handling. The guided case covered each; manual comparison confirmed consistency with WORKFLOW.md and the existing builder guide's boundary. | **Validated** for guided planning/handoff only. No website implementation or runtime was tested; callable tool availability and project-specific stage decisions remain environment dependent. |

## Portable Skill contract

Every new authored Skill MUST follow the open [Agent Skills specification](https://agentskills.io/specification): a dedicated folder, a `SKILL.md`, valid YAML frontmatter with standard `name` and `description`, and portable Markdown instructions. Keep vendor-specific invocation and configuration outside the Skill.

### Required Skill sections

Every new Skill must explicitly provide:

1. **Purpose and boundaries** — what it owns and what it does not own.
2. **Use when** — observable triggers and cases where it should not be selected.
3. **Inputs and outputs** — required context and concrete artifacts or decisions.
4. **Procedure** — ordered steps with decision points.
5. **Technical requirements and limits** — constraints, compatibility, safety, accessibility, and performance where relevant.
6. **Example or acceptance case** — at least one realistic task and an observable success criterion.
7. **Relationships** — existing Skills to reuse, handoffs, and non-overlap boundaries.
8. **Sources and maintenance** — official source links where applicable, origin, applicable license, reviewed date, version, and maintainer.

### Skill acceptance checklist

A Skill is **validated** only after every applicable item is checked and its evidence is recorded:

- [ ] Directory slug matches frontmatter `name`; frontmatter parses and meets the Agent Skills specification.
- [ ] Trigger is concrete; purpose and non-goals distinguish it from existing and planned Skills.
- [ ] Inputs, outputs, steps, limits, and handoffs are actionable.
- [ ] At least one realistic case is executed as a guided review/application exercise; record expected versus observed result. A prose example alone is not an execution check.
- [ ] API-sensitive claims cite official documentation with version/date and are labeled Verified, Recommendation, or Unverified.
- [ ] Dependencies, external tools, scripts, and assets are listed and marked included, external, optional, or missing.
- [ ] Provenance and license are clear; upstream material has not been silently rewritten.
- [ ] A second-pass content review checks ambiguity, unsupported claims, accessibility/performance omissions, and responsibility overlap.
- [ ] Validation status and evidence are recorded in the catalog or a linked validation record.

If a case cannot be executed because a tool, asset, or environment is unavailable, mark the Skill **draft** or **partially validated**, name the blocker, and do not claim full validation.

## Shared metadata and version policy

For new authored Skills, use the Agent Skills standard fields first and put portable metadata in optional standard-compatible `metadata` fields, for example:

```yaml
---
name: threejs-scene-engineering
description: Use when a web project needs a Three.js scene graph, spatial camera, or renderer lifecycle plan.
metadata:
  version: "0.1.0"
  status: "draft"
  source: "authored-in-Tagomas/My-skills"
  maintainer: "Tagomas"
  last_reviewed: "2026-12-08"
---
```

Use semantic versioning per authored Skill: `0.y.z` while pre-1.0; `1.0.0` when its contract is stable; increment patch for clarifications, minor for backward-compatible capability, and major for breaking trigger/output/behavior changes. Update the Skill version and root changelog together. Do not edit copied upstream Skill metadata to impose this policy; preserve upstream version/provenance and record a local review separately.

The collection itself is versioned by Git history and a root changelog. A Git tag or GitHub Release is a release marker, not proof that Skills passed validation. Do not create release tags unless the maintainer explicitly requests a release. Existing Skills remain **unassessed** under this checklist until separately reviewed; file presence is not validation.

## Claim status vocabulary

- **Verified:** source reviewed and, when the claim depends on runtime behavior, exercised in the stated environment.
- **Recommendation:** reasoned design guidance, not a source guarantee or runtime result.
- **Unverified:** proposed, source-ambiguous, or not exercised in the required environment.

Use precise status: “verified against docs” is distinct from “runtime verified.” Record source links and review date near version-sensitive guidance.
