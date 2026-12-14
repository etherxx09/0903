# TIANYA V1.8 — Codex High-Fidelity Production Brief

This is an implementation brief, not a request to invent a new café or produce another mood board.

## 1. The task has been clarified

The previous generated café concept is rejected and must not be used as a visual reference, asset or design direction.

The required result is a high-fidelity TIANYA website composition built from the existing source artwork, approved typography, existing scene structure and working V1.7 interaction model.

**Do not generate a replacement website image. Do not redesign the Kopitiam. Do not use a generic vintage café template.**

## 2. Mandatory reading

Read:
- \`AGENTS.md\`
- \`.agents/skills/tianya-art-direction/SKILL.md\`
- \`design/DESIGN.md\`
- \`design/REFERENCES.md\`
- \`design/ASSET_BIBLE.md\`
- \`design/STYLE_LOCK.md\`
- \`design/UIUX_SPEC.md\`
- \`tianya-v17/V17.md\`

Use the tianya-art-direction skill. Generic UI skills may help with code quality, but must not override TIANYA's approved art direction.

## 3. Source lock — inspect actual files first

Use the existing V1.7 source and original assets:
- \`room.webp\`
- \`table.webp\`
- \`menu.webp\`
- \`kopi.webp\`
- \`teh.webp\`
- \`toast0.webp\`
- \`egg0.webp\`
- existing milk assets
- \`arm.webp\`
- existing approach / service / scene assets

Inspect the original ZIP, editable sources, asset manifest, scene graph and typography package. Reconcile file counts and roles before modifying assets.

The original environment must remain recognizable: multiple oval tables, yellow dotted cloth, wood chairs, warm yellow walls, teal windows, pink striped columns, rear counter/display, ceiling fans and the original narrow spatial depth.

The original art is authoritative. Do not regenerate or replace it with AI.

## 4. Exact tabletop composition

Build the high-fidelity scene around the existing 16:9, approximately 35-degree oblique tabletop.

Keep the approved five-object architecture:
- Kopi near-left;
- Teh near-right;
- toast + soft-boiled egg as one plate group farther across the table;
- condensed milk and evaporated milk as auxiliary objects.

Persistent order stays lower-right.

Kit / paper material stays lower-left, casually placed and naturally integrated with the tabletop. It is not a toolbar, souvenir book cover, giant product card or floating navigation.

The receipt is a paper artefact integrated into the same tabletop composition. It is not a centered generic modal, checklist clipboard, floating dashboard or independent panel detached from the table.

Keep menu, receipt, persistent order, Kit and co-reading functions distinct.

## 5. Typography lock

The approved direction is **20th Century Commercial Print Culture — A Contemporary Nanyang Interpretation**.

Use the actual TIANYA Typography Lab / Round 04 assets and rules:
- B: narrow commercial display;
- C: product / packaging print;
- A: reading text;
- D: everyday handwriting.

B and C are primary. A supports reading. D is used sparingly for authentic handwritten marks.

Do not substitute generic handwritten fonts, typewriter fonts, vintage serif templates, modern geometric display fonts or AI-generated lettering.

## 6. What to build — one complete high-fidelity screen

First inspect the current code, current browser state and all source assets. Then build one complete main-table state with:
- correct environment / scene context;
- correct table camera and dotted cloth;
- five-object composition and approved object positions;
- Kit at lower-left;
- receipt / persistent order integrated at lower-right;
- actual TIANYA typography;
- carefully designed paper edges, print rules, spacing and hierarchy;
- object-specific focus / selected states;
- readable content and restrained utility controls.

This must be an editable implementation using the actual source images as separate assets / layers and real HTML / CSS / SVG text and controls. Do not flatten the whole page into one image.

## 7. No invented visual content

Do not add:
- a new chef or waiter;
- extra customers or characters;
- new architecture, furniture or tableware;
- fake menu items, prices or bilingual labels;
- decorative flowers, ribbons, wax seals, stamps or generic vintage badges;
- a top navigation bar, tutorial bubbles or floating CTA pills unless already approved;
- unrelated stock images or AI café backgrounds.

If the scene needs more detail, inspect the original project research and asset sources. Record missing assets as candidates; do not invent them.

## 8. Image generation policy

Do not use image generation to create a full website screenshot or replace original artwork.

Only consider image generation for a specific missing, approved asset. Attach the actual TIANYA source master as a reference. Make one pilot only. Compare it at 100%, in-scene size and thumbnail size. Wait for creator approval before batch production.

If source-reference fidelity cannot be guaranteed, use existing artwork and editable composition instead.

## 9. Implementation and testing

- Preserve all eight acts, existing narrative, current state model and order logic.
- Preserve all 15 supported order combinations.
- Preserve menu, order, receipt mapping, Teh interaction, five-layer theatre, consumption / clearing and co-reading.
- Preserve browser storage keys and user data.
- Run existing build and regression tests.
- Capture before / after at 1440 × 900, 1024 × 768, 844 × 390 and 390 × 844.
- Inspect the actual browser render for composition, object contact, clipping, typography, hierarchy and responsive continuity.

## 10. Deliverables

Provide:
1. A working high-fidelity main-table implementation.
2. Desktop and mobile browser screenshots.
3. A before / after comparison.
4. A list of changed source files and components.
5. A source-to-asset map showing which original files were used.
6. A typography compliance check against Round 04.
7. Existing build / test results.
8. Any truly missing source asset, clearly identified.

Do not finish with another concept image or another planning report. Deliver the real screen, or report the exact blocker.
