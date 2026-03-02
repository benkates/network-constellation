# TODO - Implementation Backlog for Multi-Agent Execution

This backlog is designed for LLM coding agents to implement the app defined in `PLAN.md`.
It is organized by phase, dependencies, and parallel tracks.

## 0. How To Use This File

- Treat each task as an independent work packet unless `Depends on` says otherwise.
- Before starting a task, set status from `todo` to `in_progress` and claim owner.
- After finishing, attach test evidence and set status to `done`.
- Keep changes small and reviewable: target one task per commit (or PR, if you choose to use PRs).
- Do not change schema contracts or renderer interfaces without updating the relevant decision record.

### Status Legend

- `todo`: ready to start
- `in_progress`: actively being implemented
- `blocked`: waiting on dependency/decision
- `done`: completed with acceptance checks

### Priority Legend

- `P0`: critical path for MVP
- `P1`: required for complete MVP but not immediate critical path
- `P2`: polish or optional enhancement within MVP window

---

## 1. Architecture Guardrails (Apply To All Tasks)

1. Mobile-first: iOS/Android via Expo React Native + TypeScript.
2. Offline-first: core flows must work without network.
3. Graph semantics: undirected edges; isolated nodes are allowed.
4. Storage: SQLite source of truth for app data.
5. Visual direction: black space background, white links, star nodes, centered self node.
6. Zoom behavior: when zoomed far out, stars should visually blend into a soft galaxy-like glow.
7. Breathing cadence default: 4s inhale, 6s exhale.

---

## 2. Cross-Agent Roles

- **Agent A (Rendering Lead):** Phase 2A + 2B ownership.
- **Agent B (Data Portability Lead):** Phase 4 ownership after schema freeze.
- **Agent C (Foundation + QA Lead):** tooling, test harness, fixtures, integration checks.
- **Agent D (CRUD + UI Flow):** Phase 1 forms and repository wiring.

If fewer agents are available, merge roles in this order: `C + D`, then `A`, then `B`.

---

## 3. Decision Gates

### Gate G1 - Schema Freeze

- Trigger: Phase 1 core DB contracts complete.
- Required to unlock: full Phase 4 implementation.
- Output artifact: `docs/decisions/ADR-schema-v1.md`.

### Gate G2 - Renderer Stack Decision

- Trigger: Phase 2A spike benchmarks complete.
- Decision: continue with Skia + d3-force or switch to shader-first path.
- Output artifact: `docs/decisions/ADR-renderer-stack.md`.

---

## 4. Phase Backlog

## Phase 0 - Workspace Foundation (P0)

### T0.1 Project Scaffolding
- Status: `todo`
- Priority: `P0`
- Owner: `Agent C`
- Depends on: none
- Scope:
  - Initialize Expo React Native TypeScript app shell.
  - Establish top-level folders: `app`, `features`, `data`, `rendering`, `shared`, `tests`, `docs/decisions`.
  - Add base navigation shell with placeholder screens.
- Acceptance:
  - App boots on iOS and Android simulator.
  - Folder layout exists and is documented in `README.md`.

### T0.2 Tooling and Quality Baseline
- Status: `todo`
- Priority: `P0`
- Owner: `Agent C`
- Depends on: T0.1
- Scope:
  - Configure lint/format/test scripts.
  - Enable strict TypeScript settings and path aliases.
  - Add CI workflow for lint + tests.
- Acceptance:
  - `npm run lint` passes.
  - `npm test` runs in CI.

### T0.3 Dependency Baseline
- Status: `todo`
- Priority: `P0`
- Owner: `Agent C`
- Depends on: T0.1
- Scope:
  - Install and verify: React Navigation, Skia, d3-force, SQLite, Zustand, React Hook Form, Zod.
  - Add a dependency compatibility note in `docs/dependency-notes.md`.
- Acceptance:
  - Build compiles with all dependencies linked.
  - No unresolved native module errors.

### T0.4 SQLite Migration Runner
- Status: `todo`
- Priority: `P0`
- Owner: `Agent C`
- Depends on: T0.1, T0.3
- Scope:
  - Implement migration table and migration execution flow.
  - Add bootstrap path invoked on app startup.
- Acceptance:
  - Fresh install creates DB and records migration versions.
  - Re-running app does not reapply applied migrations.

---

## Phase 1 - Graph Data + CRUD (P0)

### T1.1 Schema v1 Migrations
- Status: `todo`
- Priority: `P0`
- Owner: `Agent D`
- Depends on: T0.4
- Scope:
  - Create `person` and `relationship` tables.
  - Add constraints: one self node rule support, no self-edge, canonical unique pair.
  - Add indexes for list and relationship lookups.
- Acceptance:
  - Migration applies cleanly on fresh DB.
  - Constraint violations produce expected errors.

### T1.2 Undirected Edge Canonicalization Utility
- Status: `todo`
- Priority: `P0`
- Owner: `Agent D`
- Depends on: T1.1
- Scope:
  - Implement helper that orders endpoint IDs into canonical `(person_a_id, person_b_id)`.
  - Integrate helper into create/update relationship write paths.
- Acceptance:
  - Creating `A-B` then `B-A` is treated as duplicate edge.
  - Isolated node creation remains valid.

### T1.3 Repository Layer
- Status: `todo`
- Priority: `P0`
- Owner: `Agent D`
- Depends on: T1.1, T1.2
- Scope:
  - Add repository methods for Person and Relationship CRUD.
  - Add transactional helper for multi-step writes.
- Acceptance:
  - Repositories pass unit tests for CRUD and constraints.

### T1.4 Form Schemas and Validation
- Status: `todo`
- Priority: `P0`
- Owner: `Agent D`
- Depends on: T1.3
- Scope:
  - Person form fields: first name, last name, location.
  - Relationship fields: person A, person B, description, optional dates.
  - Enforce optional date ordering check when both dates present.
- Acceptance:
  - Invalid input displays field-level errors.
  - Valid forms submit and persist successfully.

### T1.5 CRUD Screens and Navigation Flows
- Status: `todo`
- Priority: `P0`
- Owner: `Agent D`
- Depends on: T1.4
- Scope:
  - People list/detail/editor screens.
  - Relationship editor/detail screens.
  - First-launch path creates exactly one self node.
- Acceptance:
  - Full create/edit/delete flows work after app restart.
  - Only one self node can exist.

### T1.6 Schema Freeze ADR (Gate G1)
- Status: `todo`
- Priority: `P0`
- Owner: `Agent C`
- Depends on: T1.1, T1.2, T1.3
- Scope:
  - Record final schema contract for v1.
  - Document migration compatibility assumptions for import/export.
- Acceptance:
  - `docs/decisions/ADR-schema-v1.md` merged.
  - Phase 4 unlocked.

---

## Phase 2A - Visualization Feasibility Spike (P0)

### T2A.1 Benchmark Harness
- Status: `todo`
- Priority: `P0`
- Owner: `Agent A`
- Depends on: T0.3, T1.3
- Scope:
  - Build synthetic graph generator for 50/100/200 nodes.
  - Add reproducible seed support for deterministic comparisons.
- Acceptance:
  - Can load benchmark scenes with repeatable graph shapes.

### T2A.2 Prototype A - Skia + d3-force
- Status: `todo`
- Priority: `P0`
- Owner: `Agent A`
- Depends on: T2A.1
- Scope:
  - Render stars and links with basic interaction.
  - Center self node and run force layout for others.
  - Include far-zoom shared glow experiment.
- Acceptance:
  - Prototype supports pan/zoom/tap.
  - Visual style approximates target art direction.

### T2A.3 Prototype B - Shader-First Fallback
- Status: `todo`
- Priority: `P1`
- Owner: `Agent A`
- Depends on: T2A.1
- Scope:
  - Build minimal fallback renderer focused on glow/twinkle performance.
  - Support enough interaction to compare feasibility.
- Acceptance:
  - Prototype B runs benchmark scenes and outputs metrics.

### T2A.4 Performance + UX Evaluation
- Status: `todo`
- Priority: `P0`
- Owner: `Agent A`
- Depends on: T2A.2, T2A.3
- Scope:
  - Measure FPS, frame-time spikes, memory, interaction latency.
  - Evaluate visual fidelity: star glow, twinkle, galaxy-like shared bloom at far zoom.
  - Produce side-by-side comparison matrix.
- Acceptance:
  - Benchmark report stored at `docs/reports/renderer-benchmark.md`.

### T2A.5 Renderer ADR (Gate G2)
- Status: `todo`
- Priority: `P0`
- Owner: `Agent A`
- Depends on: T2A.4
- Scope:
  - Record go/no-go decision for Skia + d3-force.
  - Document fallback trigger conditions.
- Acceptance:
  - `docs/decisions/ADR-renderer-stack.md` merged.

---

## Phase 2B - Production Graph Renderer (P0)

### T2B.1 Renderer Core Implementation
- Status: `todo`
- Priority: `P0`
- Owner: `Agent A`
- Depends on: T2A.5
- Scope:
  - Implement selected renderer stack.
  - Create stable graph scene component API.
- Acceptance:
  - Renderer module compiles and can be mounted from Galaxy screen.

### T2B.2 Layout Persistence
- Status: `todo`
- Priority: `P1`
- Owner: `Agent A`
- Depends on: T2B.1, T1.3
- Scope:
  - Persist settled node coordinates.
  - Restore coordinates on app relaunch.
- Acceptance:
  - Graph appears stable between sessions with minor drift only when data changes.

### T2B.3 Interaction and Hit Testing
- Status: `todo`
- Priority: `P0`
- Owner: `Agent A`
- Depends on: T2B.1
- Scope:
  - Implement node/edge hit testing.
  - Wire selection to detail navigation.
- Acceptance:
  - Tap node opens person detail.
  - Tap edge opens relationship detail.

### T2B.4 Visual Rules and Zoom States
- Status: `todo`
- Priority: `P0`
- Owner: `Agent A`
- Depends on: T2B.1
- Scope:
  - White links with density-aware opacity.
  - Star size tiers and self-node emphasis.
  - Zoom-level transitions including shared far-zoom galaxy glow.
- Acceptance:
  - Visual acceptance review passes against plan requirements.

### T2B.5 Renderer Regression Tests
- Status: `todo`
- Priority: `P1`
- Owner: `Agent C`
- Depends on: T2B.2, T2B.3, T2B.4
- Scope:
  - Add deterministic fixture tests for layout constraints and interaction behavior.
- Acceptance:
  - Tests catch regressions in selection and basic layout invariants.

---

## Phase 3 - Breathing Mode (P1)

### T3.1 Breathing Timing Engine
- Status: `todo`
- Priority: `P1`
- Owner: `Agent A`
- Depends on: T2B.1
- Scope:
  - Build inhale/exhale state machine for 4s/6s cadence.
  - Expose animation envelope value over time.
- Acceptance:
  - Timing loop runs reliably over long sessions.

### T3.2 Twinkle + Envelope Integration
- Status: `todo`
- Priority: `P1`
- Owner: `Agent A`
- Depends on: T3.1, T2B.4
- Scope:
  - Apply global fade envelope to full graph scene.
  - Add per-node twinkle phase offsets.
- Acceptance:
  - Inhale brightens, exhale dims, twinkle remains subtle and non-distracting.

### T3.3 Breathing Session Controls
- Status: `todo`
- Priority: `P1`
- Owner: `Agent D`
- Depends on: T3.1
- Scope:
  - Add Start/Stop controls and duration presets (1/3/5 min).
  - Persist user preference for last selected duration.
- Acceptance:
  - Sessions start, stop, and auto-complete as expected.

### T3.4 Reduced Motion Support
- Status: `todo`
- Priority: `P1`
- Owner: `Agent D`
- Depends on: T3.2
- Scope:
  - Add reduced-motion mode path with gentler or static transitions.
- Acceptance:
  - Reduced motion setting affects breathing visuals end-to-end.

### T3.5 Breathing Tests
- Status: `todo`
- Priority: `P1`
- Owner: `Agent C`
- Depends on: T3.1, T3.2, T3.3, T3.4
- Scope:
  - Unit tests for timing correctness.
  - Integration tests for start/stop/session completion.
- Acceptance:
  - Tests pass with deterministic timing mocks.

---

## Phase 4 - Export/Import (P0 once G1 passes)

### T4.1 JSON Schema Contract
- Status: `todo`
- Priority: `P0`
- Owner: `Agent B`
- Depends on: T1.6
- Scope:
  - Define versioned JSON format with metadata, people, relationships.
  - Document compatibility expectations.
- Acceptance:
  - Schema doc exists at `docs/contracts/export-import-v1.md`.

### T4.2 Export Pipeline
- Status: `todo`
- Priority: `P0`
- Owner: `Agent B`
- Depends on: T4.1
- Scope:
  - Serialize DB state to versioned JSON.
  - Implement file save flow and user success/error feedback.
- Acceptance:
  - Export produces readable JSON file with valid schema version.

### T4.3 Import Pipeline with Validation
- Status: `todo`
- Priority: `P0`
- Owner: `Agent B`
- Depends on: T4.1
- Scope:
  - Parse selected JSON file.
  - Validate schema, references, and duplicate undirected edges.
- Acceptance:
  - Invalid file is rejected with actionable error messaging.

### T4.4 Transactional Replace-All Import
- Status: `todo`
- Priority: `P0`
- Owner: `Agent B`
- Depends on: T4.3
- Scope:
  - Implement import in a DB transaction.
  - Roll back completely on any validation/write failure.
- Acceptance:
  - Failed import leaves prior data unchanged.

### T4.5 Round-Trip and Corruption Tests
- Status: `todo`
- Priority: `P0`
- Owner: `Agent C`
- Depends on: T4.2, T4.3, T4.4
- Scope:
  - Add round-trip tests for data parity.
  - Add malformed and partial file tests.
- Acceptance:
  - Round-trip test passes with zero data loss.

---

## Phase 5 - Integration, Polish, and QA (P1)

### T5.1 App-Wide Empty/Error/Loading States
- Status: `todo`
- Priority: `P1`
- Owner: `Agent D`
- Depends on: T1.5, T2B.3, T4.4
- Scope:
  - Add consistent UX states across CRUD, graph, breathing, import/export.
- Acceptance:
  - No dead-end screens; all errors have recovery action.

### T5.2 Performance Tuning Pass
- Status: `todo`
- Priority: `P1`
- Owner: `Agent A`
- Depends on: T2B.4, T3.2
- Scope:
  - Optimize render loops and memory behavior for 200-node target.
  - Confirm smooth pan/zoom on target devices.
- Acceptance:
  - Meets agreed performance thresholds from renderer ADR.

### T5.3 End-to-End Regression Suite
- Status: `todo`
- Priority: `P1`
- Owner: `Agent C`
- Depends on: T3.5, T4.5, T5.1
- Scope:
  - Build end-to-end happy-path checks for core user journeys.
- Acceptance:
  - CI green for CRUD, graph interactions, breathing sessions, export/import.

### T5.4 Final Acceptance Review
- Status: `todo`
- Priority: `P1`
- Owner: `Agent C`
- Depends on: T5.2, T5.3
- Scope:
  - Run release checklist and document known issues.
  - Tag MVP readiness recommendation.
- Acceptance:
  - Final report saved to `docs/reports/mvp-readiness.md`.

---

## 5. Suggested Parallel Execution Order

1. Start `T0.1` + `T0.3` in sequence, then `T0.2` and `T0.4`.
2. Run Phase 1 tasks through `T1.6` (Schema Freeze).
3. In parallel after Phase 1:
   - Agent A executes `T2A.*` then `T2B.*`.
   - Agent B begins `T4.*` once `T1.6` is done.
   - Agent C supports tests and integration (`T2B.5`, `T4.5`).
4. Complete Phase 3 once production renderer is stable.
5. Finish Phase 5 and publish readiness report.

---

## 6. Task Packet Template (Copy For Each Agent Run)

Use this template whenever dispatching a task to an LLM agent:

```md
Task ID: <Tx.y>
Objective: <one-sentence outcome>
Scope In: <files/modules agent may change>
Scope Out: <files/modules agent must not change>
Dependencies: <task IDs>
Implementation Notes: <constraints and expected patterns>
Acceptance Checks:
- <command or behavior 1>
- <command or behavior 2>
Deliverables:
- <code changes>
- <tests>
- <short report>
Rollback Plan:
- <how to revert safely if failing>
```

---

## 7. MVP Definition Of Done

MVP is complete when all conditions below are true:

- All `P0` tasks are `done`.
- `G1` and `G2` decision artifacts are merged.
- User can create people and undirected relationships offline.
- Galaxy view supports pan/zoom/select with centered self node.
- Far zoom produces shared galaxy-like glow among stars.
- Breathing mode runs with 4s inhale / 6s exhale and reduced-motion support.
- Export/import replace-all works with validation and rollback safety.
- Regression suite passes in CI.
