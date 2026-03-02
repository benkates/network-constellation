# Friend Network Visualization App - Detailed Plan

## 1) Product Vision

Build a private, offline-first iOS/Android app that helps users visualize their support network as a star field in space:
- People are stars (nodes)
- Relationships are white links (edges)
- Background is black/space-like
- The user ("me") is centered
- A calming "breathing mode" animates twinkling + fade in/out synced with inhale/exhale

This is a therapeutic reflection tool first, and a social/collaboration product later.

---

## 2) Confirmed MVP Requirements

### Platform + Scope
- Target: iOS + Android
- App type: Private single-user
- Graph type: Undirected, person-to-person links allowed between any two people
- Scale target: Up to 200 nodes
- Offline-first: Yes
- Security/compliance: Basic privacy defaults, no formal compliance
- Auth: No auth in v1
- Data portability: Export/import local data file
- Relationship dates:
  - `dateMet` optional
  - `lastInteractedDate` optional
  - store only in v1 (no timeline UI yet)

### Data input requirements
- Person fields:
  - first name (required)
  - last name (required)
  - location (free text, required)
- Relationship fields:
  - description (free text, required)
  - date met (optional)
  - last interacted date (optional)

### Visual/interaction requirements
- Space aesthetic:
  - black background
  - star-like nodes
  - white links
- User is central in network visualization
- "Light up" mode:
  - twinkling stars
  - global fade in/out
  - breathing sync: 4s inhale (fade in), 6s exhale (fade out)
  - runs for a set duration

---

## 3) Recommended Tech Stack (MVP)

### Frontend
- **React Native + Expo + TypeScript**
  - Fast mobile delivery and native-feeling UX
  - Strong ecosystem and tooling
- **React Native Skia**
  - High-performance custom rendering for stars/glow/twinkle effects
  - Better control over therapeutic visual style than WebView-based graph libs
- **d3-force**
  - Force-directed layout engine for node positioning
  - Pin/fix self node to center, allow others to settle around it
- **React Navigation**
  - App navigation structure

### Local Data Layer
- **SQLite** (`expo-sqlite`)
  - Reliable offline-first storage
  - Good fit for graph-like relational data and filter queries
- Optional helper ORM/query layer:
  - `drizzle-orm` or lightweight SQL wrapper if desired
  - Keep schema explicit and migration-friendly

### State + Forms
- **Zustand** (lightweight app state)
- **React Hook Form + Zod**
  - Form handling + validation

### Export/Import
- Expo File APIs for selecting, writing, and reading local files
- JSON file format with schema versioning

---

## 4) Why This Stack vs Alternatives

### Sigma.js / Cytoscape / vis-network
- Great graph tooling, but in React Native they usually require WebView wrappers
- Harder to achieve polished native animation + therapeutic visual tone
- More bridge overhead and style constraints

### Skia + d3-force (recommended)
- Native rendering feel
- Fine-grained animation control (twinkle, glow, breathing sync)
- Cleaner long-term path for emotionally intentional UI

---

## 5) Proposed Information Architecture

### Core Screens
1. **Onboarding / First Launch**
   - Explain app intent
   - Create “Me” node (required)
2. **Galaxy View (Home)**
   - Fullscreen graph visualization
   - Center self node
   - Tap nodes/edges for details
   - CTA: Add person / Add relationship
   - CTA: Start breathing mode
3. **People List / Search**
   - Fast list management for up to 200 nodes
4. **Person Editor**
   - first name, last name, location
5. **Relationship Editor**
   - select two people
   - description
   - date met (optional)
   - last interacted date (optional)
6. **Relationship Detail**
   - full free-text description and metadata
7. **Settings**
   - breathing duration presets
   - export/import data
   - visual intensity toggles

---

## 6) Data Model (v1)

### Person (Node)
- `id` (UUID, PK)
- `first_name` (TEXT, required)
- `last_name` (TEXT, required)
- `location` (TEXT, required, free text)
- `is_self` (BOOLEAN, required, exactly one true)
- `created_at` (ISO timestamp)
- `updated_at` (ISO timestamp)

### Relationship (Edge, Undirected)
- `id` (UUID, PK)
- `person_a_id` (FK -> person.id, required)
- `person_b_id` (FK -> person.id, required)
- `description` (TEXT, required)
- `date_met` (DATE nullable)
- `last_interacted_date` (DATE nullable)
- `created_at` (ISO timestamp)
- `updated_at` (ISO timestamp)

### Constraints
- `person_a_id != person_b_id`
- Canonical undirected edge storage rule:
  - Always store smaller UUID in `person_a_id`, larger in `person_b_id`
  - Unique index on (`person_a_id`, `person_b_id`) to prevent duplicates
- Exactly one self node (`is_self = true`)

---

## 7) Graph Layout + Rendering Plan

### Layout behavior
- Fix self node at viewport center
- Use force simulation for others:
  - repulsion force to avoid overlap
  - link distance based on constant default
  - gentle centering force around self
- Persist last settled coordinates for smoother re-open performance

### Visual style
- Background: deep black with subtle noise/gradient for depth
- Nodes:
  - small stars with glow halo
  - self node slightly larger and brighter
- Zoomed-out galaxy effect:
  - progressively increase a soft shared bloom so nearby stars visually blend
  - at far zoom, the graph reads as one luminous galaxy-like mass
- Links:
  - thin white lines
  - opacity reduced when graph is dense
- Labels:
  - hidden by default at full zoom-out
  - appear on selection or zoom threshold

### Interaction
- Pan + pinch zoom
- Tap node: open person detail
- Tap edge: open relationship detail
- Long-press blank space: quick add person
- Long-press node: quick link flow

---

## 8) Breathing Mode (Therapeutic Animation)

### Cadence (v1 default)
- Inhale: 4 seconds -> global luminance ramps up
- Exhale: 6 seconds -> global luminance ramps down

### Animation layers
1. **Global envelope**
   - Multiplies entire graph brightness/opacity with easing
2. **Twinkle oscillator**
   - Each node has a slight phase offset + amplitude variance
   - Keeps organic star feel while synchronized to global breath
3. **Session control**
   - Start button
   - Duration options (e.g., 1, 3, 5 minutes)
   - Optional gentle haptic at inhale/exhale boundaries (if desired later)

### Accessibility
- Provide reduced-motion mode
- Keep non-flashing constraints to avoid seizure-risk patterns
- Offer animation intensity slider

---

## 9) Offline-First and File Portability

### Local-first behavior
- All create/edit/delete operations write to SQLite immediately
- No dependency on internet for core functionality

### Export
- Export a versioned JSON snapshot:
  - metadata (`appVersion`, `schemaVersion`, `exportedAt`)
  - people array
  - relationships array

### Import
- Validate schema/version
- Validate referential integrity
- Detect duplicate IDs and edge collisions
- Import modes:
  - Replace all
  - Merge (optional future enhancement)

### Privacy basics
- Keep data on device only in v1
- Avoid analytics by default (or keep fully local)
- Optional app lock (biometric/PIN) as near-term enhancement

---

## 10) Validation Rules

### Person form
- first name: required, trimmed
- last name: required, trimmed
- location: required, free text, trimmed

### Relationship form
- person A and person B required and distinct
- description required
- date met optional valid date
- last interacted date optional valid date
- if both dates set, `lastInteractedDate >= dateMet` (recommended validation)

---

## 11) Performance Targets (Up to 200 Nodes)

- Initial graph load under ~1s on modern devices
- Maintain smooth pan/zoom (target 60fps, acceptable dips during heavy interactions)
- Precompute/freeze layout after settling
- Re-run layout incrementally when adding/removing nodes
- Minimize label rendering cost at low zoom levels

---

## 12) Testing Plan

### Unit tests
- Data validation (forms, date logic)
- Relationship canonicalization for undirected edges
- Import/export schema validation

### Integration tests
- Create/edit/delete person
- Create/edit/delete relationship
- Import/export round trip without data loss

### UI tests (happy paths)
- Add person and relationship from empty state
- Select node/edge and view details
- Start and stop breathing mode

### Manual checks
- Low-memory devices
- Offline mode behavior
- Visual readability in different screen sizes

---

## 13) Detailed Implementation Plan (For LLM Coding Agents)

This section is the execution blueprint for follow-on coding agents. Work is grouped by phase, with decision gates and parallel tracks.

### Phase 0: Workspace Foundation (Milestone 0)
**Goal:** Create a stable baseline so multiple agents can contribute safely.

**Deliverables**
- Expo React Native TypeScript app scaffolding
- Lint/test/format scripts and CI checks
- SQLite migration framework and seed entry points

**Todos**
- Create folder structure (`app`, `features`, `data`, `rendering`, `shared`, `tests`)
- Configure TypeScript strict mode and path aliases
- Add core dependencies (Skia, d3-force, SQLite, navigation, form libs)
- Add test setup (unit + integration harness)
- Add schema version table and migration runner
- Add initial app shell screens and navigation routes

**Exit criteria**
- Project boots on iOS and Android simulators
- Lint and test commands run successfully
- Empty SQLite DB initializes with migration versioning

### Phase 1: Graph Data + CRUD (Milestone 1)
**Goal:** Make people and relationships fully manageable offline.

**Deliverables**
- Person/Relationship schema, repositories, and validation
- Create/edit/delete flows and detail screens
- Exactly one self node created on first launch

**Todos**
- Implement migrations for `person` and `relationship` tables
- Implement undirected edge canonicalization helper
- Implement unique constraint on canonical (`person_a_id`, `person_b_id`)
- Build Person form (first, last, location)
- Build Relationship form (A, B, description, optional dates)
- Add form validation and error presentation
- Add repository tests for CRUD and constraints

**Exit criteria**
- CRUD works offline with app restarts
- Duplicate undirected edge creation is prevented
- Self node uniqueness is enforced

### Phase 2A: Visualization Feasibility Spike (Milestone 2 refinement)
**Goal:** Validate that Skia + d3-force meets product requirements before full lock-in.

**Deliverables**
- Prototype renderer with 50/100/200 node benchmark scenes
- Performance and UX assessment report
- Architecture decision record (ADR) with go/no-go recommendation

**Todos**
- Build benchmark harness with synthetic graphs and real-like distributions
- Implement prototype A: Skia + d3-force baseline
- Measure FPS, frame time spikes, memory, interaction smoothness
- Validate key visuals: star glow, twinkle, zoomed-out galaxy shared bloom
- Validate interaction quality: pan/zoom/tap hit-testing
- Compare fallback option: shader-first rendering approach prototype
- Produce decision matrix (quality, performance, complexity, maintainability)

**Decision gate**
- If Skia + d3-force hits targets, proceed to Phase 2B
- If not, switch Milestone 2 implementation path to shader-first renderer

### Phase 2B: Production Graph Renderer (Milestone 2)
**Goal:** Build the production visualization path selected by Phase 2A.

**Deliverables**
- Galaxy view renderer
- Stable layout and interaction system
- Visual rules for star/link/label rendering

**Todos**
- Implement centered self node with force-simulated surrounding nodes
- Persist and restore settled coordinates
- Implement link rendering (white, density-aware opacity)
- Implement node rendering (size tiers, halos, self-node emphasis)
- Implement zoom-level style transitions including galaxy shared bloom
- Implement hit-testing for node/edge selection
- Add regression tests for deterministic layout constraints

**Exit criteria**
- Smooth interactions on target devices at up to 200 nodes
- Visual requirements match product vision
- Selection and navigation from graph are reliable

### Phase 3: Breathing Mode (Milestone 3)
**Goal:** Add therapeutic animation behavior synced to breathing cadence.

**Deliverables**
- Guided 4s inhale / 6s exhale light cycle
- Twinkle overlay synchronized with global envelope
- Reduced-motion-compatible mode

**Todos**
- Implement breathing timing engine and state machine
- Apply global luminance envelope to rendered graph
- Add per-node twinkle phase offsets and amplitude variance
- Add session presets (1/3/5 min) and stop/resume controls
- Add reduced-motion fallback behavior
- Add tests for cycle timing correctness

**Exit criteria**
- Animation cadence is stable and visually calming
- Breathing start/stop controls are reliable
- Reduced-motion setting works end-to-end

### Phase 4: Data Portability (Milestone 4)
**Goal:** Support safe offline export/import with schema validation.

**Deliverables**
- JSON export/import flows with validation and rollback protection
- Clear user feedback for success/failure

**Todos**
- Define versioned JSON schema contract
- Implement export serializer and file save flow
- Implement import parser and strict schema validation
- Validate referential integrity and duplicate edge rules
- Implement import transaction + rollback on failure
- Add import mode `replace all` for MVP
- Add round-trip tests and malformed-file tests

**Exit criteria**
- Exported files can be re-imported without data loss
- Invalid files fail safely with actionable errors

### Phase 5: Parallelization Strategy (Multi-Agent)
**Goal:** Reduce total delivery time while preserving architecture quality.

**Recommended split**
- **Agent A (lead):** Phase 2A feasibility spike + ADR + Phase 2B kickoff
- **Agent B:** Phase 4 export/import in parallel once Phase 1 schema is stable
- **Agent C:** QA harness, fixtures, and test automation support across phases

**Coordination todos**
- Freeze schema contract before Agent B starts import/export implementation
- Publish renderer interface contract before Phase 2B implementation branches
- Hold decision checkpoint after Phase 2A before full renderer build
- Merge through small PRs with daily integration checks

### Phase 6: Polish + QA (Milestone 5)
**Goal:** Reach production-ready quality and performance.

**Deliverables**
- Refined UI states, accessibility, and performance tuning
- Final acceptance checklist and release candidate build

**Todos**
- Improve empty/loading/error states across all screens
- Profile and optimize render hot paths
- Validate low-memory and older device behavior
- Run full regression suite (CRUD, rendering, breathing, import/export)
- Run final UX pass on readability and emotional tone

**Exit criteria**
- All acceptance checks pass
- App quality is release-candidate ready

### Prompting Guidance for LLM Implementation
- Require each agent task prompt to include: scope boundaries, touched files, acceptance tests, and rollback instructions.
- Require each PR/task output to include: what changed, why, test evidence, and open risks.
- Require agents to avoid schema/interface drift without explicit checkpoint approval.

---

## 14) Risks and Mitigations

- **Risk:** Graph clutter with many nodes  
  **Mitigation:** smart zoom behavior, selective labels, optional grouping later
- **Risk:** Performance regressions with animation + interactions  
  **Mitigation:** freeze settled layout, minimize re-renders, Skia optimization
- **Risk:** Import data corruption  
  **Mitigation:** strict schema validation and safe rollback on import failure
- **Risk:** Emotional UX mismatch  
  **Mitigation:** user testing early on breathing mode tone, pacing, and visuals

---

## 15) Future Extensions (Post-MVP)

- Reminders to reconnect based on `lastInteractedDate`
- Gentle journaling prompts tied to node selections
- Guided breathing playlists/sessions
- Optional cloud backup + cross-device sync
- Shareable read-only snapshot exports
- Insight views (support clusters, neglected ties, recent support moments)

---

## 16) Immediate Next Actions

1. Scaffold Expo RN project with TypeScript, Skia, d3-force, SQLite.
2. Implement schema + migrations for Person/Relationship with undirected edge constraints.
3. Build CRUD forms and list screens.
4. Build first graph renderer with centered self node.
5. Add breathing mode animation loop and duration controls.
6. Add JSON export/import with schema validation.
