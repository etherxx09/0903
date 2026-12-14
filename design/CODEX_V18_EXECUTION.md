# TIANYA V1.8 — Codex First Production Pass

Use this brief to begin implementation, not to produce another planning-only report.

## Read first

- Root AGENTS.md
- .agents/skills/tianya-art-direction/SKILL.md
- design/DESIGN.md
- design/REFERENCES.md
- design/ASSET_BIBLE.md
- design/STYLE_LOCK.md
- design/UIUX_SPEC.md
- tianya-v17/V17.md

Explicitly invoke the tianya-art-direction skill. For general UI craft, optionally install the open-source Better Design skill with `npx skills add Moddingflow/better-design --skill better-design` and select Codex. Use it for layout critique and implementation quality only; TIANYA's own design files always override generic style suggestions. Do not spend the session installing multiple overlapping skills.

## 0. Protect the baseline

1. Work on branch feat/tianya-v18-visual-research.
2. Inspect the repository and the current V1.7 source ZIP.
3. Extract the ZIP into a temporary working directory; do not overwrite the archive or original artwork.
4. Confirm the source package matches the V17.md baseline and record its file list. Reconcile the documented 19-WebP count with the 24 files currently visible in tianya-v17/art/ against the ZIP's ASSET_MANIFEST.csv and SCENE_GRAPH.csv; do not guess which assets are masters or derivatives.
5. Preserve all approved narrative, interactions, order state, 15 supported order combinations and browser storage keys tianya3 / tianya.paper.16.
6. Do not delete, reset or migrate user data.
7. Do not replace any approved artwork.

If the ZIP cannot be extracted, stop only the code implementation and report the exact blocker. Continue with reference and visual asset analysis that is possible from the repository's existing files.

## 1. Inspect before redesign

Run the existing project as documented in V17.md:
- Node 24;
- npm ci;
- npm run dev;
- npm run build;
- npm test;
- npm run test:editor;
- node visual.mjs;
- node journey-check.mjs;
- node device17.mjs where a live URL is available.

Do not invent test results. Record actual commands and outcomes.

Capture the current browser baseline at:
- 1440 × 900;
- 844 × 390;
- 390 × 844.

Inspect at least:
- main table resting state;
- selected food / menu state;
- Kit resting and open states;
- receipt resting and updated states;
- serving state;
- mobile object index / scene state.

## 2. First production target: one complete tabletop scene

Do not redesign all eight acts yet.

Create a high-fidelity, working vertical slice of the main tabletop with these relationships:

### Main table
- The illustrated restaurant/table remains the main visual world.
- Use the actual source artwork and maintain its camera angle.
- Food and drink objects should feel placed on the table, not like unrelated product cards floating above it.
- Establish foreground, middle ground and background through scale, overlap, occlusion and contact.
- Labels should be contextual and restrained; do not put a small rectangular label under every object by default.

### Kit / corner paper
- Keep it as a physical paper object.
- It should rest lower in the scene and feel casually placed, with part of its edge or sheet naturally visible.
- It must not become a toolbar or a detached navigation strip.
- Opening it should visibly originate from its resting position; closing it returns to the same position.
- Keep its visual connection to the tabletop on mobile.

### Order receipt
- Keep it inside the visual composition of the tabletop.
- It should be a paper artefact with believable scale, edge, slight angle and relation to the table.
- It updates from the existing order state.
- It may expand into a readable detail view, but the expansion must originate from the receipt and preserve the scene context.
- Do not use a centered generic modal as the default.
- Do not pin it to an unrelated viewport corner if that breaks its relationship with the table.

### Mobile
- Recompose the same illustrated world for portrait and landscape.
- Do not shrink the scene into a tiny banner and move all meaningful objects into a dark card stack below.
- Keep the table, food, Kit and receipt perceptibly related.
- Use a deliberate object index only as a supplementary access method, not as a replacement for the scene.

## 3. Style consistency gate — mandatory

Before integrating any new image, compare it to the source masters:
- room.webp;
- table.webp;
- menu.webp;
- kopi.webp;
- teh.webp;
- toast0.webp;
- egg0.webp;
- arm.webp.

The new image must match:
- colored-pencil / wax-pencil marks;
- translucent pigment and visible hatching/stippling;
- imperfect warm contours;
- original warm cream/yellow, coral, muted teal/blue and ochre/brown color relationships;
- diffuse light and painterly low-contrast shadows;
- camera angle, perspective, object scale and contact point;
- original level of detail and edge softness.

Reject photorealism, glossy 3D, flat vector illustration, generic stock assets, hard white sticker borders, neon colors, uniform black outlines, fake lettering and unsupported props.

Do not generate a batch yet. If an image-generation/editing tool is available, produce at most one pilot asset for the first missing object. Use the actual source master images as references, not just a text description. Keep the background transparent when the object must move independently. No generated text, logo or labels. Show the pilot next to its master at 100%, in-scene size and thumbnail size. Mark PASS / REVISE / BLOCKED and wait for creator approval before producing the family.

If no suitable image tool or actual image reference input is available, do not pretend that a text-only prompt guarantees consistency. Create a precise asset brief and implement with approved existing artwork until the creator can review a pilot.

## 4. Reference learning — no URL-only claims

For the first pass, prioritize:
- Pen Nenemu: illustrated café as a navigable environment.
- Sebastiano / Polyarix: restaurant narrative divided into designed scenes.
- Paper Plane Café: receipt integrated into an illustrated world.
- Vanta, on paper: paper as both material and transition.
- Oxi Tea Room: illustrated menu and mobile readability.
- The Boat: layered hand-drawn assets, scene choreography and animation.

For each reference actually used:
1. Inspect the exact page and relevant state.
2. Capture the page at the viewport needed for comparison.
3. Record 3–5 observations.
4. State what principle is transferable.
5. State what must not be copied.
6. Map it to a TIANYA component and a specific implementation change.
7. Compare the final TIANYA result with the capture.

If access is blocked, mark the reference unverified and do not claim to have studied it.

## 5. UI component and asset architecture

Inspect the existing implementation before adding components.

Keep the current state/data architecture. Refactor only when needed for:
- scene coordinate space and layer order;
- independent objects with stable anchors;
- paper-object rest/open/expanded states;
- receipt content derived from existing order state;
- responsive composition;
- motion that has a clear narrative cause.

Prefer a small number of reusable, scene-specific components over a new UI framework.

New image assets must have a provenance record, source master, scene/state, anchor, dimensions, transparency, approval status and intended use.

## 6. Visual review and acceptance

Capture after screenshots at 1440 × 900, 844 × 390 and 390 × 844.

Review:
- overall hierarchy;
- table perspective;
- Kit placement and paper material;
- receipt integration;
- food/cup scale and contact;
- overlap and occlusion;
- image alpha / halos;
- texture and mark consistency;
- type size and contrast;
- touch targets and mobile reachability.

A successful build is not visual acceptance. A pretty isolated mockup is not an implemented experience.

## 7. Deliverables

Do the work and provide:
1. Working local preview or deployed preview URL.
2. Before/after screenshots at the three viewports.
3. A list of source files and components changed.
4. A short reference-to-change map.
5. A style consistency review for each new or modified asset.
6. Build/test results with exact commands.
7. A short list of blocked items and the source material needed.

Do not finish by giving another long plan. Finish with a working tabletop vertical slice or a precise blocker that explains why it cannot be built yet.
