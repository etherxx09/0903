# TIANYA — Design System

Status: V1.8 visual direction draft. The current V1.7 artwork and approved creative decisions remain authoritative. Update this document and code tokens together when a visual decision is approved.

## 1. Design concept

**A lived-in Singapore Kopitiam where visitors discover the story through the things on the table.**

The interface should feel like entering a real place and handling its objects: a menu, a cup, a paper kit, an order slip, a plate, a note. The web interface is not a conventional dashboard placed over an illustration. It is a responsive, interactive extension of the illustrated restaurant.

Target qualities:
- warm, tactile, observant;
- hand-made but carefully composed;
- detailed without becoming visually noisy;
- editorial and object-led;
- quietly responsive to touch.

Avoid:
- generic SaaS cards and dashboards;
- detached white modal panels as the default interaction;
- floating labels on every image;
- glassmorphism, neon, glossy 3D replacement art;
- random stock photography or unrelated AI illustration;
- excessive parallax, bounce and decorative animation;
- mobile layouts that turn the scene into a stack of unrelated cards.

## 2. Source of truth

Priority order:
1. Approved TIANYA original artwork and source files.
2. Approved scene, narrative, interaction and typography decisions.
3. This document and the reference study in design/REFERENCES.md.
4. New experiments, only after creator review.

External references explain techniques. They do not replace the Kopitiam's visual identity.

## 3. Existing visual tokens

The V1.7 baseline documents these paper/UI colors:
- Paper: #fff3d5
- Ink: #4a2b1c
- Print / stamp accent: #873821

Existing type roles:
- Display/title: 马善政
- Receipt / ticket: Special Elite
- Reading/body: Georgia and system serif fallbacks

Rules:
- Preserve these roles unless the creator approves a change.
- The illustration's own colors are source artwork; do not flatten them into the paper UI palette.
- Do not introduce a new font family, arbitrary accent color or local one-off style without documenting the role here.
- Use CSS variables or the existing token mechanism. Do not scatter new hex values across components.

## 4. Composition and spatial grammar

The main tabletop is the primary interaction space.

Build the stage as coordinated layers:
1. Environment/background.
2. Table surface and perspective.
3. Large scene objects and food.
4. Paper objects (menu, Kit, order slip, notes).
5. Contact shadows and material details.
6. Interactive hotspots and focus states.
7. Small utility controls that do not compete with the scene.

Composition rules:
- Give each view one leading visual element.
- Preserve the source artwork's camera angle and perspective.
- Use meaningful asymmetry and deliberate overlap.
- Objects should have plausible scale, orientation, contact and occlusion.
- Labels should appear only when they add information or help discoverability.
- Keep text in HTML/SVG, not baked into generated raster art, except where the original artwork itself contains lettering.
- Use empty space as a deliberate pause, not as unused canvas.

## 5. Paper and object material rules

Paper:
- Use a warm paper surface, subtle fiber/grain, small edge irregularities and restrained folds.
- Paper objects may overlap, rotate slightly, reveal only part of their surface, or tuck under another object.
- Shadows should be short and contact-based; avoid large generic drop shadows.
- Opening a paper object should preserve its origin and spatial continuity.

Ceramic, metal, food and fabric:
- Preserve the source illustration's hand-drawn edge and colored-pencil texture.
- Do not apply the same shadow, border or highlight treatment to every material.
- Use separate contact shadows when an object must move independently.
- Do not use photographic product cutouts that clash with the original illustration style.

## 6. Motion language

Motion should feel like a person handling objects in a familiar café.

- Press feedback: immediate and small.
- Hover/focus: subtle edge, underline or object response; do not rely on hover alone.
- Paper unfold: deliberate, with a visible origin.
- Object selection: short movement that clarifies focus.
- Scene transition: motivated by the narrative, not generic page fade.
- Serving: preserve believable hand, plate and table relationships.
- Food consumption: state changes should be visible and irreversible where the story requires it.

Use motion only for:
- feedback;
- causality;
- orientation;
- meaningful state change.

Avoid:
- repeated fade-up on every element;
- large unexplained travel;
- springy movement for paper, text or whole scenes;
- motion that delays the next interaction.

Respect prefers-reduced-motion. Keep the state and interaction available when movement is reduced.

## 7. Responsive principles

Required review sizes:
- 1440 × 900 desktop.
- 1024 × 768 compact desktop/tablet.
- 844 × 390 landscape mobile.
- 390 × 844 portrait mobile.
- 375 × 812 narrow mobile.

Responsive behavior:
- Desktop and mobile use the same spatial logic, not necessarily the same crop.
- Recompose the scene on mobile; do not simply move every desktop component below the image.
- Keep the table, food, Kit and receipt perceptibly related.
- Provide a reachable alternative interaction for objects that are partially offscreen.
- Avoid horizontal overflow and clipped paper objects.
- Keep touch targets practical without turning the scene into oversized generic buttons.

## 8. UI component grammar

Preferred component roles:
- SceneStage: owns the coordinate space and layer order.
- SceneObject: an illustrated object with position, anchor, state and interaction.
- PaperObject: a paper artefact with rest/open/expanded states.
- ReceiptObject: order slip integrated into the table.
- AnchoredDetail: a contextual detail panel connected to its trigger object.
- ArchiveViewer: browsable historical objects and their source/context.
- ServiceSequence: a discrete, testable serving animation.
- SceneUtilityBar: small, quiet utility controls.

These are proposed roles, not permission to duplicate existing components. Inspect the current codebase before creating a new component.

## 9. Prohibited implementation shortcuts

- Do not replace the scene with one flattened AI-generated screenshot.
- Do not use a fixed-position receipt detached from the table.
- Do not put the Kit in a generic toolbar.
- Do not move all paper objects into a separate black section on mobile.
- Do not add a UI framework solely to obtain default cards or buttons.
- Do not add GSAP, Motion, Lenis, Canvas or WebGL without identifying the specific interaction they solve.
- Do not change narrative text, approved source artwork or storage behavior during visual refinement.

## 10. Acceptance

A visual change is not complete because the build passes.

For each changed view:
- capture before and after at relevant viewports;
- inspect the actual browser render;
- compare hierarchy, object placement, material, occlusion and responsive behavior;
- verify keyboard, touch and reduced-motion behavior where relevant;
- report what was tested and what remains unverified.

Keep this file aligned with actual code. A new visual rule must be documented before or in the same change as its implementation.
