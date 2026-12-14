# TIANYA — Asset Bible

Status: V1.8 production reference. This document records the role and handling rules for existing artwork and future assets. It does not approve new artwork or permit replacement of existing masters.

## 1. Existing source asset inventory

The public V1.7 artwork directory is tianya-v17/art/. The current directory listing contains 24 WebP files. This inventory must be reconciled against the original ZIP, ASSET_MANIFEST.csv, SCENE_GRAPH.csv and editable source files before batch processing.

### Environment / scene
- room.webp
- table.webp
- menu.webp
- scene8.webp
- scene9.webp
- scene10.webp
- scene11.webp
- scene16.webp
- approach.webp

### Food / drink
- kopi.webp
- teh.webp
- toast0.webp, toast1.webp, toast2.webp, toast3.webp
- egg0.webp, egg1.webp, egg2.webp, egg3.webp
- condensed.webp
- evaporated.webp

### Service / supporting
- arm.webp
- pot.webp
- thumb.webp

Do not assume every file is an approved master for every scene. Verify source, version, intended state, crop, transparency and scene role.

## 2. Approved environment characteristics

The room source is a narrow, deep Singapore Kopitiam with:
- multiple oval tables;
- yellow tablecloths with dotted pattern;
- wooden chairs;
- warm pale-yellow walls;
- teal / blue-green windows;
- pink striped columns and beams;
- rear counter and display;
- ceiling fans;
- warm floor and original perspective / depth;
- background people and daily activity as drawn in the approved source.

The environment must not be replaced by a new AI-generated café or embellished with invented furniture, people, plants, signage or architecture.

## 3. Main tabletop architecture

The main tabletop is a 16:9, approximately 35-degree oblique scene.

Approved five-object architecture:
1. Kopi — near-left.
2. Teh — near-right.
3. Condensed milk — auxiliary.
4. Evaporated milk — auxiliary.
5. Toast + soft-boiled egg — one plate group farther across the table.

Persistent order belongs lower-right. Kit / loose paper belongs lower-left, casually placed and integrated into the tabletop.

Preserve original cup, plate and food identities, scale, perspective and approved hotspot geometry. Do not convert objects into product-card cutouts.

## 4. Asset families

Keep these families distinct:
1. Environment plates: room, counter, windows, floor, walls and depth.
2. Table surface: tabletop, dotted cloth, table edge and perspective.
3. Food and drink: cups, plates, toast, egg, milk objects and approved states.
4. Paper artefacts: menu, order receipt, Kit, notes and archive papers.
5. Service animation: approved hand / arm, plate, tray, pot, food and action-specific layers.
6. Material details: only source-supported paper edge, fold, contact shadow, crumbs, cup rings and similar details.
7. Interaction graphics: focus, hit area, selected state and accessible feedback.

## 5. Source and approval rules

- Original TIANYA artwork is the visual master.
- Preserve editable source files and version history.
- Never destructively overwrite the only master.
- New assets must be traceable to a source brief, original drawing, approved storyboard or creator decision.
- Do not invent restaurant props to fill empty space.
- Do not use unrelated stock imagery or copy third-party reference images into the website.
- AI-generated additions are experiments until creator-approved.
- Never rasterize interface text into generated art; use actual editable text.

## 6. Typography assets

The TIANYA Typography Lab / Round 04 system is part of the visual asset library:
- B: narrow commercial display lettering.
- C: product / packaging print lettering.
- A: reading text.
- D: everyday handwriting.

B and C form the main identity. A supports sustained reading. D is used sparingly for actual handwritten traces.

Use approved glyphs, SVGs, fonts, placement rules and print-test results from the typography work. Do not substitute generic web fonts or fake AI lettering. Verify the latest frozen / approved files before implementation; do not assume unfinished R04 rounds are approved.

## 7. New asset brief requirements

Every new asset must specify:
- asset ID and purpose;
- source master(s);
- scene and state;
- target camera / perspective;
- object scale and anchor / contact point;
- background transparency requirement;
- exact details that must remain unchanged;
- allowed changes;
- prohibited additions;
- output dimensions and format;
- provenance and creator-review status.

## 8. Style consistency

Every new asset must match the actual source master in:
- object identity and silhouette;
- camera and perspective;
- proportions and scale;
- source drawing marks and contour behavior;
- colour relationships and density;
- edge softness and detail level;
- contact point, shadow and occlusion;
- continuity with adjacent original artwork.

Reject photorealism, glossy 3D, flat vector replacement, generic stock art, fake vintage decoration, global sepia / grain filters, hard white sticker borders and unsupported props.

## 9. Pilot before batch

1. Prove the missing asset cannot be supplied by an existing source.
2. Select one representative asset.
3. Attach the closest actual TIANYA master as the image reference.
4. Produce one pilot only.
5. Compare it beside the source at 100%, in-scene size and thumbnail size.
6. Mark PASS / REVISE / BLOCKED.
7. Wait for creator approval.
8. Only then produce the rest of the family and review it as a contact sheet.

If source-reference fidelity cannot be guaranteed, do not generate. Use approved existing artwork and editable layout.

## 10. Export and QA

Keep high-resolution masters separate from optimized web assets. Record dimensions, alpha, visible bounds, anchor, state, source, revision, intended scene and approval.

Verify alpha, colour, crop and image quality in the actual browser at desktop and mobile sizes.
