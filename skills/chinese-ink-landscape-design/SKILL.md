---
name: chinese-ink-landscape-design
description: Use when translating an approved brief or reference into the visual composition and layer plan of a Chinese ink or ink-and-color landscape.
metadata:
  version: "0.1.2"
  status: "validated"
  source: "authored-in-Tagomas/My-skills"
  maintainer: "Tagomas"
  last_reviewed: "2026-12-08"
---

# Chinese Ink Landscape Design

## Purpose and boundaries

Translate an approved art direction into Chinese ink landscape **visual language**: composition, tonal hierarchy, brush and wash character, negative space, motifs, and coherent depth planes.

This Skill describes what the scene should look like and what visual assets need to exist. It does not define a site's overall brand direction, implement animation or camera motion, author Three.js/WebGL code, or create/export production files.

## Use when

Use when a project asks for a Chinese ink, ink-and-color, literati landscape, or traditional garden scene and needs a visual brief or art/asset handoff.

Do not use for generic East Asian decoration, historical attribution, or motion implementation. If the project asks for a specific period, school, artist, or site-specific architecture, seek reliable sources and state uncertainty.

## Inputs and outputs

**Inputs:** approved Art Direction; supplied artwork/reference and rights status; scene purpose; composition/aspect targets; text-safe areas; content transitions; static versus animated requirements.

**Outputs:** a scene brief; composition map with focal and quiet zones; tonal/color roles; visual motif and exclusion list; ordered visual planes; asset handoff notes; source and uncertainty notes.

## Required scene-brief output

Return these fields in order:

1. **Brief requirements:** requested facts and their source; do not recast low-saturation color as monochrome.
2. **Composition map:** view/horizon, entry point, focal relationship, quiet/text-safe zones, and wide/narrow crop notes. Use normalized coordinates or a diagram when dimensions are available; mark them Open otherwise.
3. **Palette roles:** paper, ink values, and each approved accent role; identify missing values as Open and unapproved additions as Proposed.
4. **Visual planes:** ordered depth planes with the forms they contain and why they need separation.
5. **Continuity:** the painted form, wash, or spatial cue that connects to the next section.
6. **Living qualities (visual description only):** describe the appearance of mist, water, foliage, birds, or leaves if requested. Do not prescribe duration, speed, loop, trigger, keyframes, shader, or scroll mapping.
7. **Proposed details and exclusions:** distinguish recommendations from explicit requirements and list stock motifs intentionally excluded.
8. **Handoff and sources:** asset questions for Visual Asset Pipeline, behavior questions for motion/engineering Skills, reference links, rights status, and uncertainties.

## Procedure

1. **Read the lead direction first.** Keep its palette, mood, contrast, and whitespace. Do not re-open already approved art decisions.
2. **Study references as evidence, not templates.** Record visible features and source context separately from your design recommendations. Avoid claiming that one painting represents all Chinese landscape practice.
3. **Block composition before detail.** Identify horizon and view, visual entry point, focal landmark, foreground framing, water/void, and zones reserved for text. Use normalized coordinates or a simple diagram where useful. Check both wide and narrow crops.
4. **Set tonal and wash hierarchy.** Decide where the darkest, sharpest brushwork belongs and where distant forms soften. Use unpainted or lightly washed areas intentionally; do not fill all negative space with decoration.
5. **Select motifs from the brief.** Use requested forms such as mountains, bridge, water, rock, pine or bamboo. Avoid stock motifs (red sun, random pagoda, decorative seals) unless the brief calls for them.
6. **Describe color roles.** For ink-only work, define ink value and paper tone. For ink-and-color work, keep ink and paper dominant, then assign low-saturation accent roles from the approved direction. Do not silently turn “restrained color” into monochrome or saturated illustration.
7. **Plan visual planes.** Separate coherent far mountain, midground, foreground, mist/water and architecture/vegetation forms only where their composition or later movement needs independent control. Preserve alignment and brush continuity across cut planes.
8. **Hand off behavior.** State which forms may appear to move, but leave timing, camera, wave simulation, wind, and rendering mechanics to engineering/motion Skills. Keep live text and controls separate from painted pixels.
9. **Review and label.** Check crop, focal point, text legibility, continuity to adjacent sections, and accessibility. Mark each detail as brief requirement, source observation, recommendation, or open decision.

## Technical requirements and limits

- Favor coherent painted forms and atmospheric depth over geometric panels or generic decorative shapes.
- Preserve brush texture and tonal variation; do not ask for plastic 3D materials or generic particle fog.
- Layer only when the plane needs independent composition, parallax, occlusion, or animation. A layer list is a visual handoff, not proof that the scene is 3D.
- For motion, asset production, camera, and shader behavior, hand off to their owning Skills.
- Historical and cultural descriptions require a linked source; distinguish evidence from interpretation. References do not automatically grant image reuse rights.

## Acceptance case

**Scenario:** Design a hero and transition for the approved direction: warm paper; ink black, gray and gray-brown; restrained blue-green and pale ochre; layered distant mountains, mist, lake, a bridge positioned beside the water, rockery and bamboo/pine; generous calm space; continuous site sections. The scene should feel alive, but motion implementation belongs to other Skills.

**Pass:** Deliver all eight required scene-brief fields. Show at least three depth planes; preserve a title/text-safe area; name every approved low-saturation color role; state the bridge/water relation; carry a painted form or wash into the next section; describe desired natural appearance without timing, speed, loop or trigger; label details absent from the brief as Proposed.

## Relationship to existing Skills

- [Art Direction](../art-direction/SKILL.md) owns the single project-wide visual system; this Skill specializes in landscape visual grammar.
- [Visual Asset Pipeline](../visual-asset-pipeline/SKILL.md) turns the plane plan into deliverable files and a manifest.
- [MengTo Ink landscape reveal](../mengto-ink/animate-ink-landscapes/SKILL.md) and [ink-on-scroll](../mengto-ink/paint-ink-on-scroll/SKILL.md) are focused reveal techniques, not substitutes for the full scene composition.
- Three.js, GLSL, and GSAP Skills own rendering and motion implementation when available.

## Validation record

- 2026-12-08: acceptance scenario exercised in a guided review; all eight fields, approved accent roles, four visual planes, bridge/water relationship, section continuity, proposal labeling, and separation from motion mechanics passed. This validates the scene-brief guidance, not a rendered scene.

## Sources and maintenance

- Source: authored in Tagomas/My-skills; no upstream text copied.
- Format: [Agent Skills specification](https://agentskills.io/specification).
- Visual reference notes: Smithsonian National Museum of Asian Art records describe, for example, foreground brushwork contrasted with diffuse layered washes in the Li-Guo tradition, and blank water/atmosphere used as visual space in specific works. These are examples, not universal rules: [Clearing autumn skies](https://asia.si.edu/explore-art-culture/collections/search/edanmdm%3Afsg_F1916.538/) and [Seeking a line of poetry by a spring stream](https://asia.si.edu/explore-art-culture/collections/search/edanmdm%3Afsg_F1989.3/).
- License: no repository-wide license is declared; no reuse license is granted by this file. Do not reuse reference images without checking their rights.
- Version: 0.1.2. The scene-brief output contract was clarified after an application review; increment for material changes to the visual handoff contract.
- Maintainer: Tagomas. Reviewed: 2026-12-08.
- Dependencies: none. Sources support example descriptions; they do not validate artistic quality.
