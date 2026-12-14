# TIANYA — Visual Style Lock

Status: V1.8 style-lock draft, grounded in the actual V1.7 source artwork and browser screenshots. This is a production constraint, not a request to imitate external websites.

## 1. The visual identity in one sentence

**A warm, lived-in Singapore Kopitiam drawn with loose colored-pencil and translucent gouache-like marks, where imperfect hand-made contours, repeated hatch marks, stippled surfaces and sun-washed colors make the space feel observed rather than rendered.**

The visual identity belongs to the original TIANYA artwork. UI, newly drawn assets and animation layers must join this visual world rather than replace it.

## 2. Source artwork used to establish the lock

Primary master references:
- tianya-v17/art/room.webp — environmental color, line, light and spatial density.
- tianya-v17/art/table.webp — table perspective, cloth pattern, edge treatment and paper-in-scene relationship.
- tianya-v17/art/menu.webp — hand-drawn paper object, folds, edge and object scale.
- tianya-v17/art/kopi.webp — cup silhouette, ceramic surface, lettering treatment and transparent cutout.
- tianya-v17/art/teh.webp — cup shape, blue rim and pencil/stipple texture.
- tianya-v17/art/toast0.webp — food surface, plate edge and colored-pencil mark quality.
- tianya-v17/art/egg0.webp — food/plate color, soft edges and surface texture.
- tianya-v17/art/arm.webp — hand and forearm proportions, skin tone and drawing texture.

Secondary masters:
- tianya-v17/art/approach.webp
- tianya-v17/art/scene8.webp
- tianya-v17/art/scene9.webp
- tianya-v17/art/scene10.webp
- tianya-v17/art/scene11.webp
- tianya-v17/art/scene16.webp

Do not use a website screenshot as the primary style reference when the original source asset is available.

## 3. Style fingerprint

Every new image must be checked against these attributes:

### A. Medium and marks
- Loose colored-pencil / wax-pencil linework.
- Layered, slightly translucent color strokes.
- Visible short hatching, stippling and uneven pigment density.
- Some contours are doubled, broken or slightly misregistered.
- Edges feel drawn and colored by hand, not vector-perfect.
- Large painted areas retain subtle variation and paper-like texture.

### B. Contours
- Use soft, warm, imperfect outlines.
- Outline color is usually derived from the object or neighboring shadow, not pure black.
- Contour weight varies naturally with object, edge and overlap.
- Avoid a uniform thick cartoon stroke around every object.
- Avoid crisp white sticker borders unless the source asset genuinely has one.

### C. Color
- Use the original source image as the color authority.
- Preserve the warm cream/yellow table and interior, coral/pink architectural marks, muted teal/blue windows and accents, ochre/orange wood and food tones, and deep warm brown details.
- The existing interface tokens remain: paper #fff3d5, ink #4a2b1c, print accent #873821.
- Do not invent a new palette for an individual generated object.
- Do not globally recolor original artwork to make it match a new UI theme.

### D. Light and shadow
- Soft, diffuse, sun-washed light.
- Shadows are painterly and low contrast.
- Contact shadows should be short and integrated with the surface.
- Avoid hard studio lighting, glossy specular highlights, dramatic rim lights and 3D product-render shadows.

### E. Perspective and scale
- Match the camera and perspective of the specific scene.
- Table objects must sit on the table plane, with believable base contact and orientation.
- Do not mix top-down, front-on, isometric and three-quarter views in one scene without an explicit story reason.
- Match relative scale against known objects (cup, plate, table edge, paper).
- Never solve composition by independently scaling a source object until it no longer belongs to the scene.

### F. Detail density
- Large surfaces are not blank: they carry the source's hatching, dots, brush marks and color variation.
- Small details are selective and grouped; do not cover every surface with noise.
- Preserve the original hierarchy: broad environmental masses first, recognizable objects second, small texture details third.
- A new object must not be more photorealistic, sharper or more detailed than the surrounding illustration.

## 4. Explicitly prohibited visual drift

Reject or redraw an asset if it introduces:
- photorealism or photographic cutouts;
- glossy 3D / Blender-rendered appearance;
- clean flat vector illustration;
- generic stock icon style;
- thick uniform black outlines;
- neon, candy saturation or unrelated gradients;
- hyper-detailed pores, veins, fabric weave or material rendering absent from the source;
- hard white sticker outlines or drop shadows that detach the object from the scene;
- a different camera angle or light direction;
- inconsistent object scale or anatomy;
- AI-generated lettering, fake logos or gibberish text;
- new architecture, furniture, tableware or cultural details that are not supported by the source research.

## 5. Style-reference hierarchy for image generation

When creating a new asset, use the smallest useful reference set:

1. One primary master showing the same type of object or material.
2. One environment master showing the target lighting, palette and perspective.
3. One approved character/hand master only when the asset includes a person or hand.

Do not attach many unrelated images and ask the model to average them. More references can reduce consistency if their camera, scale or mark quality conflicts.

For each generated or redrawn asset:
- keep the same aspect ratio and object orientation as the target scene where possible;
- create one logical object per file;
- use transparent background for movable cutouts;
- request no text, logo, watermark, labels or interface elements;
- preserve the silhouette and object identity from the source;
- state the desired contact point and visible crop;
- explicitly list what must remain unchanged.

## 6. The pilot-before-batch rule

Never generate a whole family of new assets before approving a pilot.

1. Select one representative object.
2. Make one visual pilot (or a small controlled set of alternatives).
3. Compare it beside the actual source masters at the same display size.
4. Check contour, pigment, palette, perspective, scale, light and edge treatment.
5. Creator approves or corrects the pilot.
6. Freeze the pilot as the family style reference.
7. Generate/draw the remaining family members using the same reference set and constraints.
8. Review the whole family together in one contact sheet.
9. Only then integrate the assets into the live scene.

If the pilot fails, change the method or reference set. Do not compensate by adding more prompt adjectives.

## 7. Asset-specific rules

### Food and drink
- Match the cup, plate and food illustration masters.
- Keep hand-drawn surface marks visible at normal display size.
- Avoid isolated white halos around transparent cutouts.
- Preserve approved cup silhouette, rim, handle and plate geometry.
- Food state variations must remain the same object and camera, not visually unrelated redraws.

### Paper and printed matter
- Match menu.webp and the actual paper objects in table.webp.
- Paper edges may be uneven, folded, slightly curled or worn, but only where the source supports it.
- Typography must be real text in the website; do not generate fake writing into an image.
- Use the existing paper/ink/print tokens; paper grain must be subtle and not reduce legibility.

### Hands and service
- Match arm.webp and approved service references.
- Preserve the same hand identity, skin tone, hand proportions and drawing marks across frames.
- Do not use thin mechanical fingers, photorealistic anatomy or a different hand model between actions.
- Maintain physical contact with plate, cup and table.

### Environment extensions
- Match room.webp and table.webp.
- Do not redesign the Kopitiam architecture, furniture or layout.
- Add only details supported by source drawings, project research or an explicit creator decision.

## 8. UI must not overpower the illustration

The website's CSS can be precise, but the visible interface should feel like a designed printed artefact:
- use the approved type roles and colors;
- use restrained borders, double rules, paper edges and typographic hierarchy;
- reserve strong accent color for meaningful actions;
- avoid generic card stacks and dashboard chrome;
- preserve the illustration as the largest and most distinctive visual layer.

Do not apply a global CSS filter, blur, grain overlay or color wash to every image. Texture belongs to the artwork and material-specific overlays, not as a blanket effect that degrades source art.

## 9. Visual consistency review

Compare the candidate and source master side by side at:
- 100% scale;
- actual in-scene display size;
- thumbnail size;
- desktop and mobile crops.

Score each dimension as PASS / REVISE / BLOCKED:
1. medium and mark quality;
2. contour and edge;
3. palette and value range;
4. lighting and shadow;
5. camera and perspective;
6. scale and anatomy;
7. detail density;
8. transparency and crop;
9. scene contact and occlusion;
10. continuity with neighboring assets.

An asset cannot pass if it fails any of dimensions 1–7 or 9. If source evidence is missing, mark BLOCKED rather than guessing.

## 10. Provenance and approvals

Each asset must record:
- source master(s);
- generation/redraw brief and prompt if applicable;
- tool and date;
- revision;
- creator review status;
- final file path;
- intended scenes and states.

Never describe an unreviewed AI output as approved TIANYA artwork.
