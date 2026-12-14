# TIANYA — UI/UX Scene Specification

Status: V1.8 creator-direction correction. Preserve the eight-act narrative, existing state model and all approved interactions. This document defines the first high-fidelity visual pass; it does not authorize a new story or new restaurant.

## 1. Experience model

The visitor is inside one continuous illustrated Singapore Kopitiam. The eight acts are changes of camera, object focus, interaction and narrative state within the same place.

Do not design eight disconnected pages with a common header. Do not turn the experience into a restaurant ordering dashboard.

The original room and table artwork remain the spatial foundation. The interface should feel embedded in the illustration and printed matter.

## 2. Environment and camera

Use the approved room and tabletop source artwork. Preserve the narrow, deep restaurant, multiple oval tables, yellow dotted tablecloths, wooden chairs, pink striped columns/beams, teal windows, rear counter/display, ceiling fans and original depth.

The main tabletop view is:
- 16:9;
- approximately 35-degree oblique camera;
- source table perspective and edge;
- original dotted yellow tablecloth;
- original background context and occlusion.

Do not replace this with a front-on single circular table or a newly generated full-room image.

## 3. Main tabletop object architecture

The approved five-object architecture is:

1. Kopi — separate object, near-left.
2. Teh — separate object, near-right.
3. Condensed milk — auxiliary object.
4. Evaporated milk — auxiliary object.
5. Toast + soft-boiled egg — one plate group, farther across the table.

The persistent order indicator belongs at lower-right.

The Kit / loose paper material belongs at lower-left. It should rest casually, slightly overlapping or partly tucked among the paper objects where the source composition supports it. It should feel like an object left on the table—not a toolbar, nav menu, large cover card or product mockup.

Keep the arrangement asymmetric and spatially believable. Do not place every item at equal intervals or give each one the same card, label, shadow and hover treatment.

## 4. Keep functions distinct

Do not merge the following into one generic panel:

- **Menu:** the physical menu used to browse / select.
- **Order state:** the current selected items and their persistent state.
- **Receipt:** the printed artefact that records the order and belongs visually to the table.
- **Kit:** the paper-based narrative / collection object.
- **Co-reading / notes:** the reading and writing experience linked to source material and objects.

The receipt must feel like paper in the same tabletop world. It may reveal more information when selected, but it must preserve a visible relationship to where it rests. Do not default to a centered modal that hides the table or a detached dashboard card.

The persistent order indicator remains distinct from the receipt and must stay synchronized with the existing order state.

## 5. Object interaction

Each object must have:
- a resting state that belongs to the scene;
- a stable hit area aligned to the object;
- a restrained focus / hover / pressed state;
- an opened or detail state where appropriate;
- a clear return path to its resting state;
- keyboard-accessible interaction.

Interactions should originate from the object. Opening the Kit should visibly originate from the Kit's resting position. Opening the receipt should visibly originate from the receipt. Do not make objects disappear and reappear as unrelated panels.

Do not add tutorial bubbles, floating CTA pills or large generic buttons unless they already exist in approved UX decisions.

## 6. Existing narrative and state preservation

Preserve:
- all eight acts;
- five-object tabletop architecture;
- current order selection and confirmation behavior;
- all 15 supported order combinations;
- current receipt mapping;
- Teh drag / interaction logic;
- five-layer theatre and object lifecycle;
- consumption and clearing states;
- existing archive and co-reading behavior;
- existing persistence keys and stored user data.

Do not change story copy, ordering semantics, object identities or approved hotspot geometry during visual refinement.

## 7. Typography and printed UI

Use the TIANYA Typography Lab / Round 04 system:
- B / C for primary commercial and product-print identity;
- A for sustained reading;
- D for occasional handwritten traces.

Use approved project type assets. Do not substitute generic handwritten fonts or generic retro web typography.

Paper surfaces should use restrained, material-specific details from the source artwork. Avoid generic rounded cards, random stamps, decorative flowers, fake paper distress and uniform drop shadows.

## 8. Responsive behavior

Mobile is a re-composition of the same Kopitiam, not a separate card-based product.

- Preserve the visual relationship between the table, food, Kit and order / receipt.
- Keep the object identities and narrative order.
- Reposition / recompose using the source camera and artwork; do not flatten the scene into a small banner.
- Keep touch targets usable without covering the artwork.
- Do not move every object into a stack of generic cards below the image.
- Detail views may expand for readability but must retain a clear origin in the tabletop.

Review at:
- 1440 × 900;
- 1024 × 768;
- 844 × 390;
- 390 × 844;
- 375 × 812.

## 9. First high-fidelity states to create

Create actual editable, high-fidelity states using the real source assets:
1. Main tabletop resting state.
2. Main tabletop with the five-object composition.
3. Kit resting state at lower-left.
4. Kit opened state, visibly originating from its resting position.
5. Receipt resting state integrated at lower-right.
6. Receipt expanded / readable state without losing table context.
7. Menu browsing state.
8. One representative order update.
9. One representative service / serving state using approved service assets.
10. Mobile re-composition of the tabletop.

These are visual and interaction states, not ten unrelated poster images.

## 10. Acceptance

A state passes only when:
- original source artwork and camera are preserved;
- five-object architecture and placement are correct;
- Kit and receipt belong to the tabletop;
- typography follows the approved TIANYA print identity;
- no generic café / retro template elements have been introduced;
- all existing state and order behavior still works;
- desktop and mobile compositions remain part of the same world;
- actual browser screenshots have been inspected.

A beautiful generated café picture is not an accepted TIANYA UI.
