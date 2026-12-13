# Changelog

This log records approved changes to the capability center. Existing upstream Skill files are not retroactively assigned new versions by this file.

## Unreleased

### Added

- 2026-12-13 — Imported [MoneyPrinterTurbo Video 1.3.2](skills/moneyprinterturbo-video/UPSTREAM.md) with its helper and MIT license. Runtime unverified.

- Repository governance for portable Agent Skills, provenance, evidence labels, dependency declarations, and scoped changes.
- Eight-stage website design and development workflow with explicit human approval gates.
- Skill catalog with current inventory, capability roadmap, responsibility boundaries, quality acceptance checklist, and version policy.

### Validation

- Read-only inventory was checked against the repository tree on 2026-12-08.
- GitHub repository currently uses the `main` branch. Tags and Releases were not verified by the available repository tools.
- This entry records policy files; it does not claim that any planned Skill, website implementation, animation, or browser test has been delivered.


### Batch 2 — visual capabilities

- Added portable Art Direction, Chinese Ink Landscape Design, and Visual Asset Pipeline Skills; existing upstream Skills were not changed.
- Added acceptance exercises, output contracts, and responsibility boundaries; updated the catalog with validation evidence and statuses.
- Art Direction 0.1.3 and Chinese Ink Landscape Design 0.1.2 are validated for guided direction/scene-brief scenarios. Visual Asset Pipeline 0.1.1 is partially validated for planning only; actual asset export, alpha, crop, browser, and rights checks remain Unverified because no assets, target runtime, or rights documents were supplied.
- No website code or dependencies were changed.


- Follow-up validation aligned new Skill metadata values with the open specification's string-valued metadata map; patch versions were incremented.


- Corrected the Art Direction maintenance line to match its existing frontmatter version 0.1.3; no Skill version was changed.


### Batch 3 — scene engineering (completed individually)

- Added Three.js Scene Engineering 0.1.0 and passed a fresh-context baseline/guided planning case; catalog status is validated for planning/review guidance only.
- Official Three.js and MDN documentation was reviewed on 2026-12-08. This is documentation verification, not runtime/API compatibility verification against a specific project version.
- No Three.js project implementation, browser/device test, GPU measurement, or dependency installation was performed; the remaining Batch 3 Skills were validated separately.


- Added WebGL / GLSL Shader 0.1.0 and passed a guided shader-planning case after tightening precision checks. Catalog status is validated for planning/review only.
- Khronos, Three.js, and MDN documentation was reviewed on 2026-12-08; this is documentation verification, not target-project compilation or runtime verification.
- No shader implementation, compile, browser rendering, GPU profile, or dependency installation was performed. The other Batch 3 Skills were validated separately.


- Added GSAP Cinematic Motion 0.1.0 and passed a guided five-beat planning case; catalog status is validated for planning/review only.
- GSAP official Timeline, ScrollTrigger, matchMedia, and context documentation was reviewed on 2026-12-08. Documentation review does not prove runtime compatibility with an unspecified GSAP version.
- No project timeline, browser test, or dependency installation was performed; Scroll-driven Storytelling was validated separately.


- Added Scroll-driven Storytelling 0.1.0 and passed a guided five-stage planning case; catalog status is validated for planning/review only. Candidate stage titles and layout boundaries remain Open pending owner/content approval.
- W3C and MDN motion-accessibility guidance was reviewed on 2026-12-08; this is not a browser accessibility audit or a conformance claim.
- No visitor study, project code, browser test, or dependency installation was performed. Batch 3's four Skills are now individually authored and self-checked; Batch 4 remains unstarted.


### Batch 4 — browser QA and workflow (completed individually)

- Added Playwright Visual QA 0.1.0 and passed its no-guidance baseline, guided planning case, and self-check; status is validated for QA planning/review only.
- Added Website Build Workflow 0.1.0 and passed its no-guidance baseline, guided eight-stage handoff case, revision pass, and self-check; status is validated for planning/handoff guidance only.
- Official Playwright documentation and the open Agent Skills specification were reviewed on 2026-12-08. Repository WORKFLOW.md and the existing MotionSites guide were checked for responsibility and approval alignment.
- No Playwright browser, website, screenshot, accessibility audit, performance measurement, project implementation, or dependency installation was performed. Website repository files were not modified.
