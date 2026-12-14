---
name: tianya-art-direction
description: Mandatory art direction skill for TIANYA. Use whenever creating, editing, integrating or reviewing website visuals, illustrations, food objects, paper artefacts, typography, scenes or animation. Prevents generic café redesign and enforces the approved original artwork, tabletop composition and Nanyang commercial-print identity.
---

# TIANYA Art Direction

The project is a contemporary digital interpretation of 20th-century Nanyang Chinese commercial print culture, experienced through one existing illustrated Singapore Kopitiam. It is not a generic retro café website.

## Mandatory reading

Read in full:
- AGENTS.md
- design/DESIGN.md
- design/REFERENCES.md
- design/ASSET_BIBLE.md
- design/STYLE_LOCK.md
- design/UIUX_SPEC.md
- design/CODEX_V18_EXECUTION.md
- tianya-v17/V17.md

## Source artwork is authoritative

Inspect the actual files in tianya-v17/art/:
- room.webp — complete narrow, deep Kopitiam environment;
- table.webp — original tabletop perspective, dotted cloth, edge and paper relationship;
- menu.webp — original paper / menu object and hands;
- kopi.webp and teh.webp — approved cup identities;
- toast0.webp and egg0.webp — approved food and plate artwork;
- arm.webp — approved hand / arm drawing;
- approach.webp and scene8–scene11 / scene16 — supporting narrative and scene references.

Also inspect V1.7 browser screenshots, the original ZIP, editable sources, asset manifest and scene graph. Do not rely only on a text description or a generated reference image.

Never replace the original room, tabletop, cup, food, hands, character, typography or approved scene with a newly generated version.

## Spatial lock

The room must retain the multiple oval tables, yellow dotted cloths, wooden chairs, warm yellow walls, teal windows, pink striped columns / beams, rear counter / display, ceiling fans and original depth.

The main tabletop is 16:9 and approximately 35-degree oblique:
- Kopi near-left;
- Teh near-right;
- toast + soft-boiled egg as one plate group farther across;
- condensed milk and evaporated milk as auxiliary objects;
- persistent order lower-right;
- Kit / loose paper at lower-left, casually placed.

Preserve the five-object architecture, source identities, hotspot geometry and order state.

## Typography lock

The identity is 20th Century Commercial Print Culture — A Contemporary Nanyang Interpretation.

Use the TIANYA Typography Lab / Round 04 system:
- B — narrow commercial display;
- C — product / packaging print;
- A — reading;
- D — everyday handwriting.

B and C are primary. A supports reading. D is used sparingly. Use the actual approved glyphs / SVGs / font assets and placement rules. Never substitute generic handwritten, typewriter, vintage serif or modern geometric display fonts.

## Do not invent

Do not add a new café, chef, waiter, customers, furniture, plants, props, menu items, prices, bilingual labels, decorative flowers, stamps, ribbons, wax seals, fake paper distress or generic vintage decorations unless supported by original sources and creator-approved.

Do not add generic navigation bars, tutorial bubbles, floating CTA pills, dashboard cards or modal overlays unless already approved.

## Image generation

Image generation is allowed only for a specific, verified missing asset—not for the full website, café, table or replacement scene.

Before generation:
1. prove the asset is missing;
2. identify the exact master image;
3. attach the actual TIANYA master as reference;
4. specify what must remain unchanged;
5. create one pilot only;
6. compare it against the source and inside the real scene;
7. wait for creator approval before batch generation.

If the image tool cannot use the actual master reliably, do not generate. Use the existing artwork and editable composition.

## UI implementation

A high-fidelity screen must be an editable implementation:
- original image assets as separate layers;
- real HTML / CSS / SVG typography and controls;
- correct object scale, position, overlap and contact;
- actual object states and interactions;
- responsive composition of the same Kopitiam.

Never present a flattened AI image as the website design.

Preserve all eight acts, order behavior, 15 supported combinations, Teh interaction, five-layer theatre, consumption / clearing, archive, co-reading and browser storage.

## Quality gate

Inspect actual browser output at desktop, portrait and landscape sizes. Check source identity, camera, proportions, typography, material, layering, clipping, touch access and state behavior.

Report exact files changed, source assets used, tests actually run and remaining issues. A successful build is not visual acceptance.
