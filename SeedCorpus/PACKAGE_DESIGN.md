# Document Package Design

Status: design
Last verified: 2026-12-30
Version: 2
Role: The design of the document package, the full container of everything the pipeline makes from one ingest of one document.

In this document "package" means one ingest of one document. The owner's word "package" means the patient package, the whole collection of one patient's documents (`ADI_GRADING_DESIGN.md`, GR-701 to GR-707).

Absorbs F-NEW-MQ (app-side result package import) and F-NEW-QG (per-document package fidelity), and is the precondition for F-NEW-QF (ADI grading sprint) and for the bakeoff in `VENDOR_ABSTRACTION_DESIGN.md` § 4. The bakeoff harness ⟲. Grounded in four audits run 2026-08-26/27: the Worker-side ADI gap matrix, the phone-side field trace, the repair failsafe audit (repair sprint shipped), and the ADI package-storage audit.

**Owner rulings, fixed points of the design:**

- R1. Every ingested document produces one package: the full, complete container of everything the pipeline made from it. Nothing is left behind on the server that the package does not carry.
- R2. The phone is the system of record. It receives the package whole, stores it whole, exports it whole.
- R3. Three doors out, one format: voluntary ADI submission, an archive another phone can import in its entirety, iCloud backup. One door in: a graded package from the ADI, importable in full.
- R4. The Worker never submits to the ADI. Users control their data; ADI submission is voluntary for users, if offered at all. Development submits from the device.
- R5. A graded package returning from the ADI replaces the original. The ADI is a ground-truth process, not a routine user path; most packages will never be graded; grading takes the user's amendments into account.
- R6. Field-level schema drift between Worker, phone, and ADI is unacceptable. The server sets the schema; the phone and the ADI consume it; a new field reaches a deployed phone without a release.
- R7. A partial document never reaches a user's tree. Repair completes on the Worker or the document fails visibly (shipped 2026-08-27, `../recordhealth-api/docs/INGEST_ARCHITECTURE.md` § Repair executor (single-ladder rebuild)).
- R8. Grading granularity is set by what the record contains, never by reviewer effort. Ground truth must be able to assert structures the incumbent pipeline does not emit (checkbox state first).
- R9. User changes ride as versioned amendments. The original and every amended version are both visible and both searchable. An amendment is data: training signal and a longitudinal edge (a provider's recurring misspelling becomes an alias case).
- R10. User amendments always travel with an ADI submission.
- R11. PHI values travel inside the package to the ADI, and the token assignments travel with them as part of the package (Worker-authored, OR-18 i).
- R12. ADI storage extends the existing structure (shape (b) below); nothing parallel.
- R13. The package's server sprint precedes the vendor abstraction refactors.
- R14. Size is watched, not ruled: the ADI records package size per package.
- R16. Token minting (OR-16, 2026-09-04): ~~the ingest Worker never mints a PHI token.~~ Superseded by OR-18 (§ 11. Rulings log): the Worker is the primary minter. The phone mints for its own records, walking the core's PHI flags (one tokenizer, one source). The ADI, a permanent admin-only surface that already holds PHI values (R11), ~~mints tokens in its own namespace~~ (superseded by OR-18b: a shared secret, not a namespace) when a reviewer marks an atom PHI or authors a PHI discovery. The ADI never refuses a package for a missing token; it records the gap as a finding in the amendment log for the reviewer. ~~A graded package returning to the phone carries ADI-minted tokens; the phone reconciles them like tokens from another device (find-or-create its own, mapping recorded as a system amendment, sprint 9), so the user's workflow uses phone tokens throughout.~~ Superseded by OR-18 g: the ADI computes the Worker's token, so nothing is reconciled at return.
- R15. Every package version carries a whole-package checksum (`package_hash` over manifest, core, tokens, and amendments as serialized for transit). Every door (phone export, ADI receive, ADI export, phone import) verifies it on receipt and records it. Every version is kept; nothing is overwritten. `core_hash` stays fixed for the life of the core; `package_hash` changes with every amendment.

---

## 0. Framing

### 0.1 The package is the record; rows are a catalog built from it

The package stays intact: one sealed, self-contained unit. It is what travels through every door, what is hashed, what is backed up, what a reviewer grades.

Every table, row, sidecar, and store on either side is a projection of the package: built from it, rebuildable from it, never holding anything the package does not. If a projection and the package disagree, the package is right and the projection is regenerated. This is the Provenance Doctrine applied to the container: the original capture is the only source, nothing is reconstructed from anything else, nothing is overwritten.

The current architecture has this backwards on both sides. On the phone the decoded stores are the only copy and the result body is discarded. On the ADI the atom rows are the only copy and no package exists. That inversion is why a field with no slot dies.

### 0.2 Why verbatim and why a published schema, together

The phone-side trace found the loss chain: the Worker emits a result; the phone decodes it into the Swift slots that exist and drops the rest; the ADI transit forwards a subset of what the phone kept. The vocabulary dictionary (INGEST_VOCABULARY_DESIGN v7, shipped 2026-08-22) closed this for values. It does not cover fields; F-2's manifest intent was superseded by the dictionary sprint and the field half never landed.

Two mechanisms close it, and each backs the other. The core is stored verbatim, so a field the phone does not understand is never lost, only not yet rendered. The schema is server-published, so a field the Worker emits that the schema does not name is a drift event on the fifth NCC panel. Verbatim makes drift recoverable; the schema makes it visible.

---

## 1. The package

```
Package (illustrative, not wire)
manifest
  package_version        : version of this manifest shape
  package_id             : minted on the phone at first store; identity across doors
  record_id, patient_id  : phone identities (patient_id is never inside the core; §4 finding)
  core_hash              : SHA-256 of the core bytes as stored on the phone
  source_hash            : SHA-256 of the source document bytes (today's file_hash)
  configuration          : { parse_vendor, parse_config_bundle_version, inference_provider,
                             prompt_variant_set, pipeline_version_stamp }   (VENDOR_ABSTRACTION §1.1)
  schema_version         : server schema snapshot the core was emitted against
  vocabulary_version     : dictionary snapshot in hand at mint (F-NEW-PQ already tracks it)
  job_id, environment    : Worker job identity for NCC correlation
  minted_at, app_version, package_size_bytes
  amendment_version      : 1.0 at mint; 1.n after n amendments (§3)
  package_hash           : SHA-256 over the whole package at this amendment_version (R15)
  user_subject           : optional, opaque Apple sign-in id, sealed as given (OR-18 g)
core
  the Worker's GET /v1/ingest/result body, byte-exact as received, for a COMPLETE job only (R7)
source
  reference to the original document bytes (originals/{recordId}, already stored)
tokens                   (Worker-authored, OR-18; §2.3)
  { atom_id -> phi_token_uid } plus the document-scoped reverse map
amendments               (append-only log; §3)
```

**Verbatim, precisely.** The core is the result body served for the completed job, not a re-serialization of Swift structs. `core_hash` is over those bytes. Every view the phone builds (SegmentedFactStore, SectionsStore, ParsedPageStore, OCRResultStore) is derived from the core. The sidecar files stay as working stores and stop being the source of truth.

Since OR-94 the result body also carries the ingest's vendor record (every outside call's full answer), so the core holds it and `core_hash` seals it. Grading never edits it, and the lock carries it through unchanged.

**What the core carries today that the phone drops** (phone trace 2026-08-27): kt_coding, codex lineProvenance, parse_vendor_meta, section_pass_version, citation boxes and page dimensions, the validation block (validated, char offsets, match_method, rejection_reason), errors, error_codes, timing, atom_class, and since the repair sprint, sections[].inventory and phi_unattributed_atom_ids. All survive under this design with no phone change beyond storing the bytes.

**Configuration identity is mandatory.** The core today names no vendor or version in a form the phone keeps. `VENDOR_ABSTRACTION_DESIGN.md` § 3.1 The version stamp already commits to threading vendor plus config-bundle version into the pipeline stamp; the manifest carries the resolved tuple so a package is comparable across bakeoff runs. This field is what makes a package a scorable unit.

**One document, possibly many packages.** A re-ingest (force-fresh, version bump, vendor change) mints a new package under the same record_id. Packages are append-only on the phone; the record points at its active package; superseded packages are retained until the user deletes the record.

---

## 2. Doors

### 2.1 Phone storage

`records/{recordId}.package.enc`: manifest, core, tokens, amendments; encrypted like every sidecar. Written when `GET /v1/ingest/result` returns 200 for a complete job, before any decode. If the write fails, the ingest fails; the phone never builds views from bytes it did not keep.

Views are built from the stored package by the existing decode path. "Rebuild views" re-runs that decode against the stored core; it is what a schema refresh or an app update triggers.

CloudKit: the package file joins the essential patterns. That closes the current exclusion of `.sections.enc` and `.parsed.enc` by making them rebuildable rather than by adding more patterns.

### 2.2 Archive (.rhpkg)

The archive is device agnostic (OR-8): entries are decrypted from device storage at export and sealed under an archive key, not the device's own key, so a receiving device need never be the one that wrote them. PatientPackageExporter and Importer stay the mechanism; the unit is a bundle of document packages plus the patient index slice, one entry per record: `{manifest, core, source ref, tokens, amendments}`, the same shape the phone stores. A single-document archive is the same format with one entry.

**Import verifies before it writes.** Every entry is decrypted and authenticated against its own path (AAD-bound — an entry moved between slots fails), and a package's core is hashed and checked against both seals it carries (its own encrypted header and the plaintext manifest's copy), all into staging; nothing touches the target's storage until every intended member has passed. Only then is each entry re-sealed under the importing device's own key and committed.

**Two modes.** Scope is `all` / `patient` / `records`. Mode is `restore` (wipe the archive's patients first, then write — refused for a `.records` archive, which names documents rather than a patient state) or `merge` (add only; a record the device already has is skipped WHOLE and reported, never merged field by field, since amendments on one side and a re-ingest on the other can't be adjudicated by this format).

**Packaged records rebuild; everything else carries its sidecars.** A record with an active package ships every one of its packages (active and superseded) and no decoded sidecars — the importer rebuilds views from the core, per § 0.1 The package is the record; rows are a catalog built from it. A record with no package (pre-package ingests, FHIR, HealthKit) has no core to rebuild from, so it carries every sidecar instead, except the package and metrics files.

**The archive format takes a key; the door supplies it**, through `ArchiveKeyProvider` — see § 2.5 Archive doors and keys.

Detail: `../RecordHealth_App/docs/ARCHITECTURE.md` § 3.12 Archive format v2 — the portable door.

### 2.3 ADI submission

The transit sends the package, not a projection. The tokens layer is not optional, but a gap in it is a finding, not a refusal (R16): the upload records every PHI atom without a token (`phi_token_missing`) and every token or PHI marking the core does not support (`phi_token_unexpected`) as a system-authored `flag` amendment, and accepts the package; the reviewer resolves it (`archive/ADI_GRADING_DESIGN_2026-12-28.md` § 3. Grading entries (historical)). Only integrity refuses: `core_hash` and `package_hash` mismatches, and a package that cannot be parsed. R11 puts the PHI values and the token assignments inside the package; the ADI stores both. The receive heals nothing (api `c5cb0c8`); under OR-18 the gap no longer arises for Worker-ingested packages.

The upload boundary must stop transforming the body before storing it: today `stripNullBytes` rewrites every string first, so a hash computed on the phone cannot match the stored bytes. Either the core is exempted from the strip and validated separately, or the hash is defined over the post-strip bytes and the manifest says so. The design takes the first: the core is stored as sent and sealed by the phone's hash.

### 2.4 ADI return

The ADI exports a graded package: the same manifest and core it received (core_hash unchanged) plus the reviewer's amendments appended to the log. The phone imports it through the archive importer and, per R5, replaces the record's active package and rebuilds views. Because the user's amendments travelled with the submission (R10) and the reviewer graded with them in view, the returned log is a superset of what left the phone.

### 2.5 Archive doors and keys

Encryption on every door out; no single scheme (OR-8).

- **iCloud.** The existing backup scheme, unchanged.
- **ADI.** HTTPS plus sealed R2; sprint 6 (§ 9. Sprint series).
- **.rhpkg.** The archive format takes a key; the door supplies it, through `ArchiveKeyProvider` (§ 2.2 Archive (.rhpkg)).
  - **Shipped door, DEBUG-only:** a four-word code, shown once, run through PBKDF2-HMAC-SHA256 (3,500,000 rounds, ~0.55 s on an iPhone 13 Pro) to derive the archive key. Never persisted or logged.
  - **User-facing door (queued, its own sprint after the package series, F-NEW-QT):** nearby phone-to-phone in-app transfer. An encrypted session negotiates the key automatically — no file at rest on either device, no code for a person to carry — and the receiving side accepts by name.
  - **Remote link share (F-NEW-QU)** is parked on an R2 BAA covering the storage bucket: the uploaded bytes are PHI and a user-facing share cannot ride the ADI's development-only posture.

An opened `.rhpkg` is moved out of the iOS Documents/Inbox before any decision, in every build configuration — prior state left a plaintext copy behind.

---

## 3. Amendments: one log, every author

Grading and correction never modify the core. They append to the log.

```
Amendment
amendment_id, amendment_version (1.1, 1.2, ...)
author        : user | adi_reviewer | system
authored_at, app_version | grading_tool_version, reviewer_authority (adi only)
target        : { entity: atom | section | edge | span | inventory | discovery, id, field_path }
op            : correct | add | remove | flag | verdict
value         : the new value (for correct/add), the verdict (for verdict)
reason        : free text (user) or reject_reason taxonomy (adi)
provenance    : e.g. { provider_facility_atom_id } for a misspelling correction
```

PackageAmendment ships with this full shape (OR-9), wire shape at `../RecordHealth_App/docs/DATA_MODEL.md` § 7.13 Amendment log wire shape. Readers exist (`PackageStore.readAmendments`); no writer until the correction UI (§ 10. What this design deliberately does not do).

The original value is never copied into the amendment; `target` points at it by path in the core, so the original is only ever the core.

**Views.** The phone builds what it shows as core plus amendments folded in order. "Show original" is the core alone. "Show history" is the log. Search indexes both the core value and the amended value, so a misspelled name finds the record under either spelling (R9).

**Longitudinal edge.** A correction carries the provider identity of the record it was made on. That is exactly the raw-observed-strings-with-keys-re-derived pattern `PatientProfile.confirmedAliases` already uses; the amendment feeds it. A later ingest from the same provider carrying the same misspelling yields a system-authored amendment proposing the correction, awaiting the user's confirmation, never applied silently. Same doctrine as keystone confirmation in EVENTS_INTERACTIONS_DESIGN.

**Reviewer discoveries** (ground-truth entities with no core counterpart) are amendments with `op: add` targeting a new id in the discovery namespace, typed by the schema like any other entity (§ 5. The schema layer).

**Derived layers** (ContextStore, care graph, prompts, summaries) are never in the package and are rebuilt from core plus amendments. **NARROWED to inferences (R3 audit ruling 6, 2026-09-07):** what a package must never contain is an INFERENCE — a thing a model or a heuristic guessed, which a rebuild may legitimately guess differently. A DETERMINISTIC assertion the phone makes about this document's own atoms is a log entry like a reviewer's, and belongs in the log by RL-3: the Layer 2 walker's `collected_at` / `reported_at` / `observed_at` rows are written there, authored `walker`, diff-only, and the package is re-sealed (`RELATIONSHIP_DESIGN.md` § 3. Two homes, one shape). As written before, this sentence forbade them.

---

## 4. ADI storage: shape (b), a package row under the document row

Rulings: R12.

From the ADI package-storage audit (2026-08-27). The existing structure is kept; the package is added inside it; the atom, section, and region rows become projections.

- `review_documents` stays the per-file parent: one row per source (file_hash unique), the PDF in R2 under `documents/{patient}/{record}.pdf`, uploaded_by, status.
- `document_packages` (new child): one row per package, keyed by `package_id`, carrying the manifest columns (core_hash, source_hash, configuration JSONB, schema_version, vocabulary_version, job_id, environment, package_size_bytes, amendment_version), the core in R2 under the same key scheme (`documents/{patient}/{record}/{package_id}/core.json`, sealed with the R2 sha256 option the ingest park path already uses), the tokens layer (`phi_reverse_map` moves here from the document row: it is a per-package output), and the amendments log (JSONB, append-only by handler discipline plus a trigger).
- `data_atoms`, `source_regions`, `atom_region_links`, `knowledge_gaps` gain `package_id` and project from the package. None of their `document_id` columns is a foreign key today, so this is a repoint, not a constraint migration. `grading_submissions` is dropped (OR-12): verdicts have one home, the package's amendment log; `archive/ADI_GRADING_DESIGN_2026-12-28.md` § 4. Storage on the ADI (historical).
- `review_phi_detections` is dropped (nothing writes or reads it; the reads moved to the tokens layer).

**Projection rules the schema must state, because the audit found them living on the phone or in hardcode:**

- `verbatim_value` = `source_text` unless absent, then the codex dereference. Today this rule is phone-side (../RecordHealth_App/docs/DATA_MODEL.md § 7.6 Wire payload — single buildAtom path); it becomes a schema-declared derivation.
- `created_by` / `uploaded_by` / `produced_by` come from the manifest's configuration, never the literal `ios_extraction`, `ios_ocr`, `ios_app`. A Worker-produced core stored under an iOS label is false provenance.
- `entity_kind_term_id` is resolved against the vocabulary snapshot named by the manifest's `vocabulary_version`, not the live table, so two projections of one core are identical regardless of when they ran.
- Sections project from the core's shape (camelCase `containedLineRanges` / `parentId`); the upload validator's snake_case shape and the stale u7b DDL comment both retire. Section ids are minted once per parse and persisted; stable for the life of the core (RELATIONSHIP_DESIGN.md § 10. Stable identity). The projection keys sections by `(package_id, ordinal)` and carries the core's id as an attribute.
- The result envelope (parse_vendor_meta, errors, error_codes, record_type, section_pass_version, timing) and codex / parsed_pages are not projected in v1; they are in the core and readable by path. F-NEW-M (sections to first-class table) stays parked on the same trigger.

**Idempotency and the second package.** Three one-per-file assumptions change together: the check-hash pre-flight answers per package (the phone's `alreadySubmitted` refusal keys on package_id), the upload idempotency gate keys on core_hash, and the R2 key carries the package_id. The console lists documents and, under each, its packages.

**Boundary hygiene folded in (audit findings 10, 11, 7, 8):** a request-body cap on the upload route (today none; only the decoded PDF is capped); the null-byte strip exempts the core; `GET /v1/admin/grading/stats` counts documents with at least one locked submission, not submissions; the two Neon-only grading columns need no migration file because the table is dropped (OR-12), and F-NEW-AF closes with it.

**Migration posture.** Both ADI databases hold zero rows (truncated 2026-08-21). This lands as a new baseline migration, not a data migration. Wipe-and-rebuild is the sacred rule and here it costs nothing.

**Precedent.** `share1_schema.sql` already implements client-minted package id as idempotency key, manifest JSONB, per-record structured blob, and a hash plus size pair validated at upload under a manifest-is-the-contract rule. Different binding, same shape; reuse the pattern, not the tables.

---

## 5. The schema layer

Rulings: R6.

The dictionary grows a second snapshot: the entity schema.

**Shape.** For each entity the result carries (envelope, codex page, parsed page, table, section, atom by producer, edge, span, inventory, token layer, amendment, discovery, manifest): field name, type, optionality, since-version, derivation rule where one exists (§ 4. ADI storage: shape (b), a package row under the document row), and for grading the capability the ADI must offer (verdict, correction, authoring, none). Closed vocabularies keep pointing at the vocabulary snapshot; the schema names the field, the dictionary names its values.

**Authority: generated from the Worker's emit, never hand-written.** A generator reads the assembler's definitions and publishes the snapshot; a fixture-driven test under the replay harness asserts that every field a real assembled result carries is named. The suite fails when the schema lags the code. Same posture as the extractor tool schema generated from the vocabulary snapshot (v7 Phase 2). This forces the Extract prompt and schema carve-out `VENDOR_ABSTRACTION_DESIGN.md` § 1.1 Vendor config carveout (owner-confirmed) already commits to.

**Delivery.** `GET /v1/schema` with version negotiation, cached beside the vocabulary snapshot. Opportunistic, never blocking. The ADI feeder and console read it server-side.

**Schema change mechanics (owner question 1).** The core never changes. Adding a field: the Worker emits it, the snapshot names it, the phone refreshes and rebuilds views; old packages lack it and their manifest's `schema_version` says why. Splitting a category: if the split is a mapping (A always becomes B), the vocabulary snapshot carries it and views rebuild; the core still says A with the snapshot version it was emitted under. If the split needs judgment (A is B or C depending on the record), nothing guesses into the core: the document is re-ingested under the new configuration (new package, old retained), or a system-authored amendment proposes the new category for confirmation. The trigger for all of it is one comparison: manifest `schema_version` versus the phone's cached snapshot.

**Phone behavior.** Presence is schema-driven, rich handling is compiled: a field the schema names but the app has no slot for is preserved in the core and surfaced generically; a field the app compiles that the schema no longer names is a drift beacon event. Rich handling ships in app releases; receiving does not. See OR-7 (§ 11. Rulings log) for the sprint 4 scope this shipped under.

**Server-described fields (owner rulings 2026-12-22, OR-95 a to e).** These supersede OR-7's "preserved, not displayed" for a field the list marks shown, and they reverse, for three attributes only, the phone's rule against keying display on the field list.

- OR-95a. The served field list carries, per field, three display attributes: a plain label written for a person, a display type (text, number, date, yes_no, code), and a place. A field without them is not shown.
- OR-95b. The phone may read those three attributes and use them to carry and show a field. Type, derivation, grading and every other attribute stay unread for display.
- OR-95c. A field marked shown is copied from the stored core onto the atom and drawn in its place with the server's label. Adding or changing a shown field later is a server change only; no app update.
- OR-95d. A place or display type the phone does not know is not drawn and is reported. Nothing is guessed.
- OR-95e. A raw wire name or a raw code-shaped string is never shown as a label.

The standing rules still bind: the stored core is never rewritten; every per-record store is a projection of the core and rebuildable from it; a shown value is copied from the core as served, never restated; no log line or report carries a value, a name or document text.

**Drift detection, both directions.** A Worker result carrying a field outside the schema it claims: anomaly, misfire log. A reader against a newer schema than its cache: refresh, re-decode from the core. Every case lands on the fifth NCC panel; no new surface.

---

## 6. Gradeable units

Rulings: R8.

Derived from the schema, not hand-maintained in the console:

- Atoms (clinical, PHI, synthesized; synthesized graded as synthesis, never counted as extraction).
- Sections: kind, extent, parent.
- Relationships: `RELATIONSHIP_DESIGN.md` § 1. The relationship entry-`RELATIONSHIP_DESIGN.md` § 2. The registry.
- Structured payload fields, per field.
- Codes (kt_coding) per atom.
- Geometry per span, tolerance IoU.
- Section inventory: "this section should hold N of kind K."
- Amendments themselves: a reviewer can accept or reject a user's amendment, which is a verdict targeting an amendment id.

**Ground-truth-only units** (discoveries, typed by the schema): checkbox and selection state (checked, unchecked, indeterminate, geometry, bound label); negated findings; strikethrough and discontinued state; handwritten versus printed; signature and stamp presence; real table cell structure; section geometry and true extent.

**Verdict vocabulary, fixed:** accepted, rejected, corrected, with a server-side allowlist at submit.

---

## 7. Bakeoff linkage

The graded corpus is a set of packages with reviewer amendments. Ground truth is the corrected package built at the lock (ADI_GRADING_DESIGN.md § 6. The lock and the stored corrected package, GR-16/17), not a fold of the log performed at scoring time: no resolver folds anything. The scorer (VENDOR_ABSTRACTION_DESIGN.md § §4.1 amended (owner rulings; Fable spec pass)) compares any candidate package with the same `source_hash` against that corrected core. The manifest's configuration tuple is the report key. The corpus can now say which vendor and prompt produced each graded core, closing the weakness §4.1 accepted for v1.

---

## 8. Hard questions and tradeoffs

1. **Size (R14).** Verbatim results with word geometry are large; the DO already shards them at 1 MB. Storage roughly doubles (blob plus projections) on both sides. The ADI records `package_size_bytes` per package; no cap in v1; compression at rest is the lever if it ever matters, never omission. No live measurement exists today (both ADI databases empty; the DO stamps result bytes on meta only).
2. **Two sources of shape.** Compiled Swift types and the published schema both describe the result. Schema is authoritative for presence, Swift for rich handling; the same split the vocabulary lives with.
3. **Same-target conflicts after a graded return.** R5 replaces; the returned log contains both the user's and the reviewer's amendments. The view shows the newest; both stay; the user can flip. This is the residual of the old OR-1.
4. **PHI at rest on the ADI (R11).** PHI values and tokens are inside the package on the ADI. This is the current BAA posture for the ADI (staging project, development-only submission, R4). It is restated here so nobody reads "sealed package" as "tokenized package."
5. **Token identity across devices.** Token ids are Worker-minted (OR-18 a), and per-user types mix in the sign-in id (OR-18 b). A package imported under a different sign-in id carries tokens that account's own ingests would not produce; the phone has no derivation of its own to reconcile them with (OR-18 a). Not designed further here; flagged for sprint 9. Narrowed by OR-18g: for shared and per-user phi_types alike, the user's sign-in id travels with the package to the ADI, so the ADI computes the identical token every time — no reconciliation of ADI tokens at graded return.
6. **Cross-device token map (OR-10).** The tokens layer (document-scoped reverse map) travels inside the package in the archive, per R3 and R11; it ships as-is. Reconciliation against a second phone's own vault remains the sprint 9 question (item 5 above). OR-18g removes the ADI side of this question: the ADI never mints an ADI-namespace token to reconcile.

---

## 9. Sprint series

Dependency chain: the Worker states what it emits before the phone can keep it honestly; the phone keeps it before the ADI can receive it; the ADI stores it before it can grade it; grading works before anything is exported back. Each sprint produces what the next consumes. Every sprint opens with an audit prompt naming its files and closes with one real document crossing it on staging, docs bumped, F-items filed. Unit tests passing is not a close condition.

| # | Repo | Ships | Close condition (live proof) | Model |
|---|---|---|---|---|
| 0 | both | Audits; repair sprint (shipped 2026-08-27) | Done | |
| 1 | api | **SHIPPED 2026-08-28.** Schema generator from the assembler's definitions; entity schema snapshot; `GET /v1/schema`; emit-coverage test that fails the suite when the Worker emits a field the schema does not name | Done — staging serves the snapshot (`schema_version` 1, 31 entities) and `?version=1` returns 304; the bogus-field negative control is a permanent test. Detail: `../recordhealth-api/docs/WORKER_ARCHITECTURE.md` § Entity schema layer — `GET /v1/schema` (`src/result-schema.mjs` + `src/result-schema-generator.mjs`, `../../SeedCorpus/PACKAGE_DESIGN.md` § 5. The schema layer, Package Sprint 1) | Opus 5 |
| 2 | api | **DONE 2026-08-30.** Package identity on the result: configuration tuple (forces the Extract prompt/schema version constant, `VENDOR_ABSTRACTION_DESIGN.md` § 1.1 Vendor config carveout (owner-confirmed)), schema_version, vocabulary_version, server-side core hash in a response header. Additive only | A staging job's result carries the tuple and the hash. Detail: `../recordhealth-api/docs/WORKER_ARCHITECTURE.md § Result identity — the configuration tuple + the served-bytes hash (Package Sprint 2, `../../SeedCorpus/PACKAGE_DESIGN.md` § 1. The package / `../../SeedCorpus/VENDOR_ABSTRACTION_DESIGN.md` § 1.1 Vendor config carveout (owner-confirmed) + §2.1 + `../../SeedCorpus/VENDOR_ABSTRACTION_DESIGN.md` § 3.1 The version stamp)` | Opus 5 |
| 3 | app | **DONE 2026-08-30.** Result bytes written to the package file before decode; hash verified; all views rebuilt from the stored core; package in the CloudKit set | Ingest on staging, delete the sidecars, rebuild from the package, hash matches, screens identical. Detail: `../RecordHealth_App/docs/ARCHITECTURE.md` § 3.10 Document packages and view rebuild | Opus 5; Fable reviews the decode contract first |
| 4 | app | **DONE 2026-09-02.** Schema fetched and cached; fields with no slot surfaced generically; fields the app compiles that the schema dropped raise a drift beacon | A field added to the staging schema appears on the phone with no app update. Detail: `../RecordHealth_App/docs/ARCHITECTURE.md` § 3.11 Result schema layer (scope amended by OR-7, § 11. Rulings log) | Opus 5 |
| 5 | app | **DONE 2026-09-03.** .rhpkg as a bundle of document packages; single-document export; importer rebuilds views; tokens layer and amendment log shapes with readers (no writer yet: the correction UI is undesigned) | Export, wipe, import; packages identical by hash — patient-scope export, restore import, merge recovery, self-check on device 2 packages PASS by core_hash. Detail: `../RecordHealth_App/docs/ARCHITECTURE.md` § 3.12 Archive format v2 — the portable door. (The first restore attempt exposed a staging-seal defect, fixed `77ad0e0` before close.) | Opus 5 |
| 6 | api ADI | **DONE 2026-09-05** (server side shipped 2026-09-03; R16 record-not-refuse 2026-09-04; closed from the phone 2026-09-05). New baseline migration (`document_packages` under `review_documents`, `package_id` NOT NULL on the four projection tables, `grading_submissions` and `review_phi_detections` dropped, the append-only trigger — the first trigger on either ADI database); upload accepts a package; core to R2 sealed by hash and re-digested on every read; projections by the schema's derivation rules with DERIVED row ids; amendments write route with batch validation, optimistic concurrency and the scores routes (`archive/ADI_GRADING_DESIGN_2026-12-28.md` § 4. Storage on the ADI/`archive/ADI_GRADING_DESIGN_2026-12-28.md` § 6. Scores (historical)); package read route; boundary hygiene (96 MB body cap — arithmetic, `base64(50 MiB pdf cap)` is 69,905,068 so the original 64 MB refused a body the route itself accepted; null-strip exemption for the core, provenance from the manifest, term ids by vocabulary version, section shape unified); a PHI token gap recorded as a finding, never a refusal (R16, 2026-09-04) | **Close condition MET 2026-09-05, from the phone.** Two real iOS-built packages accepted on staging through the pointer-contract / prompt-v7 Worker: 79 atoms / 13 PHI (sorted record) and 78 atoms / 41 PHI (unsorted record), zero PHI findings on either (neither R16 flag fired); the phone's re-submit of a held package answered 200 `{idempotent: true}` (2026-09-04); a patient-less package accepted (OR-15). The rebuild proof stands from the probe run of 2026-09-03: one real staging ingest submitted (201, 98 atoms / 144 regions / 144 links / 53 sections), the package row deleted cascading all 386 projected rows to zero, re-submitted from what `GET /v1/admin/packages/:id` returned with every row byte-identical, derived ids included; first real F1: atom 0.7407. Detail: `../recordhealth-api/docs/WORKER_ARCHITECTURE.md § Package receive and store — the ADI package layer (Package Sprint 6, `../../SeedCorpus/PACKAGE_DESIGN.md` § 4. ADI storage: shape (b), a package row under the document row / `../../SeedCorpus/archive/ADI_GRADING_DESIGN_2026-12-28.md` § 4. Storage on the ADI (historical))` | Opus 5 |
| OR-18 | api app | **DONE 2026-09-24**, inserted between sprints 6 and 7. Tokens minted by the Worker, read by the phone, computed identically by the ADI (§ 11. Rulings log OR-18, shipped-marks) | Device proof 2026-09-24, package `9853ea6f`: all 11 PHI atoms carried a token and an independent recompute matched 12/12; an ADI mark minted, an unmark retired, a re-mark revived the same uid; no duplicates. Detail: `../recordhealth-api/docs/WORKER_ARCHITECTURE.md` § PHI tokens — the one derivation, the ingest mint, the shared store, the mint endpoint, the ADI mark | Opus 5 |
| 7 | api ADI | **Paused at step 2 (`6800ede`) until R2 ships; resumed under `archive/ADI_GRADING_DESIGN_v1.3_2026-12-28.md` (historical) § 10. Build order's build order (v1.2 `archive/ADI_GRADING_DESIGN_2026-12-28.md` § 2. The reviewer's flow (historical)/`archive/ADI_GRADING_DESIGN_2026-12-28.md` § 5. The console surface (historical)/`archive/ADI_GRADING_DESIGN_2026-12-28.md` § 6. Scores (historical) superseded there), steps 1-4 shipped 2026-09-15 through 2026-09-17; build order replaced 2026-09-18 by `archive/ADI_GRADING_DESIGN_v1.4_2026-12-28.md` § 10. Build order (replaces v1.3 §10) (historical).** Console per `ADI_GRADING_DESIGN.md` § 7. The console surface (surface) and `ADI_GRADING_DESIGN.md` § 10. Build order (build order); "Accept N shown" retired unbuilt; links are moved through the Section and parent dropdowns, not drawn. **Resumes next at step 3, after the Apple Health sprint (ROADMAP F-NEW-VL)**, OR-18 having been inserted ahead of it. | One real document graded end to end: reviewer progress shown throughout, a corrected package produced at lock | Opus 5 |
| R1a | app | Phone-side edge inventory, FHIR ingest included, findings folded into `RELATIONSHIP_DESIGN.md` v1.1 § 8.1 Phone-side shapes and their disposition (R1a) | See `RELATIONSHIP_DESIGN.md` § 12. Effect on the sprint series | Opus 5 |
| R1b | api | Stable identity options (§ 10. What this design deliberately does not do) prepared for ruling | See `RELATIONSHIP_DESIGN.md` § 12. Effect on the sprint series | Fable |
| R2 | api | **DONE 2026-09-06.** Registry declaration, generator emits `relationships`, `atom_edges` retires from the wire | See `RELATIONSHIP_DESIGN.md` § 12. Effect on the sprint series | Opus 5, Fable reviews the registry declaration first |
| R3 | app | Decode the `relationships` array; AtomEdge becomes a projection; patient relationship store created | See `RELATIONSHIP_DESIGN.md` § 12. Effect on the sprint series | Opus 5 |
| R4 | app | FHIR ingest writes relationship entries | See `RELATIONSHIP_DESIGN.md` § 12. Effect on the sprint series | Opus 5 |
| R5 | app | Care graph absorbed (RL-10) | See `RELATIONSHIP_DESIGN.md` § 12. Effect on the sprint series | Opus 5, Fable reviews the kind registration first |
| 8 | api ADI | Graded package export: amendments appended, core hash unchanged | Export, verify hash, diff the log | Sonnet 5 |
| 9 | app | Graded import: amendments accepted, replace per R5, newest-wins view with history (ADI tokens need no reconciliation, OR-18 g; cross-account token identity is § 8. Hard questions and tradeoffs, item 5) | Round trip lands on the phone with original and graded both visible | Opus 5 |
| 10 | api ADI | Ground-truth-only units: checkbox first as a typed discovery, then § 6. Gradeable units's list | A reviewer authors a checkbox on a real document and it survives export | Opus 5 |

Then VENDOR_ABSTRACTION V1 onward, with a corpus format that exists.

Ten sprints, roughly five to seven weeks at the recent pace. Sprints 1 and 2 may run while sprint 3 is being audited (different repos); nothing else overlaps safely.

Also: an unscheduled data-integrity fix shipped 2026-08-30 between sprints 1 and 2 — DO shard multi-byte corruption (`writeSharded` cut shards on raw byte length, splitting multi-byte UTF-8 characters and silently corrupting clinical text on read). See `../recordhealth-api/docs/WORKER_ARCHITECTURE.md`.

---

## 10. What this design deliberately does not do

No failure-record format for the ADI (exhausted jobs produce no package; a future failure package for edge-case study is separate scope). No server-side retention of packages. ~~No change to PHI token derivation or namespaces.~~ Superseded by OR-18 (§ 11. Rulings log): minting moves to the Worker. No vendor abstraction. No user-facing ADI submission UI. No merge semantics between two packages of the same document. No correction UI on the phone (the amendment log is designed; its first writer ships with that UI).

---

## 11. Rulings log

- OR-1 (replacement): ruled 2026-08-27, replace (R5); residual conflict rule in § 8. Hard questions and tradeoffs, item 3.
- OR-2 (user amendments to ADI): ruled, always (R10).
- OR-3 (PHI in the ADI copy): ruled, inside the package with tokens alongside (R11).
- OR-4 (ADI storage): ruled, extend existing structure; shape (b) per audit (R12).
- OR-5 (sequencing): ruled, package first (R13).
- OR-6 (size): ruled, watch via size field (R14).
- OR-7 (sprint 4 scope): ruled 2026-09-02, sprint 4 scope split by owner ruling: schema-named atom/envelope fields with no compiled slot are preserved in the core but not displayed in v1 (Layer 1 pass-through slot deferred to F-NEW-QR); the achievable generic surface is the atom-kind lane ("Other information", shipped); § 9. Sprint series sprint 4's close condition is met in this amended form.
- OR-8 (archive doors): ruled 2026-09-02, the archive is device agnostic; encryption per door, no shared scheme; user-facing sharing must need no code phrase, nearby transfer is the user door (§ 2.5 Archive doors and keys).
- OR-9 (amendment shape): ruled 2026-09-02, PackageAmendment's full shape ships in sprint 5, ahead of any writer (§ 3. Amendments: one log, every author).
- OR-10 (token map): ruled 2026-09-02, the tokens layer travels as-is inside the package in the archive; cross-device reconciliation is sprint 9 (§ 8. Hard questions and tradeoffs, item 6).
- OR-11 (v1 archive import): ruled 2026-09-02, removed — a v1 `.rhpkg` was sealed under a device key that never leaves the writing phone, so no other device could ever open one; the importer refuses format 1 and names re-export as the way forward (§ 2.2 Archive (.rhpkg)).
- OR-12 (grading surface): ruled 2026-09-03, seven rulings GR-1..GR-7 in `archive/ADI_GRADING_DESIGN_2026-12-28.md` (historical) v1.0: verdicts live only in the amendment log, real-time appends with no lock-in, `grading_submissions` dropped in the sprint 6 baseline, gradeable classes read from the schema, "Accept N shown" scoped to the view, scores computed on demand, `reviewed` flag marks done. Shipped 2026-09-03 for the storage, write route and scores half (sprint 6 baseline; the table is gone); the console half is sprint 7. Scores-on-demand retired 2026-09-17 (GR-27): the console shows reviewer progress, never scores, and scoring is truth-versus-candidate (§ 7. Bakeoff linkage; `ADI_GRADING_DESIGN.md` v1.4 § 5. Derived error classes).
- OR-13 (whole-package checksum): ruled 2026-09-03, R15: `package_hash` on every version, verified and recorded at every door, every version kept. Sprint 6 lands the ADI side (verify on receive, record per version); sprint 8 the ADI export; sprint 9 the phone import; the phone's archive export gains it in sprint 9's app work. Sprint 6's ADI side shipped 2026-09-03 (verify on receive, one ledger row per version); sprints 8 and 9 pending.
- OR-14 (sprint 6 audit rulings, 2026-09-03): term ids added to the published dictionary snapshot so § 4. ADI storage: shape (b), a package row under the document row's by-version resolution is real (dictionary version bump); a second published declaration group for package entities (manifest, tokens, amendment, discovery, table_row) with its own coverage test; atoms declared authorable; ADI rows stay a narrow catalog, the console reads the package for detail; tokens layer served to the console from the package at receive; DB row committed before R2 writes with row removal on write failure; the atom-wire version header retires with the package upload; check-hash answers per package with the matching phone change in the same sprint; no lock flag anywhere; `package_id` NOT NULL on every projection row (reviewer-create routes take one); one shared hash helper. Shipped 2026-09-03 (sprint 6).
- OR-15 (patient optional, 2026-09-03): a package is submittable to the ADI with no patient. Part of the seed grading corpus is patient-agnostic so F1 deltas across bakeoffs are not confounded by patient identity. `patient_id` is an optional field on the manifest and a nullable relationship on the ADI, never a requirement; storage keys must not depend on it. Shipped 2026-09-03 (api `9f4ea3d`, migration baseline_003, keys `documents/{record_id}/...`). Residual: `knowledge_gaps.patient_id` stays required until the sprint 7 console rewrite touches that route.
- OR-16 (token minting, 2026-09-04): ruled, R16. Supersedes the § 2.3 ADI submission refusal and the app-side "one-tokenizer-on-the-phone-only" reading of the sacred rule. The ADI is never user-facing (owner statement), which is why it may hold the value-to-token link. Sprint 6 receive becomes record-not-refuse; sprint 7 adds reviewer PHI marking with ADI minting; sprint 9 reconciliation covers ADI-minted tokens. Shipped 2026-09-04 on both sides of the wire: the ADI receive (api `5c3d0d6`, staging and production) and the phone's own gap recording at seal (app `819481d`, its first amendment writer); sprint 7 reviewer marking and sprint 9 reconciliation pending. Superseded by OR-18.
- OR-17 (relationship model, 2026-09-05): relationship model ruled, RL-1..RL-9. `RELATIONSHIP_DESIGN.md`.

### Token minting rulings

- OR-18 (2026-09-22). Token minting (supersedes R16 / OR-16 and the "INGEST WORKER MINTS NOTHING" sacred rule):
  a. The ingest Worker is the primary minter. It derives a PHI token inside the ingest job, stateless, retains no value, and returns the token in the result. The phone stops minting. A phone-side mint for user-added facts is parked with the trigger "offline use demands it". Exception (owner ruling 2026-09-22): the server keeps the values of the shared types in item d (see items s and t). Per-user values are never kept.
  b. Derivation: keyed HMAC over (phi_type, normalized value) with one Worker secret, ADI_TOKEN_SECRET, shared by the ingest mint, the mint endpoint and the ADI. For per-user types the user's Apple sign-in id is mixed in; for shared types it is not.
  c. One token prefix per phi_type, no folding into token types. The prefix map and the shared/per-user flag are per-term attributes in the dictionary (OR-12 curation plus publish), not code. Owner ruling 2026-09-22: this overrides INGEST_VOCABULARY_DESIGN's derivation freeze ('vocabulary may grow, derivation never changes'). A dictionary attribute may change a token; changing a type's prefix or shared flag is a re-mint of that type.
  d. Shared across users: providerName, providerPhone, providerFax, providerAddress, facilityName, facilityAddress, staffName, providerEmail (owner ruling 2026-09-23), and the five date types. Every other phi_type is per-user, patientFax included (owner ruling 2026-09-23).
  e. The token carries a key version so the secret can be rotated; rotation is a global re-mint.
  f. The phone obtains tokens for facts that never cross the Worker (FHIR/HealthKit imports) by sending (phi_type, value) pairs to a Worker mint endpoint and receiving tokens; the bundle never leaves the phone. The endpoint ships with rate limiting.
  g. The user's sign-in id travels with the package to the ADI from this sprint, so the ADI computes the identical token for every type. No ADI-namespace tokens, no reconciliation of ADI tokens at graded return. The id rides in the manifest as `user_subject`, optional, opaque, sealed as given, never case-folded (`package_version` 2, `SCHEMA_VERSION` 27); a per-user mark with no `user_subject` is refused whole (409 `phi_mint_subject_missing`).
  h. Existing tokens are not migrated: wipe and re-ingest (staging packages purged, dev devices re-ingested; saved dev chat history is lost).
  i. The tokens layer is Worker-authored, not phone-authored. The ADI's edit rule stands as shipped 2026-09-22: a value edit moves the fact to the token for the new value; an unmark retires the token's use; a re-mark revives the same uid.
  j. Token placement: the Worker's token rides on each fact in the result, beside its PHI mark. The package's tokens layer stays the live copy the ADI edits.
  k. Value hashed: the fact's own text (source_text) only. No codex-line fallback. A PHI fact with no text gets no token and is recorded as a gap.
  l. Normalization before hashing: trim, collapse every run of whitespace to one space, lowercase.
  m. Date of birth is per-user. "The five date types" in item d are dateOfService, dateOfReport, dateOfAdmission, dateOfDischarge, dateSigned.
  n. A fact marked PHI whose type was dropped (off-list) is minted as otherIdentifier (per-user). The dropped type is logged as a finding; false PHI positives are data, never discarded.
  o. Dictionary unavailable at ingest (snapshot missing, or missing the prefix or shared flag for a type): the job holds and retries through the existing vendor/service outage hold-and-release path. It never ships untokenized PHI. [Superseded by `INGEST_VOCABULARY_DESIGN.md` OR-41 (owner ruling 2026-10-02): when the dictionary is unavailable, ingest stops at dispatch, before the parse vendor is paid, and every job holds, PHI or not; shipped 2026-10-03 (`INGEST_VOCABULARY_DESIGN.md` § 12.10 Build order, W2).]
  p. Token digest length: 16 hex characters.
  q. Key version sits inside the token text (owner ruling 2026-09-22). Format: `{prefix}{keyVersion}_{16 hex}`, e.g. `prnm1_3fa9c0d1e2b4a5f6`; key version 1 is the current secret.
  r. Build and ship order: each piece ships to staging and is tested as built. Tokens disagree across Worker, phone and ADI until the last piece lands; accepted in dev.
  s. Shared value store: user-flow database, one table per environment. One row per shared token: token, phi_type, key version, the value as first spelled, first-seen and last-seen times. Written at mint, by the ingest job and by the mint endpoint.
  t. Anonymous document rows: one row per ingested document, keyed by the document's content fingerprint (a re-ingest adds no second row). Holds the shared tokens that appeared in it, each date with its date role, each token with the section it sat in. No user id, no job id. Written by the ingest job at mint. Encounter rows and provider identity (NPI) build on this later: ROADMAP F-NEW-VA and F-NEW-UZ.
  u. Dictionary outage (item o) holds only when the job has something to mint: at least one PHI fact with text. A job with nothing to mint completes normally. [Superseded by `INGEST_VOCABULARY_DESIGN.md` OR-41 (owner ruling 2026-10-02): when the dictionary is unavailable, ingest stops at dispatch, before the parse vendor is paid, and every job holds, PHI or not; shipped 2026-10-03 (`INGEST_VOCABULARY_DESIGN.md` § 12.10 Build order, W2).] The hold is released automatically once the published dictionary answers with every setting; while held, the phone sees processing, not failed.
  v. The outage hold is labelled failure class service_fault (our own dependency unavailable, not a vendor) with discriminator dependency_unavailable. The vendor breaker ignores it.
  w. Every PHI false positive is logged: a dropped off-list type (at ingest and at repair) as rh.phi.type drift; a fact marked PHI with no type at all as an rh.phi.type absent observation.
  x. Shared value store and anonymous documents follow the HIPAA limited-data-set line. Kept: provider, facility and staff values; dates with their roles; which values appeared together in a document and in which section; normal timestamps. Never stored: any per-user type's value, the user id, the job id, the raw file fingerprint.
  y. The anonymous document key is the file's content hash scrambled with the token secret (one-way). The same file always lands on the same row; the raw hash is never stored in these tables.
  z. Writes to the shared store never block or fail an ingest. Every failed write goes to the error feed and pushes an NCC alert (phi_shared_store_failed). For a reviewer's mark, this never-awaited write is superseded by `ADI_GRADING_DESIGN.md` GR-118 (2026-09-28): the write is awaited before the save answers, and a failure refuses the mark whole.
  aa. Newest ingest replaces a document's token rows. Ingests are ordered by their original start time (first dispatch, fixed for the job's life); an older ingest's assembly or repair writes no token rows. Shared values are always recorded.
  ab. Token rows are keyed by document, token and section; a fact in no section has an empty section.
- OR-18 shipped (built 2026-09-22 through 2026-09-24; device proof in § 9. Sprint series). One line per piece:
  - Dictionary token attributes (c, d): api `d6cd828..3b10588`.
  - Worker mint (a, b, e, k–p, u–w): api `501bb4e..28c788a`.
  - Shared store and anonymous documents (s, t, x–ab): api `ba319ec`, `ae96168`.
  - Mint endpoint (f): api `f1ea052`, `9a1a5e8`.
  - Manifest `user_subject` (g): api `6f08eb9`; app `9707fad`.
  - Phone reads Worker tokens (a): app `61fcd52..9707fad`; Apple Health mint hardening `85f4c91..3020c65`.
  - ADI re-key (g, i): api `248c761`, `c5cb0c8`, `43904e9`.
  - Staging ADI wipe (h): api `d598971`.
  - Docs: api `e4338a9`; app `f38aa90..f20c62a`.

### Self-contained package and vendor record rulings

- OR-92 (self-contained package, 2026-10-21): A document package is self-contained. Beside the core it carries a sealed vendor record: for each outside call made during its ingest (the page reader, the lab extractor, every AI pass, the medical-code lookups), the full response byte for byte, the job details (vendor job ids, request and response times, vendor or model version, usage, cost) and the settings sent. Document text inside a request is not copied again; prompts are pinned by their versions. The page reader's formatted text and usage, the lab extractor's job details, and the form reading in both environments are fetched and kept. The phone and the grading server both carry the vendor record, and the package seal gains a line for it. Order: a measurement of real sizes on a staging ingest of the synthetic lab report, then a design session, then the build, before the one wipe and re-ingest. The build also fixes the page reader's job details being read from the wrong place (job id, status, creation time and tier are never captured) and the missing source PDF on the grading server. Supersedes the parked vendor-data capture item (ROADMAP_PARKED F-NEW-OT). [Placement and seal superseded by OR-94 a: the vendor record travels inside the core, and the package seal is unchanged.]
- OR-93: struck 2026-10-23 (owner): recorded as an owner ruling in error; never ruled. Replaced by OR-94.
- OR-94 (vendor record, owner ruling 2026-10-23; supersedes OR-93). The build answers to three goals:
  1. All data is retained: every vendor response and every vendor version number.
  2. One blank or broken field never fails a whole record.
  3. Every error fails loudly to the NCC.
  a. The vendor record travels inside the core: the result body carries it, one download, sealed by core_hash. The package seal stays four lines. Grading never edits the vendor part, and the lock carries it through unchanged. Compressing the download in transit is allowed, since it leaves the core bytes unchanged.
  b. One recording point: every outside call made during an ingest goes through it (the page reader, the lab extractor, every AI pass, the medical-code lookups). Each call's entry is written when it happens: send and receive times, status, the full answer, the vendor's job or request id, the version or model the answer reports, usage, and the settings sent. Every attempt is kept: failed tries, status checks and repair re-runs.
  c. Every medical-code lookup is recorded, including one answered from our own code table. That entry is marked as ours, with the row that answered (item i).
  d. Every AI call reads the cut-off signal. A cut-off answer fails its section by name; repair re-runs it; if it is still cut off, the document fails visibly (R7). The record summary is included.
  e. The record belongs to its package. Each ingest records only its own calls; a re-ingest's package has its own record, and the earlier record stays with the earlier package.
  f. The source PDF is stored once per document, keyed by source_hash, so every package of that document has it.
  g. Full vendor answers are kept only in the user's package. Consent comes after ingest, so the server keeps nothing from a user's document for later use (owner ruling, 2026-10-22).
  h. Each medical-code lookup's entry keeps the full answer and its headers. Nothing is cut down before it is recorded.
  i. A lookup answered from our own code table records the row that answered, in full, with its own dates. Every row an ingest adds to our code table is recorded too.
  j. Every code on an atom carries its code system's release version (the industry standard, FHIR Coding.version). RxNorm: the release from RxNav's version address, recorded on each ingest. NLM Clinical Tables (LOINC, ICD-10-CM, conditions) reports no version: those codes record "no version reported" and the lookup time.
  k. Our own code table never changes its code content in place (name, code system, code, display name, confidence). A change adds a new row with its date and is reported to the NCC. Today a changed display name is dropped with no report; that is fixed. The two recorded exceptions stand: the "last checked" bookkeeping date and the one-time secondary-codes fill (recordhealth-api `../recordhealth-api/docs/KT_MASTER.md` § 5. Append-only rule and its one exception).
  l. Build piece 1, the one recording point (owner ruling 2026-10-23, recorded 2026-10-27). Recording sits at the two shared call points, and the AI passes and the medical-code lookups are moved onto them. Each entry is written as its call happens. The record is kept like the spend ledger: never cleaned up, carried through retry, release and repair. The spend ledger stays the spend control. The AI library's hidden retries are removed, so every try is recorded under our own 3-try policy; fewer silent retries is the accepted cost. A call that never got an answer still gets an entry. A failed entry write never blocks the ingest, goes to the NCC, and is counted in the record.
  m. Our own code table (owner ruling 2026-10-27). Its reads and writes are database calls, not web calls, so they are recorded where they happen, not at the two shared call points. Each entry is marked as ours and carries the row. Item l's "the medical-code lookups are moved onto them" means the web lookups (NLM, RxNav).
  n. Where the record lives (owner ruling 2026-10-27). The record is kept in the job's own storage like the spend ledger, is never copied to Postgres, is added to the result as a declared field, and is carried through repair.
  o. Code provenance in our own code table (owner ruling 2026-10-27). Each row a live lookup adds stores where the match came from: the service that answered, the code system's release version (or "no version reported"), and the lookup time. A later ingest answered from the table carries that row's provenance with the row (item i). Rows added before this show "not recorded", never a guessed source. Built in build piece 3; the new columns go through a migration run only on the owner's explicit OK.
  p. Build piece 1 details (owner ruling 2026-10-27). Each vendor answer is stored in chunks, since one answer can exceed what a single stored entry holds; a chunk missing when the record is read back is an error to the NCC, never skipped. The three web code lookups take the same time limit and cancel as every other outside call. When repair rebuilds a result stored before a field existed, that field says "not recorded" instead of being missing while the result claims the current version; this applies to the vendor record and to the vendor job ids.
  q. Answers that cover the whole vendor account (owner ruling 2026-10-27). The job listings used to find a lost send, and the billing reads, list every user's jobs on our one LlamaCloud account. The package keeps only this user's rows from them and notes how many rows were left out. A reused (cached) result's job tag is removed when it names another job, and the entry notes it. A billing read made after the package is built cannot reach it; that charge stays in the server's spend records.
  r. Build piece 2, cut-off answers (owner ruling 2026-10-27). Every AI call during an ingest reads the cut-off signal. A cut-off answer is a failure with its own name, even when part of it looks usable; part of an answer is never accepted. A cut-off section or PHI chunk fails by that name, repair re-runs it, and if it is still cut off the document fails visibly (R7). A fact the PHI pass did not answer for (the pass failed, or its answer left the fact out) is never marked not PHI; its section is flagged for repair, at first run and in repair. The record summary is the exception to item d's last step (goal 2): repair re-runs a cut-off summary; if it is still cut off, the document ships without a summary and the gap is reported to the NCC. An empty summary is reported too.
  s. Build piece 2 follow-ups (owner ruling 2026-10-27). Item r's summary rule, narrowed: repair runs only on a document that already has a failed section, so a cut-off summary on an otherwise clean document ships without a summary and the gap is reported to the NCC; no repair is started for it. A fact the PHI pass did not answer for is held back from the served result, like a fact with no section, until repair answers it; it is never served or sent to the grading console labeled not PHI, and no new label is added. A full-document repair redo counts as unanswered only facts the PHI pass actually received. Every repair try counts toward the attempt limit, so the limit always fires.
  t. How unanswered PHI facts are held back (owner ruling 2026-10-27). A fact that sits in a section and that the PHI pass did not answer for is held per section, apart from the existing hold for facts with no section, which is unchanged. That section's own PHI repair reads and releases its held facts, and the section stays failed until every one is answered. This adds a new declared result field; the phone's half rides build piece 5.
  u. Repair never loses facts (owner ruling 2026-10-27). A section whose repair read fails or is cut off keeps every fact it was serving or holding, with their links; nothing is replaced. A repair answer with fewer facts than the section had never replaces the earlier facts, even when the PHI pass fails in the same try, and the section stays marked for a full re-read. The whole-document redo applies the same rule to sections that had already failed. Each case writes an error row to the NCC, and the section's record of what it held is never erased. A result's "not recorded" mark for a field (item p) stays until the job finishes, for the vendor record as for every such field.
  v. Build piece 3, code provenance (owner ruling 2026-10-28). Each coded fact carries the service that answered (or our own code table), the code system's release version ("no version reported" when the service gives none), the lookup time, and, when our table answered, that row's own provenance (item o). Each ingest that uses RxNav asks RxNav for its release once, recorded like any other call. Item k's "a change adds a new row": a changed name or confidence for a code already in our table is written as a dated row in a separate change-history table and reported to the NCC; the main table's rows and its readers stay as they are. Our code table's database is added to the migration tool, and its migrations run only on the owner's explicit OK; it has no staging copy, so a migration lands on the one database both servers use.
  w. Build piece 4 (owner ruling 2026-10-28). The form reading runs in production as in staging, with the same settings; a cached page-reader result made without it is never reused for a run with it. The page-reader result is requested with every output option LlamaCloud offers (plain text, formatted text, the full-document forms of both, image information, raw settings and debug output, alongside the items, words, job details and form reading), all kept in the vendor record (widened 2026-10-28). Every page-reader item dropped while turning the answer into lines is counted and reported to the NCC. The two timing fields that always read zero get real times, and the fact count includes the record summary. The source PDF is stored once per document, keyed by its content fingerprint (source_hash); a second package of the same document reuses it and never writes a stray copy; a failed first write leaves nothing pointing at a missing file and is reported. Whether LlamaCloud can report the version that actually ran, for the page reader and for the lab extractor, is tested once on staging; if it cannot, the record says the version was sent and not reported back.
  x. Build piece 4 details (owner ruling 2026-10-29). Every output LlamaCloud offers, for the page reader and the lab extractor, is requested and kept in the vendor record, images and the output PDF included; the request lists every output by name and a test fails when any listed output is not requested and kept. Item w's "raw settings and debug output" means the settings we send, the job's timing record and the lab extractor's own record of its settings. Nothing is cut for size (R14). A saved page reading is reused only when it was made with the same request settings, form reading included; a saved reading with no settings on record is never reused. Every page-reader item dropped while turning the answer into lines is counted, one NCC error row per document with counts by kind. The atom reading time is taken out of the page-reader time, so no step's time counts twice; the atom count includes the record summary. The source PDF is written first, under its content fingerprint and only when not already there, and the document points to it only after it lands; a failed write leaves no pointer and is reported to the NCC; a file left by a failed run is reused, never a stray; existing files stay until the planned wipe. The reading tier is recorded as a tier, never as a version. A version LlamaCloud reports is kept; when none is reported the record says it was sent and not reported back. A reused reading is marked both ways: we already held the vendor job, or LlamaCloud handed back a job older than our send.
  y. Unchecked PHI atoms are served, never held (owner ruling 2026-10-29; supersedes the hold in items r, s and t). When the PHI pass did not answer for an atom (its pass or chunk failed, its answer was cut off, or it left the atom out), the atom is served normally, with no token and not marked PHI, and carries a "PHI Check Failed" flag in the result. Its section is not failed for it, no repair is started for it, and the document is never blocked by it. Each document writes one NCC error row with the count of unchecked atoms by section kind, counts only. The phone keeps the flag in the stored record and shows nothing new. The workflow is closed-loop under the BAA with patients managing their own records; the size of the issue is measured on real patient data first.
  OR-94 shipped: pieces 1 to 4 api (see `../recordhealth-api/docs/INGEST_ARCHITECTURE.md` § The vendor record (`src/vendor-record.mjs`, PACKAGE_DESIGN build pieces 1 to 5)); piece 5, the phone, needed no change (audit 2026-10-29; end-to-end on staging package 70b065ac, 2026-10-30); production since 2026-10-30.
  Carried from OR-92: the page reader's version is recorded and the vendor is asked whether a fixed version can be requested; its job details are read from where they actually sit; a cached parse is recorded as cached; the form reading is kept in both environments; real per-call times replace the two zero timing fields.

### Server-described fields and what remains

- OR-95 (server-described fields, owner rulings 2026-12-22): five rulings, a to e, written out in § 5. The schema layer. The served field list carries a label, a display type and a place per shown field (a); the phone may read those three and nothing else for display (b); a shown field is copied from the stored core onto the atom and drawn with the server's label, so a new shown field is a server change only (c); an unknown place or display type is not drawn and is reported (d); a raw wire name or code-shaped string is never a label (e). Supersedes OR-7's "not displayed in v1" for shown fields; closes ROADMAP F-NEW-QR's carrier question.
- Open: none.
- Next free ruling number: OR-96.

---

## 12. Side findings filed out of this design

Filed at ROADMAP 2026-08-27: F-NEW-QF, F-NEW-QG, F-NEW-QD. To file at the next ROADMAP pass: `.parsed.enc` write-only on the phone; atom_class inferred from kind instead of read; `buildAtom`'s dead `fallbackProducedAt`; `../RecordHealth_App/docs/DATA_MODEL.md` § 7.6 Wire payload — single buildAtom path credits CellWalker as producer; ADI upload route has no request-body cap; `grading/stats` counts submissions as documents; F-NEW-AF premise stale and two grading columns exist only on Neon with no migration file; `review_phi_detections` is dropped; token identity reconciliation across devices (§ 8. Hard questions and tradeoffs, item 5).

Filed sprint 5: F-NEW-QT (nearby phone-to-phone archive transfer as a key-providing door); F-NEW-QU (remote link share as a key-providing door, blocked on an R2 BAA); F-NEW-QV (an archive import cannot file a record under a patient the archive does not name); F-NEW-QW (DEBUG import screen usability: mode labels, restore confirmation, report legibility).
