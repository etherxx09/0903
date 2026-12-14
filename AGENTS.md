# TIANYA repository instructions for coding agents

Before any visual, UI or interaction work, read these files in full:

1. \`design/DESIGN.md\`
2. \`design/REFERENCES.md\`
3. \`design/ASSET_BIBLE.md\`
4. \`design/STYLE_LOCK.md\`
5. \`design/UIUX_SPEC.md\`
6. \`tianya-v17/V17.md\)

When working on illustration, image generation, visual refinement, paper/food assets, scene art or motion, explicitly invoke the repository skill \`tianya-art-direction\` from \`.agents/skills/tianya-art-direction/SKILL.md\`.

## Non-negotiable project rules

- Work from the existing V1.7 source and approved artwork. Do not replace the project with a new template or a flattened AI-generated page image.
- The existing TIANYA artwork and approved creative decisions are authoritative. External references are technique references only.
- Preserve the eight-act narrative, existing order behavior, all 15 supported order combinations, food states, archive and co-reading behavior.
- Preserve existing browser storage keys, including \`tianya3\` and \`tianya.paper.16\`. Do not clear or migrate user data without explicit approval.
- Do not rewrite approved narrative text or replace source artwork without explicit creator approval.
- Do not add a UI framework or animation dependency without identifying the specific problem it solves and checking the existing stack first.
- Do not claim that a reference has been studied merely because its URL was opened. Follow the reference-to-implementation protocol in \`design/REFERENCES.md\`.
- Do not commit third-party reference screenshots or copyrighted source imagery into this public repository unless rights permit. Local captures belong in \`design/reference-captures/\` and should be gitignored.
- Do not generate interface text inside raster images. Use HTML/SVG for readable, accessible text.
- Do not move the Kit, receipt or other tabletop objects into unrelated mobile card stacks.

## Required workflow for visual changes

1. Inspect the existing source component and current browser render before editing.
2. Identify the exact reference card(s), design rule(s), and UIUX state this task addresses.
3. State the intended visual delta in concrete terms (position, scale, overlap, crop, material, state, motion and responsive behavior).
4. Check the candidate artwork against \`design/STYLE_LOCK.md\` before integrating it.
5. Implement only the scoped change while preserving the current data/state model.
6. Run the project's existing build and test commands before adding a new test stack.
7. Capture before/after browser screenshots at the affected viewports.
8. Inspect the rendered result, not just the source code. Check hierarchy, clipping, overlaps, object contact, legibility, style consistency and mobile restaging.
9. Report the files changed, references applied, actual tests run, screenshots produced and remaining uncertainties.

## First V1.8 visual scope

Prioritize in this order:
1. Main tabletop composition and object hierarchy.
2. Kit / corner paper as a physical object in the scene.
3. Order receipt integrated into the tabletop.
4. Menu and food illustration treatment.
5. One representative serving sequence.
6. Responsive restaging of the same spatial experience.

Do not redesign all eight acts before the main tabletop, Kit and receipt states are visually reviewed.
