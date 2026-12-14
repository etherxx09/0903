# TIANYA — UI/UX Scene Specification

Status: V1.8 working specification. Preserve the existing eight-act narrative and all approved interactions. This document describes the visual/interaction direction for the first refinement pass; it does not authorize changing story content.

## 1. Experience principle

The visitor should feel that they are seated in a Kopitiam and discovering the story through the objects around them.

The primary interface is the illustrated space. Controls and reading surfaces should emerge from that space rather than replace it with generic panels.

## 2. Primary tabletop

### Default state
- The tabletop is the dominant visual area.
- Food, cups, plates and paper objects occupy deliberate positions with visible scale and depth.
- The scene has a clear foreground, middle ground and background.
- Objects are not evenly scattered or given identical labels.
- The visitor can understand where to begin without a large generic toolbar.

### Object interaction
Each interactive object should have:
- a stable hit area;
- a visual rest state;
- hover/focus feedback where supported;
- a selected/active state;
- an opened/detail state if applicable;
- a consumed/changed state if the narrative requires it;
- a keyboard-accessible equivalent.

A hotspot may be larger than the visible artwork, but it must remain aligned with the object and must not overlap unrelated objects.

## 3. Paper objects

### Kit / corner paper
- It rests naturally on the tabletop, toward the lower/corner region of the scene.
- It may be partly visible and may overlap the table edge or another paper object where the composition supports it.
- It should not become a generic toolbar or a separate content strip.
- Opening it should visibly originate from the paper object and preserve the visitor's sense of place.
- Closing it should return it to its resting position.

### Order receipt
- The receipt is part of the tabletop composition.
- It updates as the visitor orders and reflects the current table state.
- It must not default to a detached fixed-position dashboard card.
- It must not become a full-screen centered modal that erases the table context.
- It may unfold or expand into a readable detail surface, but the transition must show where it came from.
- The receipt must remain usable on mobile without being moved into an unrelated stacked card section.

### Menu
- The menu is a physical paper object in the scene.
- Browsing and selecting food should maintain a clear relationship to the menu and tabletop.
- The menu can expand into a larger reading surface when necessary, but it should preserve the paper's visual origin.

## 4. Food and drink

- Each food/drink item should use its approved source artwork and state images.
- Names and descriptions should be readable without forcing a label next to every object at all times.
- The user should be able to discover an item, inspect it, order it and later see its changed/consumed state.
- Different objects should not all use identical hover, shadow or panel behavior.
- The order summary must stay synchronized with the existing order state and all 15 supported combinations.

## 5. Serving and consumption

### Serving
- Preserve the existing service flow.
- The visual sequence should communicate approach, plate support, placement/contact, release and retreat where source assets permit.
- Hand, plate and food must remain spatially connected.
- Do not fake a full character animation from unrelated hand/arm cutouts without documenting the limitation.
- If approved animation source layers are missing, implement the best truthful partial sequence and report the missing source.

### Consumption
- Food-state changes must follow the narrative and approved order.
- State changes should be visible and understandable.
- Where the story requires an irreversible consumed state, do not silently restore the food during a reset or navigation transition.

## 6. Archive and reading

- Archive entries should be entered through meaningful objects or paper references.
- The visitor should be able to identify the object, understand its context and inspect the related material.
- Keep source/provenance information accessible.
- Reading surfaces should prioritize text legibility and image quality.
- Image browsing may use a carousel or zoom interaction where it improves the content; do not add these controls by default to every image.
- Co-reading and memory writing should remain connected to the object/scene that initiated them.

## 7. Responsive behavior

### Desktop
- Main scene remains the primary canvas.
- Paper objects and receipt sit within the scene coordinate system.
- Detail views can expand while retaining a visible relationship to their trigger.

### Portrait mobile (390 × 844 / 375 × 812)
- Recompose the scene for a vertical viewport.
- Preserve the relationship between tabletop, food, Kit and receipt.
- Do not reduce the scene to a short image followed by a black background and unrelated cards.
- Keep primary actions reachable and tap targets usable.
- If an object is outside the initial crop, provide a deliberate way to bring it into view.

### Landscape mobile (844 × 390)
- Preserve the main spatial composition where possible.
- Avoid cropping the only entry point or critical paper objects.
- Keep text and controls readable without covering the main action.

## 8. Interaction states to prototype

The first high-fidelity prototype should include:
1. Main table — resting state.
2. Main table — one food object focused/selected.
3. Kit — resting, partly visible state.
4. Kit — opened state.
5. Receipt — resting state.
6. Receipt — updated after ordering.
7. Receipt — expanded detail state.
8. Menu — resting and open states.
9. Serving — one representative plate sequence.
10. Mobile main table — portrait and landscape.

Do not attempt to redesign all eight acts before these foundational states are visually approved.

## 9. Acceptance checks

For every state above:
- capture 1440 × 900, 390 × 844 and 844 × 390 where relevant;
- verify no clipped paper, floating object, accidental overlap or broken crop;
- verify that the object-to-detail transition has a visible origin;
- verify keyboard, touch and reduced-motion behavior;
- verify the existing order and persistence logic;
- compare the actual browser render with the approved reference card and this specification.

A screenshot that only shows a styled modal is not proof that the object-led interaction works.
