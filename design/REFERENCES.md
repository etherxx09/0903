# TIANYA Visual Reference Study

Status: research draft for V1.8. References are used to extract principles, not to copy layouts, assets, brand identities, or text.

## Reference hierarchy

1. **TIANYA source artwork and approved decisions remain authoritative.** External references must not overwrite the Kopitiam's existing visual identity, scene geometry, character identity, narrative, or approved interactions.
2. **Primary references** help with the exact design problem: illustrated café as a navigable world, paper objects as interface, and object-led storytelling.
3. **Secondary references** contribute one specific technique: archival browsing, mobile menu information design, or scene choreography.
4. No reference authorizes copying a third-party asset, logo, copy, or complete composition.

## Reference cards

### R01 — Pen Nenemu / Kobito
Source: https://kobito.co/works/nenemu.html

- Type: illustrated café website / environmental navigation.
- Observe: the café interior is the navigational world; shelves, tables, chairs, plants, menu and small details belong to one illustrated environment.
- Borrow for TIANYA: object-based navigation; scene details can be clickable without becoming conventional buttons; visual continuity between environment and content.
- Do not borrow: its exact collage style, character art, colors, or older site technology.
- Target: SceneStage, TableObject, scene navigation and object hotspots.

### R02 — Sebastiano / Polyarix
Source: https://polyarix.com/works/sebastiano

- Type: story-driven restaurant website.
- Observe: a restaurant story is divided into scenes; the timeline, characters, props, menu and interaction are designed as one experience. The project describes nine scenes and a scroll-controlled GSAP timeline.
- Borrow for TIANYA: scene choreography, clear action beats, transitions with narrative cause, and a menu that belongs to the story.
- Do not borrow: 3D jungle world, character designs, high-energy motion or its exact navigation.
- Target: eight-act scene transitions, service sequence, object-state changes.

### R03 — Kugutsusou / Shioya Ayumi
Source: https://www.gentosha.jp/article/26072/

- Type: illustrated café spatial drawing.
- Observe: dense but legible environmental detail; furniture, counter, lamps, shelves, cups and patrons communicate the character of a real place.
- Borrow for TIANYA: detail density, object scale, environmental relationships, and the balance between large spatial masses and small discoveries.
- Do not borrow: its isometric projection or exact architecture.
- Target: environmental detail inventory and scene-completeness review.

### R04 — Paper Plane Café / nrthbnd
Source: https://www.nrthbnd.studio/work/paper-plane

- Type: café identity and website.
- Observe: a receipt-like central layout sits within an illustrated neighborhood; hand-drawn graphics and paper textures make practical information part of the café's world.
- Borrow for TIANYA: the receipt can be a meaningful scene object and an organizing device, not a detached modal or floating dashboard card.
- Do not borrow: its blue-and-white identity, exact receipt layout, logo or copy.
- Target: ReceiptObject, order summary, paper layer and scene composition.

### R05 — Vanta, on paper / Aamra Studio
Source: https://aamra.in/orchard-v3/vanta-coffee

- Type: paper-first café website.
- Observe: paper slats, hand-drawn frames and a paper surface are used to reveal the café and carry the visual language across sections.
- Borrow for TIANYA: paper can be a spatial material and transition device; a paper object can unfold into a reading surface while preserving its origin.
- Do not borrow: the exact VANTA wordmark, ring motif or page structure.
- Target: PaperObject, Kit, menu unfold and reading transitions.

### R06 — Oxi Tea Room / Studio Kudji
Source: https://www.studiokudji.com.au/projects/oxi-tea-room

- Type: illustrated mobile-first digital menu.
- Observe: illustrations lead the design; individual dishes have their own artwork, while the menu remains readable and practical on a phone.
- Borrow for TIANYA: food objects need coherent, individually art-directed illustrations; menu information must remain legible and easy to browse.
- Do not borrow: its exact food illustrations, color palette or menu taxonomy.
- Target: menu, food object states, dish detail and mobile menu layout.

### R07 — The Boat / SBS, Matt Huynh, Distil Immersive
Sources:
- https://www.distil.im/projects/the-boat
- https://www.matthuynh.com/stories/theboat-9rw43

- Type: interactive illustrated graphic novel.
- Observe: hand-drawn art is prepared as separate digital assets; the project combines layered illustration, animation, sound and carefully paced text. The production account describes more than 300 hand-drawn illustrations and 59 custom animated sequences.
- Borrow for TIANYA: asset separation, scene-specific animation, text-image choreography, and motion that communicates narrative rather than decoration.
- Do not borrow: the monochrome ink aesthetic, subject matter or exact effects.
- Target: asset pipeline, service animation, food-state transitions and scene motion.

### R08 — The Andy Warhol Museum / Time Capsule 21
Source: https://www.warhol.org/timecapsule/time-capsule-21/

- Type: digital object archive.
- Observe: more than 50 archival objects—including notes, cards, photographs, records and newspaper material—can be explored by theme.
- Borrow for TIANYA: objects themselves can be entry points into history; categories and context should help visitors understand why an object matters.
- Do not borrow: the exact archive grid, typography or Warhol branding.
- Target: city archive, historical objects, object detail and source context.

### R09 — Archive of Us
Source: https://www.archiveofus.net/

- Type: participatory personal-object archive.
- Observe: participants document an everyday object, reflect on its personal connection, and create a small collage keepsake.
- Borrow for TIANYA: the relationship between an object, a memory, a written response and a take-away artefact.
- Do not borrow: its exact participation form or visual identity.
- Target: co-reading, memory notes, object stories and keepsake logic.

### R10 — Historisches Museum Frankfurt / MESO
Source: https://meso.design/en/projects/historisches-museum-frankfurt-participative-playable-object-archive-for-cultural-history-museum

- Type: participatory everyday-object archive.
- Observe: 1,500 objects are grouped into themes; the archive supports browsing, object details, public contributions and two-person games.
- Borrow for TIANYA: category browsing, a clear object-detail hierarchy, and contribution flows that connect a visitor's own object/story to an existing collection.
- Do not borrow: the exact shelf interface or museum visual system.
- Target: city archive navigation, archive detail, visitor contribution and shared interaction.

## Reference-to-implementation protocol

A URL alone is not a usable design instruction. For every reference that Codex uses, create a reference card with:

1. Source URL and capture date.
2. Exact page/state and viewport (desktop and mobile where available).
3. Screenshot or short screen recording stored locally in design/reference-captures/. Do not commit third-party screenshots to this public repository unless rights permit; keep the directory gitignored.
4. Three to five observations about composition, material, hierarchy, interaction or motion.
5. One or two principles to borrow.
6. Explicit list of what must not be copied.
7. TIANYA target component/scene and the exact code change the reference informs.
8. Acceptance condition that can be checked in a browser screenshot or interaction test.

Codex must compare the captured reference and the TIANYA implementation side by side. It must not report that it has studied a reference merely because it opened the URL.

## Priority for the first implementation pass

1. Main tabletop composition and its object hierarchy.
2. Kit / corner paper as a physical paper object.
3. Receipt integrated into the tabletop.
4. Menu and individual food illustrations.
5. Object-led archive and reading transitions.
6. Responsive restaging that preserves the scene on mobile.

## Important

The existing TIANYA artwork is the visual source of truth. External references are technique and interaction references. New generated artwork must be designed to match the existing source artwork and must be reviewed before it replaces or supplements any approved asset.
