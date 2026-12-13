# My Skills

A curated collection of upstream agent skills and clearly labeled project-authored guides for personal website design and implementation.

## Design and review skills

- [UI UX Pro Max](skills/ui-ux-pro-max/SKILL.md) — upstream Skill from [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill). **This repo stores the instruction file only**; its searchable dataset and Python scripts must be installed separately as described in [UPSTREAM.md](skills/ui-ux-pro-max/UPSTREAM.md).
- [Taste](skills/taste-skill/SKILL.md) — upstream Taste Skill, already present.
- [Impeccable](skills/impeccable/SKILL.md) — upstream Impeccable Skill, already present.
- [Frontend Design](skills/frontend-design/SKILL.md) — existing frontend design guidance.
- [Penpot workflow](skills/penpot/SKILL.md) — local guide for using Penpot designs and prototypes.
- [shadcn/ui](skills/shadcn-ui/SKILL.md) — upstream Skill from [shadcn-ui/ui](https://github.com/shadcn-ui/ui); see [scope note](skills/shadcn-ui/UPSTREAM.md).
- [Tailwind CSS](skills/tailwind-css/SKILL.md) — local guide for Tailwind projects.
- [Radix UI](skills/radix-ui/SKILL.md) — local guide for accessible React primitives.
- [Lucide](skills/lucide/SKILL.md) — local guide for consistent icons.
- [Magic UI](skills/magic-ui/SKILL.md) — upstream Skill from [magicuidesign/magicui](https://github.com/magicuidesign/magicui); see [scope note](skills/magic-ui/UPSTREAM.md).

## Motion and interaction

- [Emil Kowalski Skills](skills/emil-kowalski/README.md) — 12 upstream Skills from [emilkowalski/skills](https://github.com/emilkowalski/skills), including animation, review, performance, Sonner, and prototyping.
- [Motion](skills/motion/SKILL.md) — local guide for the Motion animation library.
- [GSAP Core](skills/gsap-core/SKILL.md) — existing GSAP guidance.
- [MotionSites Web Builder](skills/motionsites-web-builder/SKILL.md) — existing web building workflow.
- [Floating UI](skills/floating-ui/SKILL.md) — local guide for popover and tooltip positioning.
- [Sonner](skills/emil-kowalski/ask-sonner/SKILL.md) — upstream Sonner Skill from Emil Kowalski's collection.
- [dnd kit](skills/dnd-kit/SKILL.md) — local guide for drag-and-drop interactions.

## Visualization and browser tools

- [Recharts](skills/recharts/SKILL.md) — local guide for React charts.
- [Storybook](skills/storybook/SKILL.md) — local guide for isolated component previews.
- [Playwright CLI](skills/playwright-cli/SKILL.md) — upstream Skill from [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli); see [scope note](skills/playwright-cli/UPSTREAM.md).

## Existing ink techniques

Four MIT-licensed techniques curated from MengTo/Skills are documented under [skills/mengto-ink/](skills/mengto-ink/README.md): animated ink landscape reveal, painting ink on scroll, ink reveal on hover, and photo grid ripples. Upstream demos are linked but not copied.

## Provenance

Files copied from upstream Skill repositories retain their original content and source links. Guides for Penpot, Tailwind CSS, Radix UI, Lucide, Motion, Floating UI, dnd kit, Recharts and Storybook are authored in this repository; those upstream projects are tools or libraries, not agent Skills. No third-party library source code is vendored here.


## Capability center workflow

This repository is the reusable AI capability center. Website repositories are execution projects and do not own shared Skills.

- [Repository guidance](AGENTS.md) — portability, scope, provenance, and evidence rules.
- [Website workflow](WORKFLOW.md) — stage inputs, outputs, acceptance checks, and human approval gates.
- [Skill catalog](CATALOG.md) — current inventory, roadmap, boundaries, acceptance checklist, and versions.
- [Changelog](CHANGELOG.md) — approved capability-center changes.

The new capability roadmap is delivered in approved batches. Planned Skills are not available until their files exist and pass the catalog acceptance checklist. See the official [Agent Skills specification](https://agentskills.io/specification) for the portable Skill format.


## Batch 2: visual capability Skills

- [Art Direction](skills/art-direction/SKILL.md) — one visual decision owner; validated for direction-setting guidance.
- [Chinese Ink Landscape Design](skills/chinese-ink-landscape-design/SKILL.md) — composition, ink-and-color roles, and scene-visual handoff; validated for scene briefs.
- [Visual Asset Pipeline](skills/visual-asset-pipeline/SKILL.md) — assets, manifest, provenance, and validation; partially validated for planning. Asset exports and runtime checks remain unverified without project assets and a target runtime.

See [the catalog](CATALOG.md) for acceptance evidence and scope, [the workflow](WORKFLOW.md) for stage gates, and [the changelog](CHANGELOG.md) for this batch's record.


## Batch 3: scene engineering

- [Three.js Scene Engineering](skills/threejs-scene-engineering/SKILL.md) — scene graph, spatial camera, depth, renderer lifecycle, and adaptive quality; validated for guided planning/review only. Runtime, browser, and device performance remain unverified.
- [WebGL / GLSL Shader](skills/webgl-glsl-shader/SKILL.md) — custom materials/effects, shader compatibility, precision, and GPU cost; validated for guided planning/review only. Compilation and profiling remain unverified.
- [GSAP Cinematic Motion](skills/gsap-cinematic-motion/SKILL.md) — ScrollTrigger timeline execution, camera-progress handoff, reduced motion, refresh, and cleanup; validated for guided planning/review only. Runtime behavior remains unverified.
- [Scroll-driven Storytelling](skills/scroll-driven-storytelling/SKILL.md) — narrative stages, progress mapping, reversible states, and accessible direct navigation; validated for guided planning/review only. Final stages and browser behavior remain unverified.


## Batch 4: browser QA and workflow

- [Playwright Visual QA](skills/playwright-visual-qa/SKILL.md) — reproducible visual, interaction, reduced-motion, and browser evidence checks; validated for guided QA planning/review only. No project browser run was performed.
- [Website Build Workflow](skills/website-build-workflow/SKILL.md) — routes the shared project stages, narrow specialist handoffs, evidence statuses, and approval gates; validated for guided planning/handoff only. No website project or runtime was tested.

Both Skills passed individual guided cases and self-checks. See [the catalog](CATALOG.md) for validation evidence and [the changelog](CHANGELOG.md) for the batch record.

## Video production

- [MoneyPrinterTurbo Video](skills/moneyprinterturbo-video/SKILL.md) — official upstream Skill 1.3.2 for producing narrated MP4 videos from topics or scripts. Includes the helper. See [setup and scope](skills/moneyprinterturbo-video/UPSTREAM.md) for external requirements. Runtime unverified.
