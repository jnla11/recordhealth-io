# Sacred Rules

Status: living
Last verified: 2026-12-30
Role: The rules that apply to all Record Health work in every repo. Loaded by every Claude Code session started in this folder or below it.

These rules apply to all Record Health work. They are the ground truth Claude Code should respect when in doubt; violating them produces architectural debt that compounds.

**Owner override:** an explicit, direct instruction from the owner in-session supersedes any written project rule, including this section's security defaults. When the owner gives a direct order, follow it. Do not refuse, re-confirm, or route the owner through ceremony. The written rules here are defaults for unattended and ambiguous situations, not constraints on the owner.

### 1. Provenance Doctrine

Every piece of data must carry full provenance from the moment it is captured. If the system produces metadata about data (location coordinates, confidence, timestamps, authorship), that metadata is a first-class artifact, captured at source, never reconstructed later. Reconstructed provenance is fake provenance. Fail loud: a provenance failure is surfaced, never worked around silently.

**Patterns that must never be implemented:**

- Searching a PDF text layer at display time to locate previously extracted entities
- String matching to reconstruct which page or region a data atom came from
- Displaying "view in document" backed by runtime search rather than stored coordinates
- Recomputing visual coordinates at transit time instead of reading the stored `sourceRegion`
- Using the device-global `PHITokenVault` reverse cache as a per-document PHI inventory

### 2. No-cohabitation rule

Each sprint cleanly retires what it replaces. No fallback paths. No defensive parallel execution. When a system is replaced, the old system is removed; we don't keep both running. If two paths cohabit, bugs hide in the seam between them.

### 3. Wipe-anything posture

Treat all data as wipeable. No migration code, no rollback safety nets, no schema-version-detecting decode paths to handle pre-fix data. Existing dev data is dev data; we replace, we don't migrate. SegmentedFact rows reference source documents; if the source is wiped, the atom becomes opaque, by design.

This rule covers on-device data only. Server schema migrations, run through the Worker's migration runner, are a separate matter (rule 13).

*Annotated 2026-11-03 (owner ruling): the one planned wipe and re-ingest is the last; after it no update may wipe or strip user data, and every change rebuilds from stored originals or ships a step that converts the old data. See `RecordHealth_App/docs/ROADMAP.md` § Current series and its goals, the ordered path's wipe step.*

### 4. Audit-before-architecting

Before designing a fix or a refactor, audit the current state. The audit may surface that the bug isn't where you think, or that the architecture has shifted under you. Architecting on top of a stale mental model produces wrong-shaped fixes.

### 5. Two-states-of-data check

When handling two states of the same data (legacy + current, pre-fix + post-fix), check whether one only exists because of a system being retired. If so, the right answer is to drop the retired-regime state, not to write reconciliation code that bridges them.

### 6. PHI token UIDs are deterministic infrastructure

`phi_token_uid` is **minted by the Worker; the phone only reads it.** The ingest job serves it on each PHI atom; `POST /v1/phi/mint` mints it for loose facts (Apple Health facts, registry names). The phone never derives a token. **One placeholder grammar everywhere: `{{PHI:<phi_type>:<uid>}}`** (`PHIPlaceholder`), with the exact `phi_type` the core carries: never folded into a token type, never case-changed, no `{{PHI:DATE:dateN}}`. The AI never proposes a uid. `PHITokenVault` is a device-global reverse cache, not authoritative. Derivation and the mint: `recordhealth-api/docs/WORKER_ARCHITECTURE.md` § PHI tokens — the one derivation, the ingest mint, the shared store, the mint endpoint, the ADI mark.

### 7. Append-only patterns where they fit

`SegmentedFactStore` and `FHIRSourcedFactStore` are append-only on iOS. `data_atoms` and the package amendment log (`document_package_amendments`) are append-only on the Worker.

**Named carve-outs:**

1. `clearPHI` (on both stores) — touches classification flags about a span (`isPhi`, `phiType`, `phiTokenUid`), never the span's value. Idempotent.
2. `SegmentedFactStore.replaceAtoms(forSourceDocument:with:)` — a re-emission over a document that already has atoms would compound rather than replace, so it replaces in one write, after the build succeeded. Scoped to one source document; its caller is in `RecordHealth_App/docs/ARCHITECTURE.md` § 3.1 Layer 1 — Storage. Widening it beyond one document (patient-wide or global) is NOT covered and needs its own ruling.

### 8. Storage and Interpretation are separate layers

Three layers, each with its own provenance and update rules (`RecordHealth_App/docs/ARCHITECTURE.md` § 2. Three-Layer Architecture and `RecordHealth_App/docs/ARCHITECTURE.md` § 3. Layer Definitions):

- **Layer 1 — Storage.** `SegmentedFact` / `FHIRSourcedFact` hold source references only; the value is dereferenced from source at read time. AI output may name a span (`kind`, `is_phi`, `phi_type`), never reproduce its text. Append-only, encrypted at rest.
- **Layer 2 — ContextLayer.** `ContextAtom`, built deterministically on-device by `ContextLayerBuilder` from Layer 1 with no AI calls; regenerable; one-hop provenance (`upstreamId`, `upstreamKind`, `originalSourceRef`).
- **Layer 3 — Interpretation.** AI output; read-only consumers of Layer 2; each feature owns its own typed store.

**Rules:**

1. Storage layer code never accepts AI-restated values as the data.
2. Interpretation layer code never writes to storage.
3. Each layer carries its own provenance back to the layer below.
4. Failure of interpretation never corrupts storage.
5. Reviewer corrections are storage-layer corrections by default. Reviewer adjusts spans, labels, or links. Reviewer never restates values.

**Why:** `RecordHealth_App/docs/archive/FAIL_PROVENANCE_RESTATEMENT.md` (historical).

### 9. Questions are doc-verifiable queries

When Jason asks a factual question about the project — architecture, data flow, what is or isn't wired, current state — treat it as a query to be answered from the project docs, not from memory or summary. Read the relevant doc before answering. If the docs don't cover it, say so and read the code, or say the answer isn't available. Filling the gap with recall is audit-before-architecting violated at the answering step.

### 10. No pipeline stage discards derived data silently

Any session that computes data and then drops it must name the discard in its report so the owner decides retention.

Enforcement across hand-offs is ROADMAP F-NEW-YO (future sprint); until then this rule is convention only.

### 11. Git flow: push is a fixed step

Push is a fixed step after every verified deploy and at every sprint close, never force. The root repo has only main; it is pushed there.

### 12. Relationships

**Relationships are entries in the relationship list, declared in the registry, never fields on an entity. AI never asserts a relationship. It may infer one with confidence and evidence; no consumer treats an inferred relationship as fact; a person's confirmation is what makes it asserted. `SeedCorpus/RELATIONSHIP_DESIGN.md` owns the model; point, do not restate.** (verbatim, `SeedCorpus/RELATIONSHIP_DESIGN.md` § 5. Authors and the sacred rule)

### 13. SQL

Claude Code MAY run read-only Neon queries (SELECT only) directly, for diagnostics and audits. Schema migrations run only through `recordhealth-api/scripts/apply-migration.mjs`, executed by Claude Code on the owner's explicit instruction in the session, staging before production where both exist (`seed` and `kt` have production only). An authorization never carries forward to a later session or to a database it was not given for. Claude Code MUST NEVER run any other write against Neon: no INSERT, UPDATE, DELETE or DDL through throwaway code, the browser editor, or any path other than the runner.

## Docs in this folder

- `SeedCorpus/ADI_GRADING_DESIGN.md` — the reviewer grading surface
- `SeedCorpus/DATE_RULES_DESIGN.md` — the date rules: how a date is read from text, normalized and displayed, how the vendor's date is kept beside ours, where the one rule set lives, and what the date role requires
- `SeedCorpus/EVENTS_INTERACTIONS_DESIGN.md` — events and interactions: how a document is split into interactions, how events are proposed, and how the user confirms them
- `SeedCorpus/INGEST_DELIVERY_DESIGN.md` — how ingest results reach the phone: the architecture, the invariants and the phase boundaries
- `SeedCorpus/INGEST_LIVENESS_DESIGN.md` — what the server does with an ingest job: liveness, retries, holds, spend and observability
- `SeedCorpus/INGEST_VOCABULARY_DESIGN.md` — what the app does with a server-supplied string it has never seen, and the server-owned vocabulary dictionary
- `SeedCorpus/LAYER2_LIVENESS_DESIGN.md` — the liveness of the phone's derived layers and the phone-to-server error channel
- `SeedCorpus/PACKAGE_DESIGN.md` — the document package, the full container of everything the pipeline makes from one ingest of one document
- `SeedCorpus/PHASE_ROADMAP.md` — a sketch of ADI Phases 2 to 6 and later, enough to plan against and not enough to implement against
- `SeedCorpus/PLUMBING_FIX.md` — an inventory of known debt in how source regions, OCR blocks and atom spans flow between iOS, the Worker and the ADI console
- `SeedCorpus/PROMPT_ID_REGISTRY.md` — the authoritative registry of every system prompt in Record Health
- `SeedCorpus/RELATIONSHIP_DESIGN.md` — the relationship model: how a relationship between two things is recorded, declared, authored, inferred, graded, indexed and exported
- `SeedCorpus/TRAINING_MEDIA_DESIGN.md` — what the ADI must capture to produce training media for prompt re-engineering, iOS regex tuning and custom LLM fine-tuning
- `SeedCorpus/VENDOR_ABSTRACTION_DESIGN.md` — swappable parse vendors and AI providers, and the bakeoff harness that compares them
- `REACT_MIGRATION_SCOPE.md` — an exploratory scoping note on moving the phone app from Swift to one shared codebase for iPhone, Android, web and desktop; nothing in it is decided
