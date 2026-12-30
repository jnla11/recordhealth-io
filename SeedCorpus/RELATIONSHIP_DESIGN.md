# Relationship Design

Status: design
Last verified: 2026-12-30
Version: 2
Role: The relationship model: how a relationship between two things is recorded, declared, authored, inferred, graded, indexed and exported.

Owns the relationship model for Record Health: how a relationship between two things is recorded, declared, authored, inferred, graded, indexed, and exported. One home for the definition; every other doc points here and restates nothing. Supersedes the edge mechanics in `../RecordHealth_App/docs/DATA_MODEL.md` § 3.3.1 AtomEdge — typed atom relationships (AtomEdge becomes a display projection, § 8. Derived layers on the phone), the relationships list in `PACKAGE_DESIGN.md` § 6. Gradeable units, the edge addressing sentence in `archive/ADI_GRADING_DESIGN_2026-12-28.md` § 3. Grading entries (historical), and the link-authoring proposal audited 2026-09-05 (F-NEW-RM). `EVENTS_INTERACTIONS_DESIGN.md` keeps the semantics of events and keystone confirmation; its membership edges register here (§ 3. Two homes, one shape). Grounded in two inventories of 2026-09-05: Worker side (43 sites, 13 test pins, 7 doc statements, no two of which agreed on shape; recordhealth-api SESSION_LOG 2026-09-05) and phone side (R1a: 92 production lines across 11 files, 19 pinning tests, 24 doc statements of which 6 are stale, and eleven relationship shapes beside AtomEdge; RecordHealth_App SESSION_LOG 2026-09-05; the disposition of each shape is § 8.1 Phone-side shapes and their disposition (R1a)).

**Owner rulings, fixed points (2026-09-05):**

- RL-1. A relationship is its own object, never a field on either participant. It names a source, a kind, a target, and who asserted it. This replaces child-pointer edges (`atom_edges` on the atom) and is chosen over FHIR's container-list serialization; both are one party's serialization of a two-party fact, and storing a two-party fact on one party is what produced the drift.
- RL-2. One declared vocabulary, the registry (§ 2. The registry). A kind that is not in the registry does not exist. Emitters can only emit registered kinds; the census reads its closed list from the registry; the published schema is generated from it; the console builds its controls from the published schema; the phone decodes against the published schema, flags unknown kinds loudly and renders them as text; a test fails the build when any emitter produces an unregistered kind. (Corrected at R3-3: "refuses" was the wrong verb for a CONSUMER. A kind the phone has not heard of is a kind the registry gained since its last schema fetch — refusing it would blank a real relationship over a stale cache, so the consumer renders it under the default behaviour and says it did not recognise it. An EMITTER producing an unregistered kind is still a build failure; that half is unchanged.)
- RL-3. Two homes, one shape. A relationship between two things inside one document lives in that document's package (core or amendment log). A relationship that crosses documents, or joins a document to a person, an interaction, or an event, lives in the patient-level relationship store on the phone. The registry declares which home each kind is allowed. A cross-document relationship never enters a package.
- RL-4. Asserted and inferred are distinct statuses of the same entry. AI never asserts a relationship. It may infer one, with a confidence score and the evidence it rests on, and no consumer treats an inferred relationship as fact. A keystone question is not a relationship; the user's confirmation is. This restates the app's sacred rule 12 with the inference case named.
- RL-5. Inferences are a derived layer. Assertions are source of truth; inferences are recomputed from assertions and atoms and are never the only record of anything. An inference that cannot be regenerated or re-derived from stored evidence has become a fact nobody asserted, and that is forbidden.
- RL-6. People are entities, names are atoms. A name on a page is a PHI atom in a package. A person is a patient-level entity with aliases. "Which one is the provider" is a role relationship between a person and a document or interaction, per document, never a property of the name. People and roles never leave the phone.
- RL-7. Endpoints need ids that mean the same thing in every package and at every rebuild. Ruled 2026-09-05 (R1b): the Worker uuid minted once per parse and persisted in the core is the section id, and sections are addressed by it everywhere (amendment targets, ADI projection attribute, patient-store entries with `package_id` beside it). The v1.0/v1.1 premise "minted per rebuild" was wrong; the id already survives rebuild, repair, the ADI round trip, and the archive because the core is immutable. A new parse mints new sections and is joined by `continues`, never by id match. Tables get Worker uuids by the same rule at first assembly (the parse-side id embedding the record id, and the extract-side counter, both retire); rows stay `table_id:row_index`. Detail § 10. Stable identity.
- RL-8. FHIR is the door, not the model. Export reproduces FHIR's container lists by a filter over the list by kind and a direction flip declared per kind in the registry. Import walks FHIR's lists and writes relationship entries. Asserted relationships export; inferred ones do not unless a kind's registry entry says otherwise.
- RL-9. Timing. This lands before ADI console step 3 (the first console code that reads edges) and while both ADI databases hold no relationship rows. Zero migration, zero scaffolding; that window closes when the console learns the old shape.
- RL-10. One relationship model on the phone. The care graph is absorbed: its edge kinds register, its edges become entries in the patient store, its own store retires, and its traversal reads the relationship index. Every other relationship shape the phone carries today (§ 8.1 Phone-side shapes and their disposition (R1a)) is either registered as a kind or retired; none survives as a parallel definition. Ruled 2026-09-05 (absorb over derive).
- RL-11. An entry's id is minted once, by its author, at the moment it is first stored, and persisted. Decode never mints. Today AtomEdge.id is a fresh uuid at every decode and every rebuild, so no edge on the device has an identity; that ends at R3.
- RL-12. FHIR ingest writes relationship entries. A lab panel that arrives as a FHIR bundle and a lab panel extracted from a PDF are one object inside the app: same kinds, same store, same index. Today FHIR ingest reads no relationship at all (hasMember, DiagnosticReport.result, Composition sections unread; encounter kept as a raw id string); that is R4.

---

## 0. Framing: the logic problem

A relationship is a fact with three parts: this thing, is related in this way, to that thing. Every prior shape in this codebase wrote the fact on one of the two things. The pipeline wrote it on the child (a lab row carries `belongs_to_panel`), because the child was in hand when the fact was discovered. FHIR writes it on the parent (`Observation.hasMember`, `Composition.section.entry`), because a lab system composes the panel first. Both store a two-party fact as a property of one party, and three consequences follow with no way around them: the fact can only exist if its host exists, so a relationship between two non-atoms has nowhere to live; the host's cardinality limits the fact, so one result in two panels cannot be said; and every consumer must know which host to look on, which is why the ADI console read the same field two opposite ways.

The 2026-09-05 inventory is the evidence. The address edge mints an id nothing reads. One emitter lowercases its target, the other does not. The ADI column the console reads is NULL on every row because the package projection stopped writing it, so every grouping feature has been dark since sprint 6. The server's edge-kind list has two members, the phone's has five, and the server's census is closed, so a phone date edge in a package would census as drift. The server declares edge authors it cannot produce. The amendment route accepts an edge as a target with no rule for naming one. None of this was carelessness. It was the shape.

The correction is to store the fact as its own object (RL-1), declare the vocabulary once (RL-2), and derive or test every dependent from it. Values got this discipline with the vocabulary dictionary, fields got it with the schema layer; relationships are the third leg.

---

## 1. The relationship entry

```
Relationship (illustrative, not wire)
id             : uuid, lowercase, minted by the author at creation
kind           : registry kind (§2)
source         : { entity, id }
target         : { entity, id }
status         : asserted | inferred
author         : pipeline | walker | reviewer | user | system
authored_at
confirmed_via  : keystone | forwardAssignment | reviewer_console    (asserted only, when a person confirmed)
confidence     : 0..1                                                (inferred only, required)
evidence       : [ { entity, id } ]                                  (inferred only, required, non-empty)
inferred_by    : { engine, version }                                 (inferred only, required)
supersedes     : relationship id                                     (optional; §4)
```

Endpoints are addressed by the identity rules in `archive/ADI_GRADING_DESIGN_2026-12-28.md` § 3. Grading entries (historical) (atom by id; section by stable id once § 10. Stable identity lands, ordinal until then; table row by `table_id:row_index`; cell by `table_cell_ref`; person and interaction by their patient-level ids). An entry stores ids, never values (the value lives only on the endpoint; unchanged from the prior edge rule).

Uniqueness: at most one live asserted entry per (kind, source, target). The id is the identity of the entry; the triple is the identity of the fact. Two asserted entries for one triple is a refusal at every door. Any number of inferred entries may exist for one triple across time; the fold shows the newest (§ 4. Asserted and inferred).

Where the list sits:

- In the ingest result (the package core): a top-level `relationships` array beside `atoms` and `sections`, emitted by the Worker. `atom_edges` on the atom retires from the wire.
- In the amendment log: authored entries as `op: add, target.entity: relationship`. The VALUE IS NOT THE ENTRY (corrected at R3, audit rulings 40/41): it is the Worker's declared `relationship_authored` shape — `{ kind, source, target, note? }` — and the rest of the entry comes from the envelope the log already carries. The entry's `id` is `target.id`; `author` and `authored_at` are the amendment's own; `status` is `asserted` by definition, because an authored add IS an assertion. There is no `status` member on the wire and no `confirmed_via`: a reader that needs to tell "a person confirmed this" from "the walker computed it" reads `author`. Withdrawal is `op: remove` on the entry id; verdicts on a pipeline entry target the entry id. Shape per `PACKAGE_DESIGN.md` § 3. Amendments: one log, every author and the Worker's `relationship_authored` declaration.
- On the phone, patient level: the relationship store (§ 3. Two homes, one shape), append-only, encrypted like every sidecar, holding user, keystone, system, and inferred entries whose kinds are declared patient-home. Append-only has ONE carve-out — sacred rule 7 carve-out #3: the walker's `same_clinical_event` partition is REPLACED WHOLE on each rebuild, ids reused by triple (RL-11), because a re-emission over a document that already has entries would compound rather than replace.

---

## 2. The registry

The single declared vocabulary of relationship kinds. Lives in the Worker as a declaration the schema generator reads (`recordhealth-api/src/result-schema.mjs`, beside ENTITIES), published on `GET /v1/schema` as a top-level `relationships` key, versioned with `SCHEMA_VERSION`. Hand-kept lists anywhere else (`EDGE_KINDS` in ingest-vocab, the console's grouping code, the phone's `EdgeKind` enum as a closed set) retire or become generated from it.

One registry entry:

```
kind             : string, snake_case, the wire value
source           : [entity]           allowed source entities
target           : [entity]           allowed target entities
cardinality      : one | many          live asserted targets per (source, kind)
home             : package | patient   where an entry of this kind may live (RL-3)
emitted_by       : pipeline | walker | null
authoring        : [reviewer | user | walker]   who may assert one through a log or store write
inferable        : bool                whether the inference engine may propose one
confirm_at       : 0..1 | null         confidence at which a keystone question fires (inferable only)
consumer_policy  : asserted_only | show_inferred_labeled   what a summary, query, or export may use
adi_visible      : bool                whether entries of this kind may travel to the ADI (people roles: false)
fhir             : { element, direction: same | inverse | flatten } | null   (§9)
display_behavior : group | compose | date_of | same_as | text | none   how a consumer renders it (R3-3)
priority         : integer | null       order among `date_of` kinds (lower wins); null on every other row
since            : schema version
doc              : one line
```

Initial registry (v1). Kinds the pipeline emits today, registered as they are; kinds other designs already define, registered so they stop being private mechanisms; kinds this design introduces, marked.

**`display_behavior` and `priority` (R3-3, ruled 2026-09-07).** The phone holds no kind list: it reads the registry and dispatches on the BEHAVIOUR. `group` draws a header row over its members (a lab panel); `compose` folds members into one rendered value (an address); `date_of` resolves the source's date in `priority` order; `same_as` says two things are one thing; `text` renders a line — the honest placeholder for the five patient-level kinds no design has yet declared a behaviour for; `none` means declared and INDEXED but rendered by no behaviour, which is the ruling for the four containment kinds (`member_of_section`, `section_in_section`, `row_in_table`, `table_in_section`) because the section and table stores already carry that fact and drawing it again from the relationship list would be a second carrier. An UNKNOWN kind renders as text — `none` is a declared silence, not the fallback. The three `date_of` priorities (collected 1, observed 2, reported 3) are the shipped walk order `bestDate` used before the registry owned it.

**The three date kinds are PACKAGE-home and `cardinality: many` (R3-1 and audit ruling 42, ruled 2026-09-07).** A walker date row joins two atom ids inside ONE document, and RL-3 already says where such a fact lives; `authoring: ["walker"]` is a third authoring role, and it does not make those kinds reviewer-authorable (the ADI's filter reads `reviewer`). `many` because a result with two collection dates on the page produces two rows: the walker writes every row it finds and the phone resolves on READ by `priority` then same-page proximity. Resolving at write time was a silent drop of a real observation.

### The registered kinds

Regenerated 2026-12-08 from the registry (recordhealth-api src/result-schema.mjs, SCHEMA_VERSION 72).

| kind | source → target | card. | home | emitted_by | authoring | inferable | fhir | display | priority | note |
|---|---|---|---|---|---|---|---|---|---|---|
| belongs_to_panel | atom_extract → atom_extract | one | package | null | reviewer | no | Observation.hasMember, inverse | group | null | RETIRED EMITTER (GR-345, GR-324): the pipeline makes no labPanel atom and no panel link for a table heading; a lab row's panel is the table section it sits in (GR-364), found by its table_cell_ref.table_id. The row stays declared so a package stored before the tables build, whose entries carry this kind, reads as known vocabulary until the one wipe (GR-341); nothing emits it (emitted_by null, like row_in_table). (proposed: inferable, confirm_at, consumer_policy, adi_visible) |
| belongs_to_address | atom_extract → atom_extract | one | package | pipeline | reviewer | no | Patient.address, flatten | compose | null | A city / state / zip atom's membership in its street-address anchor. Absent anchor ⇒ no entry. (proposed: inferable, confirm_at, consumer_policy, adi_visible) |
| member_of_section | atom_narrative, atom_extract, atom_form_field, atom_reviewer → section | many | package | pipeline | reviewer | no | Composition.section.entry, inverse | none | null | A section an atom sits in. A fact is its own words and sits wherever its words are: one entry per section holding at least one of its words, so a fact whose words sit in two sections carries two (a corrected core; a section the section pass writes holds whole lines, so an ingested fact carries one). From the pipeline — narrative atoms: the Atom Pass `section_id` stamp, the section whose words the pass was shown; extract atoms: WORD CONTAINMENT at assembly, the innermost section whose containedWords hold the atom's first resolved word (page, line, word), stamped onto the atom's `section_id` so field and entry agree by construction; no containing section ⇒ no stamp, no entry (ruling I-4). In a corrected core the entries are read from the final sections' words (factSectionReader) and `section_id` is the first of them; no entry moves a fact whose pointer names words. A fact whose pointer names none carries the one section recorded on it. (proposed: inferable, confirm_at, consumer_policy, adi_visible) |
| section_in_section | section → section | one | package | pipeline | reviewer | no | Composition.section.section, inverse | none | null | A section's parent. Emitted at assembly from `parentId` (one entry per section with a non-null parent); the field stays as the section builder's carrier. Registered pipeline at R2 rather than sprint 10 because the discipline test requires an emitter for every pipeline row (ruling I-3). (proposed: inferable, confirm_at, consumer_policy, adi_visible) |
| row_in_table | atom_narrative, atom_extract, atom_form_field, atom_reviewer → table | one | package | null | reviewer | no | null | none | null | A lab row's membership in its table: the LAB ATOM in the table its table_cell_ref names (the tables build, piece 2; the separate row object is retired). Derived by the lock's rebuild from the live lab atoms' memberships; no assembler emits it (table_cell_ref is the carrier). (proposed: inferable, confirm_at, consumer_policy, adi_visible) |
| table_in_section | table → section | one | package | null | reviewer | no | null | none | null | A table in the section that records its table id (GR-364), never a row's section. Derived by the lock's rebuild; no assembler emits it (section.table_id is the carrier). (proposed: inferable, confirm_at, consumer_policy, adi_visible) |
| sample | atom_narrative, atom_extract, atom_form_field, atom_reviewer, table → atom_narrative, atom_extract, atom_form_field, atom_reviewer | one | package | null | reviewer | no | null | text | null | A lab test condition (GR-449): which sample was tested. Source: the table it is printed over, or the one lab row it is printed for; target: the condition fact. A table's link reaches every row through row_in_table and is never copied onto a row; a row's own link wins (GR-450). (proposed: inferable, confirm_at, consumer_policy, adi_visible) |
| method | atom_narrative, atom_extract, atom_form_field, atom_reviewer, table → atom_narrative, atom_extract, atom_form_field, atom_reviewer | one | package | null | reviewer | no | null | text | null | A lab test condition (GR-449): how the lab measured it. Source: the table it is printed over, or the one lab row it is printed for; target: the condition fact. A table's link reaches every row through row_in_table and is never copied onto a row; a row's own link wins (GR-450). (proposed: inferable, confirm_at, consumer_policy, adi_visible) |
| fasting | atom_narrative, atom_extract, atom_form_field, atom_reviewer, table → atom_narrative, atom_extract, atom_form_field, atom_reviewer | one | package | null | reviewer | no | null | text | null | A lab test condition (GR-449): whether the patient fasted. Source: the table it is printed over, or the one lab row it is printed for; target: the condition fact. A table's link reaches every row through row_in_table and is never copied onto a row; a row's own link wins (GR-450). (proposed: inferable, confirm_at, consumer_policy, adi_visible) |
| column_in_table | corrected_table_column → table | one | package | null | reviewer | no | null | none | null | A column belongs to its table (GR-583). Written with the column by the column tool; a column holds no table id of its own. (proposed: inferable, confirm_at, consumer_policy, adi_visible) |
| header_names_column | corrected_table_text → corrected_table_column | many | package | null | reviewer | no | null | none | null | The label row names a column (GR-583, GR-596 C): one entry from the label row (a table text) to each column it crosses. A column's header is that crossing. One label row per table. (proposed: inferable, confirm_at, consumer_policy, adi_visible) |
| part_in_column | lab_part → corrected_table_column | one | package | null | reviewer | no | null | none | null | A row's part sits in a column (GR-582, GR-583): built by Save from the crossing of the row's words and the column's words. What the part is (the result, the units, the range, the flag) is read from the column's meaning. (proposed: inferable, confirm_at, consumer_policy, adi_visible) |
| header_over_column | corrected_table_text → corrected_table_column | many | package | null | reviewer | no | null | none | null | A header that sits over several columns (GR-584): one entry from the header (a table text) to each column the merge box touched. A header names one column or sits over several, never both. (proposed: inferable, confirm_at, consumer_policy, adi_visible) |
| title_row_in_table | corrected_table_text → table | one | package | null | reviewer | no | null | none | null | A section title row inside a table (GR-584). It covers the rows under it until the next one, read from the order of appearance, never from an entry. (proposed: inferable, confirm_at, consumer_policy, adi_visible) |
| summary_row_in_table | corrected_table_text → table | one | package | null | reviewer | no | null | none | null | A summary row that is not a lab (GR-584). (proposed: inferable, confirm_at, consumer_policy, adi_visible) |
| note_on_table | corrected_table_text → table | one | package | null | reviewer | no | null | none | null | A note or footer that applies to the whole table (GR-584, GR-595): any printed footnote that is not a condition. Its words need not be inside the table's own. (proposed: inferable, confirm_at, consumer_policy, adi_visible) |
| title_of_table | corrected_table_text → table | one | package | null | reviewer | no | null | none | null | The table's Title: its printed heading (GR-647), one per table. The first draft places the table section's recorded heading line as the Title (GR-641). (proposed: inferable, confirm_at, consumer_policy, adi_visible) |
| collected_at | atom_narrative, atom_extract, atom_form_field, atom_reviewer → atom_narrative, atom_extract, atom_form_field, atom_reviewer | many | package | walker | walker | no | Observation.effectiveDateTime, same | date_of | 1 | Phone date edge, Layer 2: a result → its collection dateAtom. (proposed: inferable, confirm_at, consumer_policy, adi_visible) |
| reported_at | atom_narrative, atom_extract, atom_form_field, atom_reviewer → atom_narrative, atom_extract, atom_form_field, atom_reviewer | many | package | walker | walker | no | DiagnosticReport.issued, same | date_of | 3 | Phone date edge: a result → its report dateAtom. (proposed: inferable, confirm_at, consumer_policy, adi_visible) |
| signed_at | atom_narrative, atom_extract, atom_form_field, atom_reviewer → atom_narrative, atom_extract, atom_form_field, atom_reviewer | many | package | walker | walker | no | Composition.attester.time, same | date_of | 4 | Phone date edge: a result → its signed dateAtom (GR-335); last on a lab result's date ladder, after report (GR-428). (proposed: inferable, confirm_at, consumer_policy, adi_visible) |
| observed_at | atom_narrative, atom_extract, atom_form_field, atom_reviewer → atom_narrative, atom_extract, atom_form_field, atom_reviewer | many | package | walker | walker | no | Observation.effectiveDateTime, same | date_of | 2 | Phone date edge: an observation → its observed dateAtom. (proposed: inferable, confirm_at, consumer_policy, adi_visible) |
| same_clinical_event | atom_narrative, atom_extract, atom_form_field, atom_reviewer → atom_narrative, atom_extract, atom_form_field, atom_reviewer | many | patient | walker | user | yes | null | same_as | null | Phone, existing: two atoms belong to one clinical event. (proposed: confirm_at, consumer_policy, adi_visible) |
| member_of_event | document, interaction, section, atom_narrative, atom_extract, atom_form_field, atom_reviewer → event | many | patient | null | user | yes | null | text | null | `EVENTS_INTERACTIONS_DESIGN.md` § A.2 Event / Complaint EventMembership; granularity is the source entity. Confirmation is a keystone answer. (proposed: confirm_at, consumer_policy, adi_visible) |
| part_of_interaction | document → interaction | one | patient | null | user | yes | DocumentReference.context.encounter, same | text | null | The fragmented-report case (§ 4. Asserted and inferred): a document belongs to a visit. (proposed: confirm_at, consumer_policy, adi_visible, fhir) |
| continues | document → document | one | patient | null | user | yes | DocumentReference.relatesTo, same | text | null | A report that extends another; ALSO the join between a re-parse's package and the prior package (§ 10. Stable identity) — never an id match. (proposed: confirm_at, consumer_policy, adi_visible) |
| has_role | person → document, interaction | many | patient | null | user | yes | PractitionerRole, same | text | null | § 6. People and roles: the role value rides the ENTRY (`role`: patient \| treating_provider \| ordering_provider \| performing_technician \| interpreting_provider \| facility), per document. adi_visible false is RULED (§ 6. People and roles), not proposed. The FHIR element is per role (PractitionerRole / Observation.performer / ServiceRequest.requester) and resolved by the export table, not here. (proposed: confirm_at, consumer_policy, fhir) |
| affiliated_with | person → organization | many | patient | null | user | yes | PractitionerRole.organization, same | text | null | Absorbs ProviderEntity.organizationIds / OrgEntity.providerIds (§ 8.1 Phone-side shapes and their disposition (R1a), R5). (proposed: confirm_at, consumer_policy, adi_visible) |
| (care graph kinds) | per CareGraphEdgeKind | per kind | patient | walker (CareGraphBuilder) | none | yes (carries confidence today) | per kind | per kind | null | the 16 CareGraphEdgeKind cases register under their existing names at R5 (RL-10); rows generated then, not hand-listed here |

*Regenerated 2026-11-07: the 2026-09-07 table had drifted. Rows changed by the regeneration: belongs_to_panel (emitter retired, GR-345, GR-324, GR-364); member_of_section, row_in_table, table_in_section, collected_at, reported_at, observed_at, same_clinical_event, member_of_event (reviewer-created facts admitted as sources; table links derived at the lock, GR-364); sample, method, fasting (form-field facts admitted as source and target); signed_at added (GR-335, GR-428). The code is the one home of the registry; this table is a copy.*

*Annotated 2026-11-06: GR-449 adds three kinds (sample, method, fasting); GR-450 and GR-451 rule that a condition or date printed once over a table is linked once to the table and reaches each row through the chain, a row's own entry winning. This changes the per-result date rows of R3-1 and ruling 42; the phone rework is ROADMAP F-NEW-ACQ. ADI_GRADING_DESIGN.md owns the rulings. Shipped 2026-11-07 on the server (api 1c8ca4f, aec9ee6): the three rows above; the resolver with row-over-table precedence is in grading rules; ADI_GRADING_DESIGN.md GR-458 adds the endpoint refusal.*

`inferable`, `confirm_at`, `consumer_policy`, and `adi_visible` per kind are proposed values pending the inference sprint's own design; the columns are ruled, the numbers are not. The published registry carries a `proposed` marker on those columns so no reader takes a proposed number as final (R2 ruling I-10).

### Unregistered kinds, the entry shape and registry discipline

**Not registered (R2 ruling I-1, 2026-09-05):** `SectionRef`'s five sub-kinds (requester, basedOn, performer, subject, encounter). The live Worker emits none; the only producer is a dead Section Pass v3 prompt; no consumer reads them; the phone type retires at R3. Registering kinds for a shape that is itself being retired is scaffolding. When a real emitter of section references exists, its kinds register then, under their own design.

**The entry shape is declared once (R2 ruling, 2026-09-05).** The Worker's published schema declares the full entry of § 1. The relationship entry, including the members the Worker never emits (`confirmed_via`, `confidence`, `evidence`, `inferred_by`, `supersedes`), marked optional and never-Worker-emitted and exempt from the emit-coverage walk. The phone decodes against that published shape and declares no shape of its own.

Registry discipline, mechanical, not advisory: the registry is the source the generator reads; the emitters import their kind constants from it; the census reads its closed list from it; a coverage test asserts every emitted kind is reached by the rich fixture and every registered `emitted_by: pipeline` kind is actually emitted; the console reads the published registry and holds no kind list (grep-pinned); the phone decodes the published registry and treats an unregistered kind as a loud FLAG rendered as text, never a silent drop (RL-2, corrected at R3-3). When the registry changes, `SCHEMA_VERSION` bumps, and **a package is read under the CURRENT registry.** (Corrected at R3, audit finding 2: v1.3 through v1.4 cited a PACKAGE_DESIGN OR-2 rule of the opposite shape — "every package is read under the registry it was minted against" — and PACKAGE_DESIGN contains no such rule. The citation was to text that does not exist and is deleted here and in the code comment that copied it.) All existing data is re-ingestable, so a package minted under an older registry costs a re-ingest, not a compatibility layer. A per-version registry is filed as **F-NEW-SA** with NO owner and no reason: it gets a number so the idea is not re-invented, and it stays unowned until a reason to read a package under a retired registry actually appears.

---

## 3. Two homes, one shape

**Package home.** The core's `relationships` array holds what the pipeline asserted about this document. The amendment log holds what a reviewer asserted, withdrew, or judged about this document. Both are sealed under `package_hash` (R15). Nothing in a package refers to anything outside it.

**Patient home.** The phone's relationship store holds every entry whose kind is `home: patient`: `same_clinical_event`, event membership, interaction and document joins, person roles, and every inferred entry. It is append-only, device-encrypted, part of the essential CloudKit set, and exported in the `.rhpkg` archive beside the packages (the archive already carries the patient index slice; the store joins it). It never travels to the ADI (`adi_visible: false` kinds) except where a kind explicitly allows it. Append-only has ONE carve-out here — sacred rule 7 carve-out #3: the walker's `same_clinical_event` partition is replaced whole per rebuild, ids reused by triple (RL-11). The carve-out is scoped to that partition and to nothing else in the file.

**The walker writes in BOTH homes, and RL-3 is what sorts its rows (R3-1, ruled 2026-09-07).** v1.4 read as if the walker were a patient-store writer by definition. It is not: the rule sorts by what the fact SPANS, not by who wrote it.

- `collected_at` / `reported_at` / `observed_at` join two atom ids INSIDE one document. They go in that document's package amendment log, as `op: add` entries authored `walker` — the phone's second writer at the package door after the reviewer. This is also the only answer that works for an UNSORTED record: it has one package and therefore one home, where a per-patient file would have had none.
- `same_clinical_event` joins atoms ACROSS documents. No single package holds both ends, so it stays in the patient file.

The walker's log write is decided by DIFF and nothing else: an identical triple set means no write at all; otherwise remove-and-add over the changed triples, one `amendment_version`, and the package is re-sealed. There is no walker version constant — the log's live rows ARE the record of what the walker last produced, and the diff against them is the only decision (the version-constant convention, § 15. Rulings log). A live row whose triple is still produced keeps its id across every build (RL-11).

`EVENTS_INTERACTIONS_DESIGN.md` § A.2 Event / Complaint's `EventMembership` and `EVENTS_INTERACTIONS_DESIGN.md` § A.4 Comorbidity chains (complaint → complaint)'s `EventEdge` are entries in this store under `member_of_event` and a future `related_to_event`; their confirmation flow, tombstones, and "values never live on events" rule are unchanged and stay in that doc. This doc owns the entry shape and the registry; that doc owns what an event is.

---

## 4. Asserted and inferred

Rulings: RL-4; RL-5.

**Asserted** entries come from an author with standing: the pipeline deterministically (a row under its header), the walker deterministically (a date next to a result), a reviewer through the console, or the user confirming a keystone question. They have no confidence field; they are true until superseded.

**Inferred** entries come from the inference engine, a derived layer on the phone that reads atoms, codes, dates, and asserted relationships, and proposes relationships the pipeline could not see because the evidence spans documents. Each carries `confidence`, non-empty `evidence`, and `inferred_by`. Consumers read `status`: a summary, a query, an export, or a keystone prompt uses an inferred entry only as its kind's `consumer_policy` allows, and shows it as inferred when it shows it at all.

**Lifecycle.** The worked case: document one is a lab sheet with hemoglobin, LOINC 718-7, a collection date, no visit context. The engine infers `part_of_interaction` toward a known visit at 0.4, evidence: the date atom and the visit's date. Document two arrives, a visit summary with the same date, the same provider, a line ordering a CBC. The engine reruns; a new inferred entry lands at 0.9 with `supersedes` pointing at the 0.4 entry and evidence naming document two's atoms. At the kind's `confirm_at` a keystone question fires once. The user confirms; an asserted entry lands with `author: user, confirmed_via: keystone`, and the inference's evidence is carried as its provenance. The inferred entries are superseded, not deleted; history shows the picture sharpening. A later document that contradicts the picture produces a lower-confidence entry superseding the higher one, and a keystone question if an asserted entry is now in doubt (the user, never the engine, retracts an assertion).

**Derived, precisely.** An inference produced by deterministic code is rebuildable from the store. An inference produced by a model call is not bitwise reproducible; it is stored with its evidence and engine version, and the rule that protects the doctrine is not reproducibility but standing: an inferred entry is never the only record of a fact, never exported as fact, never treated as fact by a consumer, and can be regenerated by re-running the engine over the same assertions. Wipe the inferred entries and nothing the user or a reviewer said is lost.

**Guardrail.** Inferring structure (which visit a result belongs to, which report continues which, which name is the ordering physician) is the app's job. Inferring clinical meaning is not. The registry's `inferable` column is where that boundary is written; a kind that would let the engine assert meaning does not get the flag.

---

## 5. Authors and the sacred rule

Sacred rule 12 ("AI never proposes edges") is restated in `../CLAUDE.md` (the outer folder's rule file) as:

> Relationships are entries in the relationship list, declared in the registry, never fields on an entity. AI never asserts a relationship. It may infer one with confidence and evidence; no consumer treats an inferred relationship as fact; a person's confirmation is what makes it asserted. `RELATIONSHIP_DESIGN.md` owns the model; point, do not restate.

Author values and what they may do: `pipeline` asserts package-home kinds deterministically at emit; `walker` asserts deterministically on device, into BOTH homes (R3-1): the three date kinds into the document's own package amendment log, `same_clinical_event` into the patient store — § 3. Two homes, one shape says which and why; `reviewer` asserts, withdraws, and judges package-home kinds through the amendment log; `user` asserts patient-home kinds by confirming a keystone or forward-assignment question, or by drawing one directly where the UI allows; `system` writes inferred entries and the reconciliation entries sprint 9 needs (token maps, imports). No author may write an asserted entry of a kind whose registry row does not list it.

---

## 6. People and roles

Rulings: RL-6.

Three layers. The name atom, PHI, in the package with its token. A person entity at patient level, with the names it has been seen under as aliases, the same raw-observed-strings-with-keys-re-derived pattern `PatientProfile.confirmedAliases` uses; the patient is the first person. Role relationships: `has_role` from a person to a document or interaction, the role carried on the entry (`patient`, `treating_provider`, `ordering_provider`, `performing_technician`, `interpreting_provider`, `facility`), roles per document because one doctor orders on Tuesday and treats on Thursday.

The guessing game runs as inference with evidence. First report from a practice: two names, one under "ordered by," one in a signature block; `ordering_provider` 0.6, `performing_technician` 0.5, evidence is label position. Fifth report from the same practice, same "ordered by" name every time, never in a visit note, never in a signature: the practice's default ordering physician, non-treating, 0.9, evidence five documents and zero encounters. A name recurring in visit notes with clinical language attached climbs toward `treating_provider`. The patient's own name resolves against the profile and its aliases from document one. At `confirm_at` a keystone question fires once ("Is Dr. X one of your doctors?"); the answer is an asserted entry the engine treats as fixed evidence thereafter.

Roles that a summary may show on an inference are a registry decision per role, not a code decision: "your treating provider" on a 0.6 guess costs trust; "ordering physician" at 0.6 costs nothing. People, aliases, and roles never leave the phone (`adi_visible: false`); corpus grading has no use for who the user's doctor is and the ADI's BAA posture should not have to cover it.

---

## 7. Grading (points at ADI_GRADING_DESIGN)

A relationship is one gradeable class, `relationship`, with a per-kind breakdown of progress counts — vetted, corrected, and deleted per kind, for the reviewer's own progress, never a score — because `belongs_to_panel` measures the extractor and `member_of_section` measures the Atom Pass and one merged count hides which regressed. Kinds with `emitted_by: null` progress the same way: there is nothing to vet until the reviewer authors one, so the kind sits at zero until then.

A verdict targets the entry id (`target: { entity: relationship, id }`). A reviewer-authored entry is `op: add` and counts as a discovery for recall. Withdrawal is `op: remove` on the id. Re-homing a pipeline entry is either a `corrected` verdict on `target` or reject-then-add; both stay legal, and the uniqueness rule (§ 1. The relationship entry) refuses an add while a live asserted entry of that kind exists on the source with `cardinality: one`. A verdict on a reviewer-authored entry targets the amendment id, never the entry id, so it cannot supersede the add in the fold (this hazard exists for discoveries today and is fixed in the same step). Authoring an entry the pipeline already emitted is refused (`relationship_already_in_core`); the console offers accept. The write route reads the core when a batch carries a relationship entry so endpoints can be verified; a bad endpoint in an append-only log is permanent.

Everything else: the fold rule is `archive/ADI_GRADING_DESIGN_v1.4_2026-12-28.md` § 4. Vetting, un-vetting and the fold (replaces v1.2 §6's buckets) (historical) (progress counts, never scores; scoring is truth-versus-candidate per `VENDOR_ABSTRACTION_DESIGN.md` § §4.1 amended (owner rulings; Fable spec pass)); the ops table is `archive/ADI_GRADING_DESIGN_v1.4_2026-12-28.md` § 2. Reviewer actions as log entries (replaces v1.2 §3's ops table) (historical), and "Accept N shown" is retired unbuilt (v1.3 `archive/ADI_GRADING_DESIGN_v1.3_2026-12-28.md` § 1. The reviewer's flow (replaces v1.2 §2) (historical)).

---

## 8. Derived layers on the phone

Three, all rebuildable, none a source of truth:

- **AtomEdge is DELETED, not projected (R3-5, ruled 2026-09-07 — this replaces v1.4's "becomes a display projection").** A per-atom copy of a relationship IS a field on one participant, which is exactly what RL-1 forbids, and persisting it in `.context.enc` beside the entry gave one fact two places to drift. `AtomEdge`, `EdgeKind`, `EdgeSource`, `ContextAtom.atomEdges` and `SegmentedFact.atomEdges` all go. What replaces them is a `RelationshipIndex` computed at build and held TRANSIENTLY on the layer — never persisted — which the four readers walk. `bestDate` takes its order from the registry's `priority` and breaks a tie by same-page proximity (`SourceRef` carries no line index, so proximity is char-offset order on the page: codex reading order, not visual line count, which is the known limit of the rule). Layer 1 carries no relationships. A kind the registry does not declare renders as text and is flagged, per RL-2.
- **The patient relationship index** unions every package's `relationships` array, each package's folded amendment log, and the patient store, and is what queries walk. It is rebuilt from those three sources, the same rule ContextStore lives under. It lives on the phone, which is what lets the anonymized AI query walk the graph locally and send tokens out.
- **The inference engine** (§ 4. Asserted and inferred) reads the index and writes inferred entries to the patient store. Its own design is a later doc; this doc fixes its inputs, outputs, and standing.

### 8.1 Phone-side shapes and their disposition (R1a)

The inventory found eleven relationship shapes on the phone beside AtomEdge. Each is dispositioned here so none survives as an undeclared parallel definition (RL-10).

| Shape today | What it encodes | Disposition | Sprint |
|---|---|---|---|
| `SegmentedFact.sectionId` | atom → section, scalar on the child | registered as `member_of_section`; field stays as the pipeline carrier until hard question 1 is ruled *2026-11-21 (ADI GR-573): a scalar holds one section; a fact whose words sit in several sections carries one `member_of_section` entry per section, and the scalar is the first. The phone reads neither shape yet (ROADMAP F-NEW-AEF, the phone build).* *2026-11-24 (code-read audit): the phone reads the scalar and stores the member_of_section entries, which nothing draws. Ruled to read the entries (ADI GR-580); not built.* *2026-11-24 (ADI GR-581): the phone's scalar is removed; the entries are the one home.* | R2, R3 |
| `DocumentSection.parentId` | section → section, scalar on the child | registered as `section_in_section`; field stays as carrier | R2 |
| `SectionRef` (`references[]` on the parent, open string kinds, zero consumers, no live emitter) | section → section typed references | retired, not absorbed (R2 ruling I-1): nothing emits it, nothing reads it; the phone type goes at R3 with no registered replacement | R3 |
| `TableCellRef` (composite key; what actually groups lab rows) | cell → row → table | stays as the containment carrier until sprint 10 registers `row_in_table` and `table_in_section`; the panel edge that duplicates it is judged for retirement at R2 (hard question 6) | sprint 10 |
| `FHIRSourcedFact.encounterId` (raw id string) | fact → encounter | becomes a `part_of_interaction` entry written by FHIR ingest; the string stays as provenance | R4 |
| `FHIRSourcedFact.pairedRecordId` + `bundleKey` | fact → record | record membership stays an index fact (below); the bundle key is a record identity, not a relationship | none |
| `PatientRecordIndex` | record ↔ patient | stays: an index, not a relationship; the patient is the root of the store | none |
| `CareGraphEdge` (16 kinds, confidence, inference provenance, own store) | condition-rooted care graph | absorbed (RL-10): kinds register, edges become inferred or asserted entries in the patient store, `.graph.enc` retires, traversal reads the index | R5 |
| `ProviderEntity.organizationIds / visitIds`, `OrgEntity.providerIds` | person ↔ org ↔ visit, id lists on the container | absorbed: `has_role`, `affiliated_with`, `part_of_interaction` entries; the lists retire | R5 |
| `RecordV2.providerName / facilityName / serviceDate / reportDate` | document → person, document → time, denormalized display strings | stay as display cache; a `has_role` or date entry is the truth once R5 lands, and the cache is rebuilt from it | R5 |
| `TreatmentTree` | condition-rooted subgraph with node annotations | rebuilt as a traversal over the index once the care graph is absorbed; its own persistence retires | R5 |

Two more findings the phone half must carry: the Worker's two edge kinds have zero consumers on the phone (lab grouping uses `TableCellRef`), and the phone's four consumed kinds are the four the Worker cannot produce; and `bestDate` answers the same question by two unrelated mechanisms depending on lineage (edge walk for documents, scalar for FHIR). R4 collapses that to one walk.

Longitudinal queries are walks over the index filtered on any entry field: kind, time (the date kinds), author, status, confidence. What the index does not give: meaning. "Hemoglobin over three years" is a match on the code carried by each atom (`kt_coding`, LOINC) across packages, then a walk to each atom's date. Relationships get from a value to its context; codes get from one document to the same thing in another. Both are needed; the registry does not replace coding.

---

## 9. FHIR mapping

Rulings: RL-8.

Each registry row carries `fhir: { element, direction }`. `same` means the FHIR reference sits on the source (dates on the Observation). `inverse` means FHIR lists members on the container (`hasMember`, `section.entry`), so export gathers every entry of that kind by target and writes the list on the target's resource; import walks the list and writes one entry per member. `flatten` means FHIR has no relationship at all (Address is an embedded datatype): export folds the parts into the anchor's datatype; import splits them back into atoms plus entries. `null` means no FHIR counterpart; the kind stays internal.

Export carries asserted entries only unless a kind's `consumer_policy` allows labeled inferred entries, and no FHIR profile has a slot for "inferred," so in practice inferred never exports. Relationships are the small part of a FHIR export; atom kinds already map one-to-one to resource types (../RecordHealth_App/docs/DATA_MODEL.md § 3.4 Field semantics across Layer 1), and payloads to `Observation.value`, `kt_coding` to `CodeableConcept`, sections to `Composition`, and people to `Patient` and `Practitioner` are each their own audit. This doc makes the relationship part a table lookup and nothing more.

---

## 10. Stable identity

Rulings: RL-7.

**What the R1b audit found.** Section ids are minted once per parse (`buildSectionsFromCodex`, one caller, `processParse`) and written to the parse-generation sections shard; assembly, repair, retry adoption, the phone's decode and rebuild, the ADI projection, and the archive all reuse that id. Repair selects failed sections by id and republishes the same array with new inventories. The only event that mints new section ids is a new parse, which also regroups lines (F-NEW-RH), so no scheme survives it. The real gaps were two: section verdicts and the ADI projection addressed sections by array position (ordinal) instead of the uuid that already existed, with no endpoint check in the write route; and table ids were wrong (parse-side embeds the phone's record id, a cross-package identity inside a package-scoped object; extract-side is a bare counter that recurs in every package).

**Ruling.** The persisted Worker uuid is the section id. Inside a package a target is `{ entity: section, id: <uuid> }`. Outside a package (patient store, FHIR export) the id travels with `package_id` beside it. The ADI projection keeps `(package_id, ordinal)` as its row key and carries the uuid as the addressable attribute. A re-parse is a new package with new sections; the prior package is retained and the join is a `continues` relationship. Tables: Worker-minted uuid at first assembly, same shard discipline, both prior id forms retire. Rows: `table_id:row_index`, unchanged. Cells: `table_cell_ref`, unchanged.

**Provenance.** The id is minted at the original capture and never regenerated; it lives inside the core, which is stored byte-exact and sealed by `core_hash` at every door. Its stability is a consequence of the core's immutability, not a promise the code keeps. The id is a label; proof is the bytes and the hash.

**Rejected.** Content-derived hash: reorders the minting pass to buy recomputability that no reader uses, and breaks in the same case the uuid does. `package_id:ordinal`: gives one thing two identities, and a position is lost the moment a reader filters or reorders.

**Ships in R2:** amendment-target derivation for sections changes from ordinal to id; table ids become uuids; `SCHEMA_VERSION` bump; the write route verifies a section or table endpoint against the core when a batch carries one; three stale comments (`result-schema.mjs` section declaration, `package-projection.mjs` projectSections, `PACKAGE_DESIGN.md` § 4. ADI storage: shape (b), a package row under the document row "minted per rebuild") corrected; `archive/ADI_GRADING_DESIGN_2026-12-28.md` § 3. Grading entries (historical)'s section line changes to id.

---

## 11. Drift discipline: what makes this canon

- One doc owns the model (this one). `PACKAGE_DESIGN.md` § 6. Gradeable units, `archive/ADI_GRADING_DESIGN_2026-12-28.md` § 3. Grading entries and `archive/ADI_GRADING_DESIGN_2026-12-28.md` § 5. The console surface (historical), `EVENTS_INTERACTIONS_DESIGN.md` § A.2 Event / Complaint, `../RecordHealth_App/docs/DATA_MODEL.md` § 3.3.1 AtomEdge — typed atom relationships and `../RecordHealth_App/docs/DATA_MODEL.md` § 7.13 Amendment log wire shape, `../recordhealth-api/docs/WORKER_ARCHITECTURE.md`, and `../RecordHealth_App/docs/DATABASE_LAYOUT.md` point here and restate nothing. A second definition of a relationship anywhere is a bug to file, not a convention to reconcile.
- The registry is the code's source and the doc's table. § 2. The registry's table is regenerated from the declaration at every sprint close (a script, not a hand edit), so the doc and the code cannot disagree.
- Every dependent is generated from or tested against the registry (§ 2. The registry discipline). "Be careful" is not a mechanism; a failing test is.
- Both CLAUDE.md files carry the § 5. Authors and the sacred rule rule and a pointer. No architecture payload in CLAUDE.md.
- New kinds are registry rows plus a version bump. A kind that needs code outside the registry, the emitter that produces it, and the UI that draws it is a design smell to explain in the rulings log before it ships.
- `data_atoms.atom_edges` is dropped in the relationship sprint's baseline; no projection row holds a relationship (GR-1: the log and the core are the homes). The three reviewer-create routes that wrote projection rows outside the log are deleted in the same sprint (ruled 2026-09-05).

---

## 12. Effect on the sprint series

Inserted before ADI console step 3 (PACKAGE_DESIGN.md § 9. Sprint series sprint 7 is paused at step 2, shipped `6800ede`):

| # | Repo | Ships | Close condition | Model |
|---|---|---|---|---|
| R1a | app | **DONE 2026-09-05.** Phone-side edge inventory, FHIR ingest included; findings folded into v1.1 (§ 8.1 Phone-side shapes and their disposition (R1a)) | Done | Opus 5 |
| R1b | api | **DONE 2026-09-05.** Identity audit; § 10. Stable identity ruled (persisted Worker uuid, option 3) | Done | Fable |
| R2 | api | **DONE 2026-09-06** (Fable spec pass + eight implement steps). Registry declaration, generator publishes `relationships` and its vocabularies, `SCHEMA_VERSION` 12 → 13, the top-level `relationships` array replaces `atom_edges` (extract-side entries persisted per generation so ids mint once; `member_of_section` and `section_in_section` built at assembly, extract atoms by line containment), table ids become uuids, the empty `section_inventory.edge_kinds` census replaced by `timing.relationships_by_kind`, census and misfire read the registry, amendment validator gains the `relationship` class with endpoint verification against the core and named refusals, scores gain `by_kind` and `authored_only`, write and scores routes read the core on demand, `normalizeAmendmentIds` extended, baseline_007 drops `data_atoms.atom_edges`, the three reviewer-create routes and the links DELETE deleted, dictionary `rh.edge.*` terms retired by the owner (dictionary v3) | **Close condition MET 2026-09-06.** Staging deploy `f337320e-5d28-409f-8918-534142559628`, production `bc7b9b34-bf3f-4a39-89dc-b45a714de78a`; `baseline_007_adi_relationships.sql` + `vocabulary_r2_retire_edge_terms` applied and ledgered on both ADI databases 2026-09-06, dictionary v3 both envs; live proof job `da4b0f54` / package `8d531df7` on staging, 192 served relationship entries (72 belongs_to_panel / 3 belongs_to_address / 109 member_of_section / 8 section_in_section), no `atom_edges` on the wire; `GET /v1/schema` served version 13; an authored `belongs_to_panel` add accepted, the cardinality case refused; all probes as expected, suite green | Opus 5 |
| R3 | api + app | **Step S (api) DONE 2026-09-07.** Registry gains `display_behavior` + `priority` (R3-3) and `display_behaviors` joins the published vocabularies; the three date kinds move to `home: package`, `authoring: ["walker"]`, `cardinality: many` (R3-1, ruling 42); `RELATIONSHIPS_SINCE` decoupled from `SCHEMA_VERSION`; the atom `producer` becomes a ROLE (`extract` / `narrative`) with `EXTRACT_CONFIG_VERSION` x2; the configuration tuple gains `inference_provider_by_pass`; `AMENDMENT_AUTHORS` gains `"walker"` and a relationship `add` is scored BY AUTHOR (a walker add never bumps `discoveries`); the extract adoption gate reports `adopted_from`; the version-constant convention's pins land (§ 15. Rulings log); `SCHEMA_VERSION` 13 → 14. **Steps 1–9 (app):** decode the `relationships` array, entry ids persisted never minted (RL-11); AtomEdge DELETED and the index transient (§ 8. Derived layers on the phone); the registry read and the display dispatch; walker date rows into the package log and `same_clinical_event` in the patient file (§ 3. Two homes, one shape); `SectionRef` retired; `bestDate` walks the index by registry priority then proximity | Ingest on staging renders panels and addresses grouped from the list, by BEHAVIOUR and naming no kind; wipe, rebuild, identical by entry id | Opus 5 |
| R4 | app | FHIR ingest writes relationship entries: `Observation.hasMember` → `belongs_to_panel`, `DiagnosticReport.result` → membership, `encounter` → `part_of_interaction`, `Composition.section.entry` → `member_of_section`; the scalar FHIR date branch in `bestDate` retires (RL-12) | A FHIR lab panel and a PDF lab panel of the same structure produce identical relationship entries by kind; one `bestDate` path | Opus 5 |
| R5 | app | Care graph absorbed (RL-10): 16 kinds registered, edges become entries, `.graph.enc` retires, traversal reads the index; provider and org id lists become `has_role`, `affiliated_with`, `part_of_interaction` entries; `TreatmentTree` rebuilt as a traversal; display caches on `RecordV2` rebuilt from entries | Care graph screens identical before and after on a real patient; no second edge type in code (grep-pinned) | Opus 5, Fable reviews the kind registration first |

Ordering: R1b then R2 in the api repo; R3, R4, R5 in the app repo in that order. `PACKAGE_DESIGN.md` § 9. Sprint series sprint 7 resumes at step 3 as soon as R2 ships (the console needs only the Worker side); R3 through R5 run beside the console steps and must land before sprint 9 (graded import folds reviewer relationship entries). Sprint 10's containment units are registry rows. The inference engine, person entities, and keystone wiring are their own designs and sprints after the package series; this doc fixes what they read and write.

---

## 13. Hard questions

1. **List size.** A 400-atom lab report produces about 400 `member_of_section` entries plus panel entries. The core grows by a few hundred KB. R14: watched via `package_size_bytes`, not ruled. If it matters, `member_of_section` for pipeline-emitted atoms could stay implicit in `section_id` and be materialized on the phone; the registry row would say `emitted_by: pipeline, carrier: field`. Not taken in v1 because one shape is the point.
2. **Inference by model.** A Bedrock-produced inference is not reproducible. § 4. Asserted and inferred's standing rule covers it; the inference engine's design must say which kinds are inferred by deterministic code and which by a model, and a model-inferred kind gets a higher `confirm_at`.
3. **Two reviewers, two authored entries for one triple.** The uniqueness rule refuses the second; the second reviewer sees the first's entry and judges it. Arbitration stays out of scope (GT.2 parked).
4. **Kinds the phone knows and the Worker does not.** Walker date kinds live in the registry with `emitted_by: walker`, so the Worker's census recognizes them without ever emitting them. The registry is the union, not the Worker's subset.
5. **Cardinality flips.** `belongs_to_panel` is `one` today. If a real document puts one result under two panels, the row flips to `many` with a version bump; consumers that assumed one target get a labeled second edge, not a broken decode.
6. **Two carriers for one fact.** Lab-row grouping on the phone uses `TableCellRef`; the Worker's `belongs_to_panel` edge says the same thing and nothing reads it. Under one shape both cannot stay as truth. R2 rules whether `belongs_to_panel` is the entry and the cell ref is presentation, or the reverse until sprint 10 registers `row_in_table`. The ADI grades panels either way; the console must read whichever is ruled.
7. **Absorbing the care graph is the largest phone change in this design.** Fourteen date lookups, three stores, a traversal API, and the treatment tree all move. It is ruled (RL-10) because a second edge model with its own confidence field is the exact inference shape § 4. Asserted and inferred defines, living where nothing else can read it. R5 gets its own audit prompt before implementation and Fable reviews the kind registration.

---

## 14. Not in this design

The inference engine's algorithms, thresholds, and model use. Person entity resolution beyond aliases. Keystone question wording and cadence (EVENTS_INTERACTIONS). Arbitration between reviewers. A full FHIR export design. Any UI.

---

## 15. Rulings log

- RL-1 through RL-9: ruled 2026-09-05 in chat, text above. RL-1 supersedes the 2026-09-05 link-authoring proposal's derived triple id (the triple is the fact's identity; the entry id is minted) and its "extend the two edge entities" fallback.
- RL-10 through RL-12: ruled 2026-09-05 in chat after the phone-side inventory (R1a). RL-10 chose absorb over derive for the care graph.
- v1.1 (2026-09-05): § 8.1 Phone-side shapes and their disposition (R1a) added; § 2. The registry gains `affiliated_with`, `section_references`, and the care-graph placeholder row; § 12. Effect on the sprint series resequenced to R1a, R1b, R2 through R5; hard questions 6 and 7 added.
- v1.3 (2026-09-05): R2 spec rulings folded. I-1 SectionRef sub-kinds NOT registered (scaffolding); I-3 `section_in_section` emitted at R2; I-4 extract atoms get pipeline `member_of_section` by line containment (owner flipped the spec's hand-authoring choice); I-8 `edge_kinds` census removed; I-9 dictionary terms retired by the owner after deploy; I-10 `proposed` marker published; I-11 four-entry fold confirmed; the entry shape declared once in the Worker schema with never-emitted members optional (owner ruling over the spec's split declaration). The remaining spec choices (references prefix moot, scores route reads the core on demand, atom PATCH waits for console step 3, adoption gated on shard presence, pre-R2 repair defaults to an empty extract list) accepted as taken.
- v1.2 (2026-09-05): § 10. Stable identity ruled after R1b (RL-7 rewritten; the "minted per rebuild" premise retracted); R2 scope gains the section-target derivation, table uuids, and the endpoint check.
- v1.5 (2026-09-07): R3's owner rulings R3-1..R3-11 and the 2026-09-07 audit's rulings 40/41/42 folded, and R3's server step shipped. R3-1 the walker writes in both homes, sorted by RL-3 (§ 3. Two homes, one shape, § 5. Authors and the sacred rule); R3-3 `display_behavior` + `priority`, six values including `none` (§ 2. The registry), and RL-2's consumer verb corrected from "refuses" to "flags and renders as text"; R3-4 `producer` is a ROLE; R3-5 AtomEdge deleted rather than projected (§ 8. Derived layers on the phone, replacing v1.4); rulings 40/41 the authored value is `relationship_authored`, not the entry (§ 1. The relationship entry); ruling 42 `cardinality: many` on the date kinds with read-time resolution; finding 2 the PACKAGE_DESIGN OR-2 citation in § 2. The registry deleted as a citation to text that does not exist, with the current-registry rule stated and F-NEW-SA filed unowned; finding 6 `PACKAGE_DESIGN.md` § 3. Amendments: one log, every author's "derived layers are never in the package" narrowed to INFERENCES. Point-in-time spec: `../RecordHealth_App/docs/archive/R3_RELATIONSHIPS_SPEC.md` (historical).
- **The version-constant convention (owner, 2026-09-07), verbatim:** *"No version constant a human has to remember to change. Every versioned artifact is either content-derived or guarded by a test that fails when its content changes without it."* Landed in `recordhealth-api` at R3 step S (`test/pipeline-config-pins.test.mjs`: one SHA-256 pin per versioned artifact, filed under the constant's value, failing in both directions) and recorded in both repos' CLAUDE.md. **This SUPERSEDES `VENDOR_ABSTRACTION_DESIGN.md` § 1.1 Vendor config carveout (owner-confirmed)'s "the bundle gets an explicit version constant (same convention as the existing prompt versions — not a derived hash)"** to the extent that a constant may stay explicit only under a guarding test. VENDOR_ABSTRACTION carries its own v1.2 update in F-NEW-RY's sprint; this entry is the pointer, and that doc is not edited here.
- 2026-11-21: `member_of_section` read from a fact's words and can be more than one section (ADI GR-573, owner ruling 2026-11-19), cardinality `many`; § 2. The registry's row and § 8. Derived layers on the phone's `SegmentedFact.sectionId` row annotated. Docs only.
- 2026-12-02: the table link kinds are ruled in ADI_GRADING_DESIGN as GR-583 and GR-584, part of the table view rulings GR-582 to GR-589 (column in table, header names column, row part in column, table continues table, header over several columns, section title row, table note or footer, summary row), ruled and not built. § 2. The registry's registry table is not edited by hand; it changes when the code does. Docs only.
- 2026-12-03: the table view rulings GR-590 to GR-596 in ADI_GRADING_DESIGN (the graded table is ground truth and its rules read our links, not the page reader's grid; this build is grading only; the owner's table screen), ruled and not built. The eight table link kinds of GR-583 and GR-584 stand; their build plan is that doc's `ADI_GRADING_DESIGN.md` § 10. Build order step 13, a proposal. § 2. The registry's registry table is not edited by hand; it changes when the code does. Docs only.
- Open: § 2. The registry per-kind `inferable`, `confirm_at`, `consumer_policy`, `adi_visible` values (rule with the inference engine design). Hard question 1 (`member_of_section` explicit or field-carried) and hard question 6 (panel edge versus cell ref), both ruled at R2's audit. *2026-12-03: the panel half of hard question 6 was closed by ADI GR-345 and GR-364 (the pipeline makes no panel link for a table heading; a lab row's panel is the table section it sits in).*
