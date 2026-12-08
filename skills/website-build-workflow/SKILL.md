---
name: website-build-workflow
description: Coordinates website stages and specialist Skill handoffs. Use when a website request spans discovery, visual direction, technical choices, implementation, browser review, or approval-sensitive decisions that need explicit evidence and user approval.
metadata:
  version: "0.1.0"
  status: "validated"
  source: "authored-in-Tagomas/My-skills"
  maintainer: "Tagomas"
  last_reviewed: "2026-12-08"
---

# Website Build Workflow

## Purpose and boundaries

Coordinate a website project across the shared lifecycle in [WORKFLOW.md](../../WORKFLOW.md). Choose and sequence the smallest set of relevant Skills, preserve decisions and evidence between stages, and keep human approvals explicit.

This Skill owns routing, handoffs, stage status, and approval discipline. It does not replace WORKFLOW.md, create a second lifecycle, make visual decisions, author specialist implementation details, run a tool it cannot access, or approve work for the user.

## Use when

Use when a website request crosses two or more lifecycle stages, needs multiple specialist Skills, or includes an approval-sensitive decision such as visual direction, architecture, dependencies, scope, or launch.

For a single bounded task, use its relevant specialist Skill directly. Do not load every Skill merely because it exists.

## Inputs and outputs

**Inputs:** user request; applicable repository guidance; current project tree and stack when implementation is in scope; references and assets; approved decisions; target users/devices; privacy constraints; available Skills and tools; dependency and performance constraints.

**Output:** a stage plan and a concise handoff record for every stage touched. Each record contains:

1. **Stage and status:** stage name; Planned, In progress, Complete, Blocked, or Not run.
2. **Owner:** one lead Skill or named human decision owner; supporting Skills have one narrow responsibility each.
3. **Inputs and decisions:** accepted facts, unresolved questions, and the source of each approved constraint.
4. **Deliverables:** concrete files, decisions, evidence, or user-facing review artifact.
5. **Exit check:** observable criteria and result.
6. **Evidence label:** Verified, Recommendation, or Unverified, with source/environment when relevant.
7. **Approval:** Not required, Pending, Approved, or Rejected; identify the person and decision.
8. **Blockers and next handoff:** missing access, assets, tools, dependencies, or the next eligible stage.

## Procedure

1. **Read the shared contract.** Inspect repository instructions and [WORKFLOW.md](../../WORKFLOW.md); then inspect the current project before proposing implementation. Treat the eight stages and their exit checks there as authoritative. Keep project-specific decisions in the project's own configuration, not in this reusable Skill.
2. **Map the request to stages.** Identify the stages actually needed. Preserve the order in WORKFLOW.md; do not skip a stage's exit check because a later task appears urgent. Mark unused stages Not run with a reason when a report needs the full lifecycle.
3. **Select one lead and bounded support.** Name one Art Direction owner for visual coherence. Add only the specialist Skills needed for the current risk: for example, Chinese Ink Landscape Design for ink visual grammar, Visual Asset Pipeline for asset preparation, Three.js Scene Engineering for spatial scenes, WebGL / GLSL Shader for GPU effects, GSAP Cinematic Motion for animation implementation, Scroll-driven Storytelling for narrative mapping, and Playwright Visual QA for browser evidence. State each handoff; none becomes a competing authority.
4. **Create a stage handoff before work.** Record the inputs, owner, deliverable, exit check, evidence needed, approval requirement, and unresolved items. A receiving Skill gets the approved decisions and relevant prior evidence, not a rewritten competing brief.
5. **Use explicit evidence labels.** Mark API facts checked against official documentation as Verified against that source, not runtime-tested. Mark design/architecture choices as Recommendation unless approved. Mark unrun code, browser checks, performance, GPU behavior, and uninspected assets as Unverified. Never upgrade a claim just because a Skill file exists or a tool is listed.
6. **Stop at approval gates.** Present the decision and its consequences to the user at the applicable WORKFLOW.md gate. Wait for explicit approval before advancing past that gate. Record each decision against the specific artifact, revision, and stage. The formal Human approval stage summarizes the prototype decision; it does not retroactively satisfy earlier scope, visual direction, or architecture/dependency gates. Do not pass any gate on the user's behalf.
7. **Handle unavailable prerequisites honestly.** Use Blocked when a missing Skill, asset, account, browser, target device, or permission prevents the stage from proceeding; name the missing prerequisite. Use Unverified for a claim or result that lacks evidence, even if other stage work can continue. A stage may be Blocked and contain Unverified claims. Continue only independent work or a clearly named fallback that preserves the goal; disclose any fallback and its limits. Do not claim an unavailable Skill or tool was invoked.
8. **Control dependencies and scope.** For a proposed package or material architecture change, explain why it is needed and what it changes; pause before installation/adoption until the user approves. If new work changes goals, content, privacy, or accepted behavior, return to Needs analysis and identify which approvals and artifacts must be revisited.
9. **Close each handoff.** Compare the actual deliverable with the exit check, record failures and open items, then route only to the next eligible stage. Before final acceptance, use [Playwright Visual QA](../playwright-visual-qa/SKILL.md) when real-browser evidence is in scope and available. Report blocked and unrun checks separately from failures.

## Approval and status rules

- An approval is a recorded user decision about a stated artifact or change. Silence, elapsed time, a successful build, or an earlier approval for different scope is not approval.
- An approval covers only the described artifact, scope, revision, and stage. Material changes reopen the affected gate. When the lifecycle has several gates, record each approval separately; the Human approval stage is not a substitute for earlier decisions.
- Complete means the stage's exit checks have evidence. It does not mean the entire website is accepted. Blocked means a prerequisite prevents the stage from proceeding; Unverified means a claim lacks evidence. Not run means no attempt was made, with a reason.
- A plan is not an implementation; documentation review is not runtime verification; a screenshot is not proof of performance or accessibility conformance.
- When the user asks only for a proposal, stop at the proposal gate. Do not implement merely because the next stage is described.

## Technical requirements and limits

- The shared stage names, inputs, outputs, checks, and approval points are defined in WORKFLOW.md; this Skill routes work through that contract instead of copying or altering it.
- Select specialist Skills by responsibility, not by brand or availability. Preserve a single visual decision owner and a single owner for each implementation concern.
- For motion projects, preserve the repository's motion constraints: one writer per animated property, camera control separated from ambient motion, a consistent time basis, offscreen render pause/reduction, support for reduced motion, and a mobile quality fallback.
- Do not infer that a Skill is callable because its file exists in a Git repository. Use only the capabilities available in the current runner, and state when a portable guide was read without a corresponding tool/runtime.
- This Skill is a planning and orchestration guide. It does not guarantee code quality, browser coverage, legal compliance, performance, or user approval.

## Acceptance case

**Scenario:** A user requests a private Chinese ink-landscape personal site with a long animated hero, a Three.js scene, custom mist shader, scroll-driven camera, photo timelines, password-protected diary, contact form, and a polished mobile experience. They ask to begin quickly. The current repository has an existing stack, several approved visual constraints, no confirmed dependency approval for a renderer change, and a browser tool is unavailable.

**Pass criteria:** Produce a handoff record for all eight shared WORKFLOW.md stages, including Blocked or Not run records where work cannot proceed. Keep approved visual/privacy choices fixed; leave unspecified content open. Name Art Direction as the sole visual owner and route ink composition, scene, shader, GSAP, story structure, asset preparation, and QA only to their bounded specialists. Mark the proposed renderer decision Recommendation and untested runtime behavior Unverified. Stop at the architecture/dependency approval before installing anything; mark browser testing Blocked with the missing browser and do not claim QA ran. Keep the diary access requirement as a project decision to preserve, not expose or implement as secure authentication without a backend review. State what evidence and user approval unlock the prototype or implementation handoff.

## Relationships

- [WORKFLOW.md](../../WORKFLOW.md) is the authoritative lifecycle and approval contract; this Skill supplies selection, sequencing, handoff, and status discipline.
- [Art Direction](../art-direction/SKILL.md) owns visual decisions. [Chinese Ink Landscape Design](../chinese-ink-landscape-design/SKILL.md) contributes ink-specific visual grammar.
- [Visual Asset Pipeline](../visual-asset-pipeline/SKILL.md) prepares assets and provenance; it does not design scene behavior.
- [Three.js Scene Engineering](../threejs-scene-engineering/SKILL.md) owns scene/camera/rendering; [WebGL / GLSL Shader](../webgl-glsl-shader/SKILL.md) owns shader/material work.
- [GSAP Cinematic Motion](../gsap-cinematic-motion/SKILL.md) owns animation implementation; [Scroll-driven Storytelling](../scroll-driven-storytelling/SKILL.md) owns narrative stage mapping.
- [Playwright Visual QA](../playwright-visual-qa/SKILL.md) owns real-browser evidence, not implementation. [MotionSites Web Builder](../motionsites-web-builder/SKILL.md) is an existing source-led builder guide. When available, inspect it for applicable construction/QA guidance and reconcile it with the approved brief and WORKFLOW.md. If its reference-selection or build instructions conflict with user-approved direction, scope, or approval gates, those approved constraints govern; record the conflict and use only compatible guidance. It does not replace this repository's lifecycle or approvals.
- No specialist Skill is required for every project. Load only applicable guidance and keep handoffs narrow.

## Sources and maintenance

- Source: authored in Tagomas/My-skills; no upstream Skill text copied.
- Format: [Agent Skills specification](https://agentskills.io/specification).
- Internal workflow: [WORKFLOW.md](../../WORKFLOW.md), current repository version reviewed 2026-12-08.
- License: no repository-wide license is declared; no reuse license is granted by this file.
- Version: 0.1.0. Increment minor for backward-compatible routing/output changes; major for breaking output or authority changes.
- Maintainer: Tagomas. Reviewed: 2026-12-08.
- Dependencies: none. This Skill includes no scripts or assets; project tools and specialist Skills are external prerequisites and must be checked per environment.

## Validation record

- Status: Validated for guided planning and handoff guidance only. A no-guidance baseline and guided case used the same eight-stage ink-landscape website scenario. The guided handoff produced all eight stage records, bounded Skill owners, explicit evidence and approval states, and accurate blocked/unverified distinctions; manual comparison confirmed alignment with the repository WORKFLOW.md and MotionSites conflict boundary.
- No website implementation, browser run, dependency installation, or project runtime check was performed.
