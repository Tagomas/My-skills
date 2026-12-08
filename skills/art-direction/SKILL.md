---
name: art-direction
description: Use when a project needs one coherent visual decision system, especially when references or specialist Skills suggest conflicting styles.
metadata:
  version: "0.1.3"
  status: "validated"
  source: "authored-in-Tagomas/My-skills"
  maintainer: "Tagomas"
  last_reviewed: "2026-12-08"
---

# Art Direction

## Purpose and boundaries

Own the project's **single visual decision system**: what the work should feel like, which visual rules govern it, and how conflicts are resolved. Turn the approved brief into a compact, testable art direction.

This Skill chooses visual intent. It does not design detailed interface behavior, write code, implement animation, produce image files, or override the user's latest approved reference. Delegate those tasks to the relevant specialist Skill.

## Use when

Use when a new or existing website needs a visual direction, when the brief contains multiple references, or when design recommendations from existing Skills point in different directions.

Do not use to choose a library, author a scene graph, prescribe shader code, or prepare/export production assets.

## Inputs and outputs

**Inputs:** approved brief and references; audience and content; target viewports; existing project tokens; explicit constraints; decision history and unresolved choices.

**Outputs:** one lead direction with rationale; a short decision record separating fixed constraints from adjustable proposals; palette and type roles; composition/layout principles; motion tone; accessibility checks; named roles for supporting Skills.

## Required output contract

Return a direction sheet with these fields, in order:

1. **Status and authority:** approved / proposal; user or project decision that governs; named visual decision owner.
2. **Core impression and principles:** one sentence and 3–5 specific principles.
3. **Palette:** 4–6 named roles, each grounded in a brief constraint or explicitly marked as proposed; avoid arbitrary hex values.
4. **Type:** title/body/navigation roles and readability conditions.
5. **Composition:** layout, negative space, image continuity, and the detail that makes this project specific.
6. **Motion tone:** what may move, what stays steady, and reduced-motion alternative; no implementation code.
7. **Supporting Skills:** one narrow responsibility each, or state that none are needed.
8. **Checks and open decisions:** contrast, keyboard/focus, responsive and touch checks; unresolved conflicts and approval needed.

Do not omit fields because information is missing; mark the field Open or Proposed.

## Procedure

1. **Establish precedence.** Follow, in order: latest explicit user decision; approved project profile; accepted visual design; reference material; specialist Skill defaults. Record conflicts and resolve them by this order. Ask only when a decision changes the approved goal or cannot be inferred safely.
2. **Name one lead.** Declare this Skill as the decision owner for visual coherence. Choose one existing broad visual Skill as a constrained reviewer if useful. Other Skills may answer only their defined subproblem; they do not introduce another palette, type system, or layout language.
3. **Extract the brief.** List must-keep visual facts, must-avoid choices, audience needs, real content and open decisions. Keep proposals visibly marked as proposals until approved.
4. **Write a compact art direction.** Define: (a) a sentence describing the intended impression; (b) 3–5 visual principles; (c) 4–6 color roles (use values only where justified); (d) type roles and legibility needs; (e) composition and spacing; (f) motion tone and what must remain still; (g) responsive and accessibility rules.
5. **Check specificity.** For each choice, state which brief detail it serves. Remove defaults that could be pasted onto any unrelated project. Preserve the user's content and privacy requirements.
6. **Run a conflict and continuity review.** Check that all sections, illustrations, controls, and motion feel governed by the same direction. Check text contrast, keyboard focus, reduced-motion behavior, and narrow layouts. Send implementation questions to the appropriate specialist.
7. **Request approval at the workflow gate.** Present the single direction and its reversible choices. Do not describe it as approved until the user approves it. Record the approved version and changes to it.

## Technical requirements and limits

- Do not call several broad design Skills as equal authorities. Use one lead; supporting Skills have named, narrow checks.
- User-provided and project-approved direction takes precedence over Skill taste.
- Do not invent a brand palette, content, identity, or asset rights. Label assumptions.
- Motion is an art-direction constraint (tempo, emphasis, calm); implementation and performance belong to motion/engineering Skills.
- This guidance is a recommendation framework, not a guarantee of audience preference. Verify visual decisions in the target browser and viewports.

## Acceptance case

**Scenario:** A personal site needs a refined Chinese ink landscape. Earlier notes asked for strict monochrome. The current approved brief fixes the palette roles as warm paper, ink black, gray and gray-brown, with restrained blue-green and pale ochre. The overall composition and type choices still need art-direction approval. Taste, UI UX Pro Max, and Frontend Design are available.

**Pass:** Return all eight fields in the output contract. Treat the approved palette roles as fixed, name Art Direction as decision owner, assign the three existing Skills narrow review roles, preserve open space and legibility, and label composition/type additions as Proposed until approved. Include reduced-motion, keyboard/focus, contrast, and responsive checks. Do not emit competing palettes or claim that implementation is complete.

## Relationship to existing Skills

- [Taste](../taste-skill/SKILL.md), [Frontend Design](../frontend-design/SKILL.md), [UI UX Pro Max](../ui-ux-pro-max/SKILL.md), and [Impeccable](../impeccable/SKILL.md) can provide bounded review or craft advice. Their upstream rules do not replace the approved project direction.
- [Chinese Ink Landscape Design](../chinese-ink-landscape-design/SKILL.md) translates the chosen direction into ink-specific visual grammar.
- [Visual Asset Pipeline](../visual-asset-pipeline/SKILL.md) prepares files and provenance.
- Implementation Skills own code and runtime behavior.

## Validation record

- 2026-12-08: acceptance scenario exercised in a guided review; all eight output fields, palette precedence, single decision owner, bounded supporting roles, proposal status, motion/accessibility checks passed. This validates the guidance exercise, not a rendered website.

## Sources and maintenance

- Source: authored in Tagomas/My-skills; no upstream text copied.
- Format: [Agent Skills specification](https://agentskills.io/specification).
- License: no repository-wide license is declared; no reuse license is granted by this file.
- Version: 0.1.3. The output contract and scenario precedence were clarified after scenario reviews; increment the minor number for backward-compatible decision-process changes and major version for breaking output/authority changes.
- Maintainer: Tagomas. Reviewed: 2026-12-08.
- Dependencies: none. Browser validation is required for a website implementation, but no browser package is bundled or installed by this Skill.
