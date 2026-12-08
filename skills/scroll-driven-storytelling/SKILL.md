---
name: scroll-driven-storytelling
description: Use when a website needs a scroll narrative, staged content reveal, chapter progression, or a clear mapping from page scroll and direct navigation to story beats.
metadata:
  version: "0.1.0"
  status: "validated"
  source: "authored-in-Tagomas/My-skills"
  maintainer: "Tagomas"
  last_reviewed: "2026-12-08"
---

# Scroll-driven Storytelling

## Purpose and boundaries

Own the narrative structure of a scroll experience: the sequence and purpose of story beats, their relation to real page content, progress intervals, entry/exit meaning, direct navigation, and accessibility requirements.

This Skill decides **what each scroll stage means and when it is reached**. It does not decide visual style (**Art Direction**), ink composition (**Chinese Ink Landscape Design**), camera poses or scene internals (**Three.js Scene Engineering**), shader behavior (**WebGL / GLSL Shader**), or the animation code/timing (**GSAP Cinematic Motion**). It does not implement a smooth-scroll library or framework.

Scroll is a user-controlled way to move through content. Do not hijack input, force a fixed scroll speed, or hide essential content behind a cinematic sequence.

## Use when

Use when a site needs chapters, staged reveals, a scroll-linked narrative, a journey from an opening scene into content, or a story map to hand to an animation/scene team.

Do not use for simple page navigation with no narrative relationship, a purely visual animation review, or implementing GSAP/ScrollTrigger behavior. If goals, audience, or content order are unknown, record them as open inputs rather than inventing the story.

## Inputs and outputs

### Required inputs

- Audience, purpose, desired visitor understanding, content inventory, and required content order.
- Existing page sections/anchors and relevant scene or layout constraints.
- Available inputs: native scroll, links/buttons, touch, keyboard, and any approved animation controls.
- User preferences and accessibility requirements, including prefers-reduced-motion.
- Constraints on scroll length, mobile layout, and whether the experience must work without scripting.

### Produce

A story map with one row per stage, including:

| Field | Meaning |
|---|---|
| Stage ID | Stable, unique identifier; use it as the handoff label |
| Narrative purpose | What the visitor should understand or feel here |
| Content | Existing text, image, or section revealed/emphasized; do not invent private biography |
| Anchor | Directly navigable page target |
| Progress range | Approximate normalized start/end within the journey; 0–1 overall |
| Entry and exit | What changes at the boundary and what remains readable |
| Reverse behavior | What returns when the user scrolls backward |
| Access path | Native scroll, click/tap link, keyboard, and reduced-motion alternative |
| Open decision | Stage names, pace, order, or visual changes needing owner approval |

Also provide a concise handoff to **GSAP Cinematic Motion** and **Three.js Scene Engineering**. Handoff data describes narrative progress only; it does not prescribe camera transforms or animation implementation.

## Procedure

1. **Clarify the story outcome.** State the visitor, purpose, and what the visitor should understand by the end. Separate required content from decorative emphasis.
2. **Inventory the real content.** List existing sections and anchors in their actual reading order. Keep unpublished/private facts out of the map. Mark missing content or disputed ordering as Open.
3. **Propose beats, not assumptions.** Group sections into a small number of meaningful stages. Give each a stable ID and a sentence describing its narrative role. Label any inferred sequence or title as **Proposed** until the site owner approves it.
4. **Map progress to content.** Define one overall normalized progress signal from 0 to 1 and approximate stage intervals. Use real sections and viewport relationships to determine boundaries; do not hard-code pixel distances before the layout is known. Give boundaries enough separation that nearby beats do not flicker or overlap unpredictably.
5. **Define reversible states.** Derive visible emphasis from current progress/stage. Scrolling backward must restore the prior state. Avoid one-shot callbacks that permanently delete, reorder, or mutate content.
6. **Keep the page navigable.** Preserve native document order and make every essential paragraph, photo, link, and section reachable without completing the full cinematic journey. Provide visible anchor navigation and a clear enter/skip route; a click should lead to the same destination as ordinary scrolling.
7. **Keep motion optional.** With prefers-reduced-motion: reduce, remove non-essential scroll-linked camera travel and parallax, and provide a stable view with direct links to the same content. Consider an explicit site motion toggle for users who want to disable motion independently of system settings. Do not treat a reduced-motion branch as a complete accessibility audit.
8. **Respect devices and input.** Native scroll must remain usable with touch, keyboard, assistive technology, and browser scroll restoration. Do not require hover, drag, or a specific scroll speed. On a narrow viewport, adjust the progress ranges and visual emphasis while retaining every stage and content item.
9. **Write the handoff contract.** Give GSAP Cinematic Motion the approved stage IDs, order, anchors, boundaries, progress intervals, reversibility, and reduced-motion behavior. It chooses timeline/ScrollTrigger mechanics. Give Three.js Scene Engineering only the spatial constraints or requested scene states; it chooses camera path and scene architecture.
10. **Review pacing and content reachability.** Walk the map forward, backward, and by direct anchor. Confirm each stage adds meaning, no content is stranded between boundaries, and the journey still makes sense if motion is skipped or scripts fail.
11. **Validate with people and browsers.** Test the page at wide and narrow viewports, normal/reduced motion, forward/reverse scroll, direct links, keyboard/touch, browser back/forward, and script or animation failure. Record observations; do not call a proposed map runtime-validated.

## Technical requirements and evidence labels

Use these terms precisely:

- **Verified against source** — the linked standard or documentation says what is claimed; it does not prove a design meets that standard.
- **User-tested** — a person tried the narrative and the observed result is recorded.
- **Runtime verified** — the integrated page behavior was tested in a named browser/device.
- **Recommendation** — a design choice, not a source requirement.
- **Unverified** — an assumption, proposed beat, or behavior that has not been tested.

### Documentation-verified as of 2026-12-08

- The W3C explains that WCAG 2.3.3, Animation from Interactions (Level AAA), allows users to disable non-essential animation triggered by interaction; its guidance specifically discusses extra movement caused by scrolling and recommends giving users a way to turn it off. This is an accessibility design reference, not a claim that following this Skill alone establishes WCAG conformance.
- MDN documents prefers-reduced-motion as the media feature for adapting animations and transitions to a user's system preference to reduce motion.

These sources support the accessibility guidance only. The narrative map itself remains a design recommendation until reviewed with the site owner and tested with visitors.

## Technical limits

- A stage map is not an animation timeline. Scroll progress ranges describe story structure; GSAP Cinematic Motion owns durations, easing, scrub smoothing, pinning, and implementation.
- A story map cannot create space, parallax, or reveal occluded scenery. Three.js Scene Engineering and the asset pipeline determine whether scene assets can support a requested beat.
- Fixed pixel boundaries rarely remain meaningful across viewport sizes. Keep stage boundaries content-relative or derived from measured layout, then test them at each target size.
- Scroll-driven emphasis can confuse visitors when content is hidden, jumps unexpectedly, or moves independently of their input. Preserve direct navigation and the stable reduced-motion path.
- Scroll restoration and browser history may put a visitor in the middle of a journey. Stage state must be derived from current scroll position, not only from an earlier entrance event.

## Acceptance case

**Scenario:** A quiet personal ink-garden site needs a five-part journey from the opening landscape into gallery, writing, diary, and contact content. Example labels such as arrival, approach, waterside, passage, and inner garden are proposals only; the site owner must approve the names and what each reveals.

**Pass criteria:**

- Each stage has a stable ID, narrative purpose, real content/anchor, approximate 0–1 interval, entry/exit meaning, and reverse behavior.
- Stage titles/order not supplied by the owner remain visibly marked Proposed/Open.
- Progress boundaries relate to actual content/layout, not invented fixed pixel distances.
- Scroll forward/reverse, direct section links, click/tap entry, keyboard and touch work without forced scrolling or scroll-jacking.
- All essential content remains available when motion is skipped, reduced, or scripting fails.
- Reduced motion bypasses non-essential camera/parallax movement and provides a stable view/direct links.
- The handoff to GSAP is limited to stage IDs/progress semantics; the scene handoff does not prescribe camera poses or shader code.
- The plan distinguishes accessibility-source guidance from user/runtime evidence; no browser or user test is claimed unless it happened.

## Validation record

A no-guidance baseline proposed five progressive reveals and kept the page content in normal document flow, but did not fully specify stage contracts, progress boundaries, reversible state, or the implementation handoff. Applying this guide to the same personal ink-garden journey produced five clearly marked proposed stages, each with a narrative purpose and placeholder progress interval. The plan deferred final order and boundaries until the real content inventory and layout are approved, derived state from normalized progress for reverse scrolling, retained direct section anchors and a shared native-scroll destination for the enter link, and provided a stable reduced-motion/no-script route. GSAP receives only approved stage IDs and progress semantics; Three.js receives spatial constraints, not camera instructions.

**Result:** Pass for guided narrative-planning/review. Final stage names/order and layout boundaries remain Open; no visitors, browser, or runtime were tested, so those outcomes remain Unverified.

## Relationships and handoffs

- **Art Direction** is the visual decision authority; this Skill contributes story order and visitor comprehension only.
- **GSAP Cinematic Motion** implements approved stage progress with timelines and ScrollTrigger; this Skill does not prescribe its API settings.
- **Three.js Scene Engineering** owns camera rig, scene graph, depth, rendering, and lifecycle; this Skill does not position or move the camera.
- **WebGL / GLSL Shader** owns custom GPU effects. **Visual Asset Pipeline** supplies registered scene assets.
- **Website Build Workflow** (planned in a later batch) can orchestrate when this story map is approved and handed off; it does not replace narrative decisions.

## Dependencies, origin, and maintenance

- **Packages:** none. This Skill does not require GSAP, Three.js, or a framework.
- **External tools:** a browser and visitor review are needed for user/runtime validation; none are included.
- **Scripts/assets/network:** none included. Source links require network access when consulted.
- **Origin and license:** Original guidance authored for Tagomas/My-skills; no upstream prose or code copied. The repository has no declared license for this file; no reuse license is granted by this file.
- **Official sources reviewed 2026-12-08:** [W3C Understanding WCAG 2.3.3: Animation from Interactions (Level AAA)](https://www.w3.org/WAI/WCAG21/Understanding/animation-from-interactions), [MDN media queries for accessibility](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Media_queries/Using_for_accessibility).
- **Version:** 0.1.0. **Status:** validated for guided narrative-planning/review only; no visitor study or browser runtime test was run. **Maintainer:** Tagomas.
