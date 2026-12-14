# TIANYA — Asset Bible

Status: V1.8 production draft. Do not replace approved artwork. Inspect original sources and confirm dimensions, transparency and licensing before editing or generating any asset.

## 1. Existing V1.7 asset inventory

The public V1.7 artwork directory is tianya-v17/art/. It currently contains 24 WebP files:

### Environment and scene artwork
- room.webp
- table.webp
- menu.webp
- scene8.webp
- scene9.webp
- scene10.webp
- scene11.webp
- scene16.webp
- approach.webp

### Food and drink objects / states
- kopi.webp
- teh.webp
- toast0.webp, toast1.webp, toast2.webp, toast3.webp
- egg0.webp, egg1.webp, egg2.webp, egg3.webp
- condensed.webp
- evaporated.webp

### Service / action objects
- arm.webp
- pot.webp
- thumb.webp

This is an inventory, not a declaration that every file is approved for every scene. Confirm the source, intended state, crop, alpha channel and role before reusing or modifying an asset.


## 1A. Inventory reconciliation note

The V17.md baseline describes 19 WebP images, while the public tianya-v17/art/ directory currently lists 24 WebP files. Treat the directory listing above as an observed public inventory only. Before changing, deleting, renaming or batch-processing assets, reconcile the ZIP source and the original ASSET_MANIFEST.csv / SCENE_GRAPH.csv. Record which files are source masters, derived states, scene plates, thumbnails or later additions. Do not resolve the count discrepancy by guessing.

## 2. Asset categories

Keep these families distinct:

1. Environment plates: room, counter, windows, floor, walls and other large spatial elements.
2. Table surfaces: tabletop, cloth, perspective and edge.
3. Food and drink: cups, plates, toast, eggs, milk containers and their narrative states.
4. Paper artefacts: menu, order receipt, Kit, notes, archive slips and reading papers.
5. Service animation: arm, hand, plate, tray, pot, food and action-specific layers.
6. Material overlays: paper grain, fold, edge, contact shadow, crumbs, cup rings and other approved details.
7. Interaction-only graphics: hotspot, focus ring, pointer hint and accessible state indicators.

## 3. Source and approval rules

- Original TIANYA artwork is the visual master.
- Preserve source files and their version history; never destructively overwrite the only master.
- New assets must be traceable to a source brief, reference or approved design decision.
- Do not invent restaurant props just to fill empty space. Add a candidate to the asset register and verify it against project research before drawing.
- Do not use unrelated stock images or copy third-party reference images into the site.
- AI-generated additions must match the existing color-pencil / hand-drawn visual language and must be reviewed by the creator before integration.
- Do not use generated text inside images for menus, receipts, labels or interface copy. Render real text in HTML/SVG.

## 4. New asset production format

Prefer one logical object per file when it needs independent position, scale, rotation, state or animation.

Recommended delivery:
- Editable master: original Procreate / PSD / ORA / SVG source where available.
- Web asset: transparent WebP or PNG for raster cutouts; SVG for clean vector elements and linework.
- Scene plate: high-resolution raster where the artwork is intentionally a single environmental layer.
- Animation: independent layers or frame sequence with stable dimensions and a clear frame/action index.

Do not generate one flattened image containing the full interface, labels and buttons.

## 5. Consistency requirements for new illustrations

For every new asset:
- match the existing camera angle and object scale;
- match the original pencil / colored-pencil mark quality;
- match line weight, edge softness, paper grain and color density;
- keep light direction consistent with the source scene;
- use a transparent background for independent cutouts;
- include enough canvas around the object for natural rotation and shadow;
- avoid hard vector edges or photorealistic highlights unless the source art already uses them;
- keep the object silhouette clear at desktop and mobile display sizes.

For a family of objects, generate or draw a test sheet first. Review all objects together before producing the full family.

## 6. Layer separation and anchors

A movable object should not have its entire scene baked into its bitmap.

Separate when needed:
- artwork body;
- contact shadow;
- highlight / steam / liquid / crumb overlay;
- interactive focus or selection marker;
- state-specific replacement artwork.

Record a stable anchor for each object:
- tabletop contact point;
- plate support point;
- cup base;
- paper edge / fold origin;
- hand-to-object contact point.

Use the anchor to position and animate the object consistently. Do not compensate for an incorrect anchor with arbitrary per-instance offsets.

## 7. Suggested asset candidates for creator review

These are candidates, not approved new props:

- Receipt: resting, partly tucked, selected, unfolded/detail states.
- Kit / corner paper: resting, partly visible, lifted, open, returned states.
- Menu: folded/resting, opened, selected-item state.
- Table detail overlays: paper grain, contact shadow, approved tablecloth texture, cup ring and food crumbs.
- Serving: plate approach, hand support, contact with table, release and retreat states.
- Food: the already approved states for each item; only create missing states after checking the storyboard and source artwork.

Before adding any candidate, verify that the object is present in the project's research or original drawings.

## 8. Asset manifest fields

Each asset record should include:
- asset_id;
- filename;
- source / original file;
- version and approval status;
- scene and component usage;
- pixel dimensions;
- alpha/transparency status;
- crop and visible bounds;
- anchor point;
- state or frame index;
- license / provenance;
- notes on unresolved visual issues.

## 9. Performance and export

- Preserve high-resolution masters separately from optimized web files.
- Avoid loading every state of every object at initial page load.
- Reserve dimensions to avoid layout shift.
- Lazy-load noncritical archive imagery.
- Use the smallest format that preserves the original texture and alpha.
- Verify color and alpha in the actual browser; do not trust a white-background preview.
- Test image quality on a normal-density and high-density display.

## 10. Quality gate

An asset is ready only when:
1. Its source and intended role are known.
2. Its visual style matches the approved master.
3. Its silhouette, crop and transparency are correct.
4. Its anchor and layering are documented.
5. It works in the intended scene and state.
6. It has been checked at desktop and mobile sizes.
