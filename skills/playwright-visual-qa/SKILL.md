---
name: playwright-visual-qa
description: Use when a website needs reproducible Playwright visual acceptance, responsive and interaction checks, screenshot comparisons, browser evidence, or a scoped motion and accessibility smoke test.
metadata:
  version: "0.1.0"
  status: "validated"
  source: "authored-in-Tagomas/My-skills"
  maintainer: "Tagomas"
  last_reviewed: "2026-12-08"
---

# Playwright Visual QA

## Purpose and boundaries

Own the browser-based visual QA plan and evidence: test matrix, repeatable browser states, screenshots and visual comparisons, interaction checks, console/network findings, accessibility smoke checks, failure triage, and an evidence-based report.

This Skill verifies a product against already approved design and behavior criteria. It does not decide what the page should look like (**Art Direction**), implement/fix the page, set project-wide acceptance thresholds, or orchestrate every project stage (**Website Build Workflow**, planned separately). It is distinct from the existing **Playwright CLI** guide: that guide documents command syntax; this Skill defines what to test, how to make the test reproducible, and how to report what actually happened.

Do not claim visual acceptance from a screenshot alone, an automated test pass alone, or a browser that was never launched.

## Use when

Use when a website needs visual regression checks, browser-based review, responsive QA, interaction acceptance, motion and reduced-motion checks, or a final evidence report.

Do not use for pure design ideation, API-only unit testing, implementing website features, or asserting cross-browser compatibility when only one browser was exercised. If the candidate build, acceptance criteria, access state, test account, or target environments are unknown, list them as blockers/Open inputs.

## Inputs and outputs

### Required inputs

- Candidate URL/build identifier and environment, including seeded data or fixtures.
- Approved acceptance criteria, expected states, known limitations, and test account/credentials authorized for QA.
- Target browser/device matrix, viewport sizes, orientation, and whether each target is real hardware or emulation.
- Approved screenshot baseline or decision whether first-run images are review candidates only.
- Motion, accessibility, privacy, and performance requirements; thresholds must be supplied or explicitly left Open.

### Produce

1. A risk-based browser/device/viewport test matrix.
2. A reproducible case list with preconditions, actions, expected result, and pass/fail evidence.
3. Screenshot set or visual diff with baseline provenance and any intentional masks/animations.
4. Interaction, reduced-motion, keyboard/role, console, and network findings.
5. Performance findings with method, environment, sample interval, and unsupported metrics clearly marked.
6. A defect report with severity, reproduction steps, evidence link, owner/next action if known, and **Verified / Unverified** state.
7. A concise summary separating tests run, tests failed, tests not run, and accepted risks.

## Procedure

1. **Confirm the candidate.** Record URL, build/commit, environment, browser version, viewport, device/emulation, and data state. Verify that QA has authorized test credentials. Never put real passwords, tokens, private mail, or session state into screenshots, reports, committed fixtures, or trace artifacts.
2. **Turn requirements into observable cases.** For each approved criterion, write a precondition, user action, expected result, and evidence to capture. Do not invent pass thresholds. Mark missing acceptance criteria or test data Open.
3. **Choose a risk-based matrix.** Include the user-specified browsers/devices. At minimum consider a wide desktop, narrow mobile viewport, landscape/orientation when relevant, and a real target phone for touch/performance if one is available. Label emulation as emulation; it is not a real-device result. Claim only the browser/device combinations actually tested.
4. **Stabilize the test state.** Fix viewport, device scale factor, locale, color scheme, reduced-motion preference, seeded content, scroll position, and authentication state. Wait for the page's meaningful readiness (fonts and required images decoded, data loaded, layout settled) rather than sleeping an arbitrary duration. For motion, record the progress/state being captured. Do not disable motion in an interaction test simply to stabilize it.
5. **Capture a reviewable baseline.** Take named page and element screenshots at agreed states, such as entry, section boundaries, photo expansion, gated content response, and contact form. Record browser, OS, viewport, DPR, build and state beside each image. A first-run screenshot is a proposed baseline until a human reviews it.
6. **Compare visual output carefully.** Use Playwright Test screenshot assertions only when the project uses that runner and the baseline has been reviewed. Keep baseline capture and comparison environments consistent; browser, OS, fonts, hardware and rendering mode can change pixels. Set diff tolerance for a documented reason. Mask only known volatile data; do not mask a target component or hide an unexplained discrepancy. Review both the diff and actual/expected images before updating a baseline.
7. **Exercise behavior, not just appearance.** Test forward and reverse scrolling, enter/navigation links, keyboard focus and activation, touch flows, gallery open/close, password wrong/correct behavior with authorized fixtures, and contact submission path. Confirm required content remains reachable without animation and that state returns correctly after reverse navigation.
8. **Check responsive and reduced-motion states.** Test approved breakpoints and orientation; inspect overflow, clipping, text wrapping, hit targets, overlays and image crop. Emulate prefers-reduced-motion and verify the intended reduced state, direct content access, and keyboard use. Automated role locators can check semantics and names; they do not prove full accessibility conformance.
9. **Review browser evidence.** Collect page errors, console errors/warnings, failed requests, relevant status codes and screenshots. Use a Playwright trace for difficult or intermittent failures; inspect action timing, DOM snapshots, screenshots, console and network evidence. Remove or redact sensitive storage, headers, query parameters, traces and video before sharing.
10. **Measure performance honestly.** Agree on the target frame-time/FPS budget and sampling window before pass/fail. Record browser, build, device, viewport, scene/effect state, duration, and tool. Playwright screenshots/traces do not by themselves establish GPU time or a representative real-device FPS result. Use an external profiler or actual target device when required; mark GPU measurement unavailable when unsupported and never infer GPU time from FPS.
11. **Triage and report.** Classify findings by impact (blocker, major, minor, observation) using project criteria; if no severity contract exists, label the severity provisional. Each failure includes exact reproduction steps and evidence. Keep unrun tests, environment blockers and flaky results explicit.
12. **Re-run changed cases.** After a fix, rerun the failed case and related viewport/browser states; recapture and review diffs. Update visual baselines only after an intentional design change is approved. Preserve the original failed evidence when useful for comparison.

## Technical requirements and evidence labels

Use these labels:

- **Verified against docs** — linked Playwright documentation supports the API claim, but it does not mean the project ran.
- **Executed** — the browser action/test ran; record the browser/version, build, viewport/device, and result.
- **Visual reviewed** — a human inspected the actual screenshot/diff and decided whether the change is intended.
- **Measured** — a named tool measured the metric during a stated interval on a stated device.
- **Unverified** — not run, unavailable, or inferred without evidence.

A test counts as passed only when its expected result and actual observed result match. A skipped or blocked test is not a pass.

### Documentation-verified as of 2026-12-08

- Playwright documents page, full-page, and element screenshots. Playwright Test's screenshot comparison can generate and compare reference images; its documentation warns that rendering varies by OS, browser/version, settings, hardware, power state, and headless mode, so comparison environments should be controlled.
- Playwright Trace Viewer can expose actions, before/action/after DOM snapshots, screenshots, console output, network requests, and test metadata for recorded traces.
- Playwright supports viewport/device emulation and media emulation such as reduced motion. Emulation should be reported as such, not described as a real mobile-device test.
- Playwright role locators reflect roles and accessible names to help exercise controls. Its documentation explicitly says role locators do not replace accessibility audits or conformance testing.
- Web-first assertions retry conditions until success or timeout; use them to wait for observable page state rather than fixed sleeps where applicable.

These are documentation checks only. No test suite, browser, project, or visual baseline was run for this Skill.

## Technical limits

- Screenshot diffs detect pixel changes, not whether the visual change is good, intentional, accessible, or consistent with the approved design.
- Browser/device emulation does not reproduce all real hardware, GPU, touch, battery, font rasterization, or browser-chrome behavior.
- A Playwright test can pass while a user-visible defect remains if the assertions are weak or the wrong state is captured. Include human screenshot review for visual acceptance.
- Automated role/label checks are an accessibility smoke check, not a complete WCAG audit or assistive-technology test.
- Trace/video artifacts may contain private content, passwords, tokens, URL parameters, and user data. Redact before storage or sharing and follow the project's data-retention policy.
- Performance depends on browser, hardware, power state, build, scene complexity, and measurement tool. No universal frame-rate threshold is set here.
- GPU time is not exposed by ordinary screenshot or trace output; GPU timing requires a supported external measurement path and may be unavailable.

## Acceptance case

**Scenario:** A personal ink-landscape site has a camera journey, reduced-motion mode, responsive photo timeline, password-gated diary, and email contact area.

**Pass criteria:**

- Matrix records the tested browser/build, at least wide and narrow viewports, emulation versus real-device status, and any missing targets as Open.
- Screenshots are named by page state and viewport; the baseline is explicitly proposed or approved; motion screenshots record progress/state.
- Cases exercise forward/reverse journey, direct entry, keyboard/touch navigation, gallery interaction, password success/failure, and contact flow without exposing secrets.
- Reduced-motion tests verify stable content access; role/label smoke checks are not described as a full accessibility audit.
- Console/network errors are recorded; a trace is attached for an intermittent interaction and sanitized before sharing.
- FPS/frame-time pass criteria are stated only when the project has supplied a threshold and measurement setup. GPU time is reported only when an external supported tool measured it.
- The report separates passed, failed, blocked, and unrun checks, and includes actual screenshot evidence plus human review.
- No cross-browser, real-device, performance, or visual-acceptance claim exceeds the environments and evidence actually used.

## Validation record

A no-guidance baseline covered screenshots, interaction, reduced motion, console/network errors, and performance observations, but left the browser/device matrix, reproducible state, approved screenshot baseline, explicit outcomes, defect severity, and evidence limits underspecified. Applying this guide to the same ink-landscape site produced named cases for initial view, forward/reverse journey, keyboard/touch entry, reduced motion, photo timeline layouts, authorized password outcomes, contact flow, resource errors, and performance observation. It kept target browsers, real-device availability, approved baselines, and pass thresholds Open until supplied; it also separated emulation from hardware, used traces/screenshots as evidence, redacted credentials and personal data, and prohibited GPU inference from FPS.

**Result:** Pass for guided QA-planning/review. No browser was launched, no project was tested, and no screenshot or performance metric was collected; actual browser, accessibility, visual, and performance results remain Unverified.

## Relationships and handoffs

- **Website Build Workflow** (planned separately) chooses the QA stage, approval gate, and who reviews results; this Skill defines the QA procedure and report.
- **Playwright CLI** documents command-line automation syntax; use it as a narrow tool reference when that CLI is selected. This Skill does not duplicate its command catalog.
- **Art Direction** provides approved visual criteria. **Chinese Ink Landscape Design** informs ink-specific details. The QA reviewer reports deviations without changing the design direction.
- **Three.js Scene Engineering**, **WebGL / GLSL Shader**, **GSAP Cinematic Motion**, and **Scroll-driven Storytelling** provide behavior/acceptance inputs; QA verifies their integrated result but does not implement those systems.
- External accessibility scanners and GPU profilers may supplement the checks, but they are optional tools, not included dependencies.

## Dependencies, origin, and maintenance

- **Packages:** Playwright Test or the selected Playwright automation interface is external; no package is bundled or installed by this Skill. The existing Playwright CLI guide is an optional command reference.
- **External tools:** target browsers/devices are required for runtime evidence. Accessibility scanners and GPU profilers are optional external tools; availability varies by project.
- **Scripts/assets/network:** no test code, browser binaries, screenshots, or helper scripts are included. Official documentation requires network access when consulted.
- **Origin and license:** Original guidance authored for Tagomas/My-skills; no upstream prose or code copied. The repository has no declared license for this file; no reuse license is granted by this file.
- **Official sources reviewed 2026-12-08:** [Playwright screenshots](https://playwright.dev/docs/screenshots), [Playwright visual comparisons](https://playwright.dev/docs/test-snapshots), [Playwright emulation](https://playwright.dev/docs/emulation), [Playwright Trace Viewer](https://playwright.dev/docs/trace-viewer), [Playwright locators and role locators](https://playwright.dev/docs/locators), [Playwright assertions](https://playwright.dev/docs/test-assertions).
- **Version:** 0.1.0. **Status:** validated for guided QA-planning/review only; no browser or project was runtime-tested. **Maintainer:** Tagomas.
