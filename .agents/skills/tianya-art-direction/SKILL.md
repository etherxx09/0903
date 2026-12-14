---
name: tianya-art-direction
description: Art-direct, generate, redraw, integrate and quality-check illustrations and UI assets for the TIANYA Kopitiam interactive website. Use whenever changing the visual design, creating or editing an image, adding an illustrated object, refining food or paper assets, animating artwork, or implementing a scene whose visual consistency must match the approved V1.7 source art.
---

# TIANYA Art Direction & Visual Production

This skill exists to prevent visual drift. The project is not a generic café website. It is an illustrated Singapore Kopitiam with an established visual identity and approved narrative.

## Mandatory reading

Before any visual or asset task, read:
1. \`AGENTS.md\`
2. \`design/DESIGN.md\`
3. \`design/REFERENCES.md\`
4. \`design/ASSET_BIBLE.md\`
5. \`design/STYLE_LOCK.md\`
6. \`design/UIUX_SPEC.md\`
7. \`tianya-v17/V17.md\`

If any file is missing or conflicts with the actual source code, report the conflict. Do not silently choose a new direction.

## Source artwork is the master

Use the actual files in \`tianya-v17/art/\` as visual references:
- \`room.webp\`: environment, palette, lighting, spatial density.
- \`table.webp\`: table perspective, cloth pattern, object placement and table edge.
- \`menu.webp\`: paper material, folds and printed-object treatment.
- \`kopi.webp\`, \`teh.webp\`: cup silhouette, surface marks and edge treatment.
- \`toast0.webp\`, \`egg0.webp\`: food, plate and texture.
- \`arm.webp\`: hand/arm identity, proportions and marks.
- \`approach.webp\`, \`scene8.webp\`–\`scene11.webp\`, \`scene16.webp\`: scene continuity and context.

Do not use only website screenshots when original artwork exists. Do not use external reference imagery as a substitute for source artwork.

## Before making an image

Create an asset brief with:
- asset ID and purpose;
- scene and state;
- primary source master(s);
- target camera/perspective;
- object scale and anchor/contact point;
- required transparent or opaque background;
- exact details that must remain unchanged;
- details that may change;
- prohibited additions;
- output size and format;
- review criteria.

If the user has not approved a new object or the project sources do not support it, do not invent it. Mark it as a candidate and ask for creator review.

## Style consistency

Follow \`design/STYLE_LOCK.md\` literally. The fingerprint is:
- loose colored-pencil / wax-pencil marks;
- layered translucent pigment;
- uneven hatching and stippling;
- warm, imperfect contours;
- sun-washed warm interior colors with muted teal/blue and coral accents;
- diffuse light and painterly low-contrast shadows;
- consistent camera, perspective, scale and object contact.

Reject:
- photorealistic objects;
- glossy 3D rendering;
- flat vector art;
- stock illustration;
- uniform black outlines;
- neon or arbitrary palette shifts;
- hard white sticker borders;
- AI text, gibberish labels or fake logos;
- anatomy, props or architecture unsupported by source material.

Never rely on vague prompt adjectives such as "same style". Identify the actual master images and state the exact visual attributes to preserve.

## Pilot before batch

For a new asset family:
1. Make one representative pilot only.
2. Compare it side by side with the actual master at 100%, in-scene size and thumbnail size.
3. Check all 10 dimensions in \`design/STYLE_LOCK.md\`.
4. Mark PASS / REVISE / BLOCKED with a reason.
5. Wait for creator approval before generating the rest of the family.
6. Freeze the approved pilot as the style reference for the family.
7. Create a contact sheet for the full family and check consistency before integration.

Do not create a large batch to hide an unapproved style direction.

## How Codex must learn from references

A reference URL is not enough. For each reference actually used:
1. Open the real page and inspect the exact relevant state.
2. Capture desktop and mobile screenshots or a short recording where possible.
3. Record what is observed (not guessed).
4. Extract no more than 3–5 transferable principles.
5. State what must not be copied.
6. Map each principle to a TIANYA component or scene.
7. Define a browser-checkable acceptance condition.
8. Compare the implemented TIANYA result side by side with the reference capture.

Do not claim a reference was studied if it was inaccessible or not inspected. If browser capture is unavailable, mark it unverified and use only the available documented evidence.

## Implementation rules

- Inspect the existing code and component boundaries before adding new components.
- Preserve the existing narrative, state model, order behavior, persistence keys and approved source artwork.
- Use existing image assets and their states before commissioning new ones.
- Keep image text out of raster assets; use HTML/SVG for readable text.
- Use independent image layers only where they are needed for position, rotation, state, occlusion or animation.
- Preserve each asset's anchor/contact point.
- Do not flatten the whole scene into one generated image.
- Do not apply a global CSS filter or grain overlay to all artwork.
- Do not add a UI or animation library unless it solves a named problem.
- For mobile, recompose the same spatial world; do not replace it with unrelated card stacks.

## Verification

For every visual change:
- run the existing project build and relevant tests;
- capture before/after browser screenshots at affected viewports;
- inspect the actual browser render;
- check crop, alpha, halos, texture, scale, contact, occlusion, typography and tap targets;
- check keyboard and reduced-motion behavior where relevant;
- report exact files changed, tests actually run, screenshots created and unresolved issues.

A successful build is not visual acceptance. A visually attractive isolated asset is not accepted until it belongs to the actual TIANYA scene.
