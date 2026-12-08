# Website design and development workflow

This workflow applies to website projects that use this capability center. The portable Skills define reusable expertise; a project profile defines the project's own visual and technical decisions; runner-specific instructions stay separate.

## Stage gates

| Stage | Inputs | Required outputs | Exit checks | Human approval |
|---|---|---|---|---|
| 1. Needs analysis | User request, audience, content, privacy, target devices, constraints | Brief with goals, non-goals, content map, risks, unknowns | Requirements are traceable; unresolved decisions are identified rather than invented | Confirm scope and content assumptions |
| 2. Visual design | Approved brief, references, project profile | One lead art direction, visual principles, composition and type/color guidance, key screen/scene references | A single visual authority is named; supporting Skills have narrow roles; accessibility and responsive states are considered | Approve the visual direction before detailed implementation |
| 3. Technical research | Approved brief and direction, current project stack | Options comparison, official-source notes, architecture, dependency rationale, performance budget, risks | API claims link to current official docs; every claim is labeled Verified, Recommendation, or Unverified; proposed architecture is not called implemented | Approve architecture and any material dependencies |
| 4. Prototype | Approved design and research, smallest useful asset set | Runnable prototype for the highest-risk interaction or scene, plus browser evidence and known limitations | Prototype tests the key uncertainty; no claim exceeds the evidence; reduced-motion and mobile behavior are represented | Review and approve prototype before full development |
| 5. Human approval | Prototype, evidence, risk and scope summary | Written decision and accepted change list | Decision, unresolved issues, and next scope are recorded | Explicit approval is required to proceed to full development |
| 6. Full development | Approved prototype, architecture, assets, acceptance criteria | Integrated implementation, source and asset provenance, change notes | Requirements map to implementation; dependencies match approved architecture; no project rule is silently changed | Approval is required for scope expansion or material architecture changes |
| 7. Visual testing | Candidate build, target browsers/devices, test scenarios | Screenshot set, interaction results, console/network findings, performance measurements, defect list | Real-browser checks include viewport states, scroll forward/reverse, keyboard/touch, reduced motion, FPS/GPU where measurable, and mobile degradation | Review fixes or accept documented limitations before final acceptance |
| 8. Final acceptance | Candidate build, visual-test evidence, known limitations | Acceptance record, final artifact/revision, outstanding issues | User goals and approved criteria are checked against evidence; remaining gaps are explicit | User gives final acceptance |

## Required technical audit gates

For scenes with spatial motion, review these before prototype approval and again during visual testing:

1. **Camera:** demonstrate a scene camera with position/projection or an equivalent spatial camera model. Scaling one flat image is not a camera move.
2. **Scene structure:** identify independent layers/objects, depth, occlusion, parallax, and what new content is revealed by camera movement.
3. **Time:** use a consistent unit (seconds or delta time) across animation systems and state conversions.
4. **Ownership:** assign one writer to each animated property. Separate scroll/camera ownership from ambient/environment animation.
5. **Lifecycle:** pause or lower render work when the scene is outside the viewport or the page is hidden, with a documented resume path.
6. **Accessibility:** honor `prefers-reduced-motion` with a usable reduced-motion experience.
7. **Browser evidence:** test in a real browser; record browser/version, viewport, test steps, screenshots, console/network errors, and limitations.
8. **Performance:** measure frame rate and GPU load where tools allow; state measurement method and device. Set a mobile quality tier and verify it on a mobile-sized or real mobile target.

A checklist item that could not be measured must be marked Unverified with a reason. Do not substitute an estimate for a measurement.

## Technical source policy

Use current official sources first. Examples include the [Agent Skills specification](https://agentskills.io/specification), [Three.js documentation](https://threejs.org/docs/), [Khronos WebGL specifications](https://registry.khronos.org/webgl/specs/latest/), [Khronos OpenGL ES / GLSL specifications](https://registry.khronos.org/OpenGL/specs/es/), [GSAP ScrollTrigger documentation](https://gsap.com/docs/v3/Plugins/ScrollTrigger/), and [Playwright documentation](https://playwright.dev/docs/intro).

For version-sensitive behavior, state the version and date reviewed. If an official source is incomplete or ambiguous, say so and record any secondary source separately. Documentation review is not runtime verification.

## Batch review for this repository

At the end of each approved Skill-center batch, perform and report:

- **Structure check:** every planned path exists, no unapproved path was added, and existing Skill paths remain intact.
- **Content check:** required sections, metadata, sources/licenses, version state, and dependency availability are present.
- **Responsibility check:** no new Skill duplicates an existing scope or another new Skill; any overlap has a named handoff boundary.
- **Evidence check:** checks performed, tool/source versions, unverified items, and commit link are recorded.

This repository batch review is separate from browser testing of a website project.
