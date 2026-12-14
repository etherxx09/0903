# TIANYA — Design System

Status: V1.8 creator-direction correction. This document supersedes any generic café / vintage-web interpretation. It does not authorize changes to approved artwork, narrative or interactions.

## 1. What TIANYA is

**TIANYA is a contemporary digital interpretation of 20th-century Nanyang Chinese commercial print culture, experienced through one lived-in Singapore Kopitiam.**

It is not a generic retro café website, a restaurant ordering app, a souvenir shop, or a new AI-imagined café.

The experience should feel like the visitor has entered the existing illustrated Kopitiam and is discovering its food, people, printed matter and histories through the objects already belonging to that place.

The central design challenge is to make the existing artwork and the interactive system feel like one authored work.

## 2. Absolute source hierarchy

1. Original TIANYA artwork, approved scene masters and editable source files.
2. Creator-approved storyboards, scene architecture, typography experiments and interaction decisions.
3. Existing V1.7 implementation and its working state / order logic.
4. This design system and the reference study.
5. New experiments, only after creator review.

External websites are research references for specific techniques. They are not visual masters.

Do not generate a replacement café, replacement tabletop, replacement food illustration, replacement character or replacement typography when a TIANYA source exists.

## 3. Spatial identity — one continuous Kopitiam

The Kopitiam is a real, narrow, lived-in place with connected spatial depth. Preserve the established environment:
- multiple oval dining tables, not one generic circular hero table;
- yellow tablecloths with the original dotted pattern;
- wooden chairs;
- warm pale-yellow walls;
- teal / blue-green windows and frames;
- pink striped beams and columns;
- the existing rear counter, display and work area;
- ceiling fans and the original ceiling rhythm;
- warm floor and the original perspective / depth;
- people and background activity only where present in the approved environment artwork.

The approved room artwork is the spatial authority. Do not add a new chef, waiter, customers, plants, signage, furniture, architecture or decorative objects merely to make the image feel fuller.

The eight acts should feel like camera changes, object interactions and narrative developments within this continuous Kopitiam—not eight unrelated web pages.

## 4. Main tabletop — approved spatial composition

The main tabletop is a 16:9, approximately 35-degree oblique scene. Preserve the source table camera and its perspective.

Five-object architecture:
1. Kopi — separate object, near-left.
2. Teh — separate object, near-right.
3. Condensed milk — auxiliary object.
4. Evaporated milk — auxiliary object.
5. Toast + soft-boiled egg — one plate group, farther across the table.

The persistent order indicator belongs at the lower-right of the tabletop composition.

The Kit / paper material belongs at the lower-left, casually placed and partly integrated with the table edge / other papers. It must feel like something left on the table, not a toolbar, navigation bar or large product-card cover.

Keep the composition asymmetrical and lived-in. Use object scale, overlap, table perspective and contact to create a believable tabletop. Do not evenly distribute five isolated cutouts around a blank ellipse.

Do not change the five-object architecture, source object identities, approved hotspot geometry or order-state model while doing visual refinement.

## 5. Typography and print identity

The typographic direction is:

**20th Century Commercial Print Culture — A Contemporary Nanyang Interpretation.**

Use the existing TIANYA Typography Lab / Round 04 decisions as the authority:
- B — narrow commercial display lettering;
- C — product / packaging print lettering;
- A — reading text;
- D — everyday handwriting for authentic notes, order marks and informal annotations.

B and C are the primary visual identity. A supports sustained reading. D is an occasional human trace, not the default interface font.

Use the actual approved glyphs, SVGs, font files and placement rules from the typography work. Do not substitute generic handwritten fonts, generic vintage serif headings, modern geometric display fonts or an arbitrary font pairing.

The interface should have the restraint and hierarchy of a carefully art-directed printed publication: commercial, editorial, materially specific and rooted in Nanyang everyday culture.

Do not use:
- oversized generic handwritten headings;
- fake Chinese lettering generated inside images;
- random bilingual labels;
- heavy logo-like display typography;
- generic "old-time café" typography;
- decorative type that reduces reading clarity.

## 6. Colour, drawing and material

Original artwork is the colour and drawing authority. Preserve its actual colour relationships, proportions, irregularities, linework, pencil / paint marks and texture.

Do not impose a global colour grade, grain filter, blur or paper overlay on all artwork. The existing source already has its own material quality.

New interface paper may use the approved project paper / ink / print tokens, but it must not recolour the illustrations.

Do not add:
- fake sepia;
- generic distressed-paper filters;
- random vintage stamps;
- decorative flowers, ribbons, wax seals or badges;
- unrelated cream cards with generic drop shadows;
- glossy 3D, photorealistic cutouts or flat vector replacement illustrations.

Paper, ceramic, metal, food, fabric and wood should retain their distinct source treatment. Use only the material details supported by original artwork or approved research.

## 7. Interface principles

The interface is part of the illustrated space and printed culture—not a generic application shell placed on top.

- Keep the scene as the main visual experience.
- Use contextual, object-anchored interactions.
- Use typography and printed matter for hierarchy.
- Use restrained controls that do not compete with the artwork.
- Preserve the existing narrative and interaction model.
- Keep menu, order, receipt, Kit and reading functions distinct.
- Avoid generic dashboard cards, detached floating panels, large modal overlays and decorative UI chrome.

## 8. Motion

Motion should express an action in the Kopitiam:
- approaching, placing, picking up, opening, unfolding, reading, pouring, consuming, clearing and returning.

Do not add decorative motion just to make the page feel modern. Motion must preserve object identity, camera, contact, weight and spatial continuity.

## 9. Responsive design

Desktop, tablet and mobile are views of the same Kopitiam, not separate design concepts.

Recompose the actual scene for each viewport while preserving the relationships between the table, food, Kit, receipt and interaction points.

Do not turn the mobile experience into a small banner followed by generic cards.

## 10. What a high-fidelity deliverable means

A high-fidelity design is not a newly generated image that resembles a café.

It must:
- use the actual approved TIANYA artwork;
- preserve the approved spatial composition;
- use the actual typography direction and existing type assets;
- show correct object scale, layering, overlap and contact;
- include the real UI hierarchy and object states;
- be inspectable at the target viewport;
- map to editable HTML / CSS / SVG / image layers and real interactions.

A flattened AI image is never a production-ready website design.
