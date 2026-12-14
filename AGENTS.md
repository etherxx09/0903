# TIANYA repository instructions for coding agents

This repository is not a generic café website. The original TIANYA artwork, scene decisions, Typography Lab and existing interaction logic are authoritative.

## Mandatory reading before visual or UI work

Read these files in full:
1. design/DESIGN.md
2. design/REFERENCES.md
3. design/ASSET_BIBLE.md
4. design/STYLE_LOCK.md
5. design/UIUX_SPEC.md
6. design/CODEX_V18_EXECUTION.md
7. tianya-v17/V17.md
8. .agents/skills/tianya-art-direction/SKILL.md

For any illustration, image, material, paper, food, scene or motion task, explicitly use the tianya-art-direction skill.

## Non-negotiable rules

- Never invent or replace the Kopitiam environment.
- Never use a full AI-generated café or website image as the TIANYA design.
- Original artwork is the source of truth. New art may only fill a verified gap and must pass creator review.
- Preserve the original multiple-table environment, yellow dotted tablecloths, wooden chairs, warm yellow walls, teal windows, pink striped columns, rear counter/display, ceiling fans and spatial depth.
- Preserve the main 16:9, approximately 35-degree oblique tabletop.
- Preserve the five-object architecture: Kopi near-left, Teh near-right, toast + soft-boiled egg as one plate group farther across, condensed milk and evaporated milk as auxiliary objects.
- Keep the Kit / loose paper material at lower-left, casually placed and integrated with the tabletop.
- Keep persistent order at lower-right. The receipt must be a paper artefact in the tabletop world, not a detached generic modal or dashboard.
- Keep menu, order state, receipt, Kit and co-reading functions distinct.
- Use the approved TIANYA Typography Lab / Round 04 system: B and C as primary commercial / product-print identities, A for reading, D for occasional handwriting.
- Do not substitute generic handwritten, typewriter, vintage serif or geometric display fonts.
- Preserve all eight acts, existing state and order logic, all 15 supported order combinations, Teh interaction, five-layer theatre, consumption / clearing, archive and co-reading behavior.
- Preserve existing browser storage keys and user data. Never clear or migrate data without approval.
- Do not add new architecture, people, props, menu items, prices, labels, flowers, stamps, ribbons, wax seals or generic vintage decorations without source evidence and creator approval.
- Do not add a generic header, nav, floating CTA pills, tutorial bubbles, dashboard cards or modal overlays unless already approved.
- Do not commit third-party screenshots or copyrighted reference imagery unless rights permit.

## Required visual workflow

1. Inspect original source artwork, editable sources, manifests and current browser implementation.
2. Capture the current browser state before editing.
3. Identify the exact approved source asset and reference principles relevant to the change.
4. State the intended visual delta in position, scale, crop, overlap, material, type, state and responsive behavior.
5. If a new asset is needed, prove the gap, create one pilot, compare it to the source master and wait for creator approval.
6. Implement using editable image layers and real HTML / CSS / SVG text and controls. Never flatten the page into a generated image.
7. Preserve the existing state/data model.
8. Run existing build and regression tests.
9. Capture and inspect browser screenshots at desktop, portrait and landscape sizes.
10. Report exact files changed, source assets used, actual tests run and unresolved issues.

A successful build is not visual acceptance. A pretty generic café picture is not TIANYA.
