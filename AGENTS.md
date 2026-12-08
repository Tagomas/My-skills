# Repository guidance

## Purpose and scope

This repository is the long-term home for reusable AI website design and engineering capabilities. Website repositories are execution projects; do not create or maintain reusable Skills there.

Before adding or changing files, inspect the current tree and read the relevant existing guidance. Reuse existing Skills where their scope fits. Do not duplicate a capability, replace upstream material, overwrite a rule, or expand an approved batch without maintainer approval.

## Portable Skill format

New reusable Skills MUST follow the open [Agent Skills specification](https://agentskills.io/specification). Keep each Skill in its own `skills/<skill-name>/` directory with a `SKILL.md` containing standard YAML frontmatter (`name` and `description`) and Markdown instructions.

Keep reusable Skill content vendor-neutral. Put runner-specific discovery, loading, permissions, and automation configuration in repository-level or runtime-specific files, never in the portable Skill's required frontmatter or core instructions. A compatible runner may need an adapter; do not claim automatic invocation unless verified in that runner.

Every new Skill must meet the [Skill acceptance checklist](CATALOG.md#skill-acceptance-checklist) before it is marked validated. A readable document alone does not establish that a Skill works.

## Evidence and technical accuracy

For technical claims, prefer the maintained official documentation or specifications for the named technology. Each claim or procedure must be marked as one of:

- **Verified** — checked against the named source and, where relevant, reproduced with the stated toolchain.
- **Recommendation** — an engineering choice supported by rationale, not a guarantee from the source.
- **Unverified** — proposed or documented but not exercised in a real environment.

Reading documentation verifies what the documentation states; it does not prove runtime behavior. Record the source URL, review date, tested version/environment, and gaps when relevant. Never describe a proposed architecture or unrun test as implemented or validated.

## Provenance, versions, and dependencies

Preserve existing upstream Skill text, source links, and license files. Do not silently edit imported material. If an update is needed, record the upstream source/version and the exact scope before making an approved change.

Use the shared metadata and version rules in [CATALOG.md](CATALOG.md). New authored Skills begin at `0.1.0`; use semantic versioning for their changes. Record collection-level changes in [CHANGELOG.md](CHANGELOG.md). Do not infer a release or tag where none was verified.

List scripts, assets, executables, network access, and packages a Skill depends on. Mark whether each dependency is included, externally available, optional, or missing. Do not install project dependencies just to make a Skill appear usable.

## Visual and motion consistency

For a project, select one lead Art Direction source. Other visual Skills supply narrowly scoped guidance and must not establish competing visual systems. Use project configuration to resolve project-specific style choices.

Motion guidance must assign one owner to each animated property, separate camera controls from environment animation, use one coherent time basis (seconds or delta time), pause or reduce rendering when the scene is offscreen, respect `prefers-reduced-motion`, and specify mobile quality fallbacks.

## Workflow and approvals

Use [WORKFLOW.md](WORKFLOW.md) for the shared project lifecycle. Do not pass a human approval gate on the user's behalf. Keep project-specific configuration separate from general Skills.

## Change discipline

- Work only within the user-approved repository and batch.
- Do not change the website execution repository while doing Skill-center work.
- Avoid adding dependencies unless an approved task requires them.
- After each approved batch, run the structure, content, and responsibility-conflict checks in `WORKFLOW.md`; report changed paths, evidence, and commit links.
- Preserve unrelated user changes and existing repository conventions.
