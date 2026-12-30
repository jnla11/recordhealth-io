# Date Rules Design

Status: living
Last verified: 2026-12-30
Role: Owns the date rules: how a date is read from text, normalized and displayed, how the vendor's date is kept beside ours, where the one rule set lives, and what the date role requires.

Owns the date rules: how a date is read from text, what its normalized form is, how it is displayed, how the vendor's date is kept, raw and normalized, beside ours and nothing is overwritten, where the one rule set lives, and what the date role requires. `ADI_GRADING_DESIGN.md` § 7. The console surface points here for the date checks on the console and says nothing more about them; `../RecordHealth_App/docs/DATA_MODEL.md` § 4.7 DateRole and walker mapping and `../RecordHealth_App/docs/ARCHITECTURE.md` § 3.2 Layer 2 — ContextLayer in `RecordHealth_App/docs` point here by name for the reading and normalization of a date fact and keep the role list and the edge mapping. The reader, the display rule and the comparison are built: readDate, displayDate and compareDates live in recordhealth-api/src/grading-rules.mjs, the phone runs the same file through DateRulesRunner, and the phone's old date reader is deleted. Anything the owner did not rule is stated as open, never settled.

**A word on words.** A *date fact* is a fact of kind `dateAtom`. Its *text* is the words on the page the fact points at, or what a reviewer typed over them. Its *normalized date* is the machine form behind the text. The *vendor's date* is the value the extraction vendor returned for the same field, and the *vendor's normalized date* is that value run through the rule set. The *import-time normalized date* is our reading of the text when the import made the fact; the *reviewer's normalized date* is our reading of the text a reviewer corrected it to. *Needs attention* is the amber box of GR-83.

## 1. The rulings this rests on

Recorded in the owner's register in `ADI_GRADING_DESIGN.md`; listed here by number only.

- GR-84. One set of date rules, written once, used by the phone, the backend and the console. No side keeps its own copy.
- GR-85. The import keeps the vendor's normalized date (GR-92).
- GR-86. Never invent precision. A year, or a month and year, stays that precise everywhere; no day or time is filled in.
- GR-87. A date that arrived as text is shown exactly as written; a normalized date sits behind it; every programmatic use reads the normalized date, never the text.
- GR-88. A date the system produces itself displays in one consistent format everywhere.
- GR-89. The normalized date is the most precise machine form available, carrying only the precision the source has.
- GR-90. The normalized form is ISO 8601 with its partial forms; a date-time carries its offset; never padded.
- GR-91. The display format is the long US form, March 1, 2024; partials display as March 2024 or 2024; no ordinal suffix.
- GR-92. No comparison between the vendor's date and ours, and no amber box for a disagreement. The vendor's date is kept exactly as returned. Every date is normalized through the one rule set and both values are kept. The vendor's value, our normalized value and the reviewer-confirmed value differ as training and scoring signal; the confirmed date is ground truth and the vendor is scored against it. The reviewer sees the printed text with our normalized date beside it and confirms or fixes it; that is the check for ambiguous dates.
- GR-93. The vendor's date is kept exactly as returned and is also run through the one set of date rules, so every date value is in the same normalized form for scoring. The vendor's value as returned and the vendor's value normalized are both kept, beside our normalized date. A vendor value the rules cannot read has no normalized form and marks nothing.
- GR-94. Nothing is overwritten. The import-time normalized date stays. When a reviewer fixes a date's text, the reviewer's normalized date is added as a new value in the log; every prior value stays in it.
- GR-95. A date-time with no offset in the source keeps its time and carries no offset (§ 3. The normalized form).
- GR-96. The phone's date payload carries exactly the components the normalized date names, with an ordering over them; a partial is never given a day (§ 3. The normalized form). Record dates hold the normalized form (GR-337).
- GR-97. Numeric dates are read in US order, always, and a fact is not marked for the ambiguity alone; a first number above 12 reads day-first only when that makes a valid day, and the fact needs attention (§ 4. Reading text).
- GR-98. Two-digit years use one fixed window, 00 to 29 as 2000 to 2029 and 30 to 99 as 1930 to 1999 (§ 4. Reading text).
- GR-99. A date fact's text is read whole; a label inside the words makes it not a date, it needs attention, and the fix is to move the words (§ 4. Reading text).
- GR-100. The rule set is served unchanged to the console, and the phone runs the same rules file inside the app (GR-338); the date rules live in the one shared rule file (GR-127 in the grading design, GR-141, GR-146), not in a module of their own, and the grading design says how. For a printed date the phone uses the stored reading; it runs the rules file only for dates with no stored reading and for display (GR-339) (§ 5. Where the one rule set lives).
- GR-101. The display form does not follow the device locale (§ 7. Display).
- GR-102. A date-time displays as March 1, 2024, 2:30 PM, in the source's own offset, no offset shown, no seconds (§ 7. Display).
- GR-103. Apple Health dates keep `yyyy-MM-dd` where the text can reach the AI; what a person sees is the long US display form (§ 7. Display).
- GR-104. A date fact carries `date_normalized`, `date_vendor` and `date_vendor_normalized` on the core atom, written once and never rewritten, and the reviewer's normalized date is a value on the log entry (§ 8. The date on the wire).
- GR-105. The closed list of date roles gains `received`, and the import maps `received_date` to it (§ 9. The date role). With `signed` (GR-335) the list is ten.
- GR-106. The date work is a build step of its own, step 7a in `ADI_GRADING_DESIGN.md` § 10. Build order, after step 7 and before step 8 (§ 10. Open, and where this builds).
- GR-107. Storing `date_normalized`, `date_vendor` and `date_vendor_normalized` on the core atom does not break sacred rule 8, since none is used as the fact's text; the normalized date is a fixed-rule derivation of the printed text and the vendor's value is its graded answer (§ 8. The date on the wire, § 11. Conflicts opened for the owner).
- GR-334. Every printed date keeps its own atom. Duplicate removal never merges two dates printed at different places; the same date text printed elsewhere is its own atom.
- GR-335. The closed list of date roles gains `signed`, the day a document or result was signed. Settles ROADMAP F-NEW-YX (§ 9. The date role).
- GR-336. Every date the phone reads goes through the one set of date rules (GR-84); the phone's own date reader retires; a date that does not read shows its printed text with a note; Apple Health never fills in the current date (§ 10. Open, and where this builds).
- GR-337. A record's service date and report date hold the same normalized form as every date, partials included; a month-and-year record shows as "March 2024" and a query treats it as a span (§ 10. Open, and where this builds).
- GR-338. The phone runs the same date rules file, the one shared rule file, inside the app; the reader, the normalized form and the display all come from it, with no Swift copy. Supersedes GR-100's phone clause (§ 5. Where the one rule set lives Option A).
- GR-339. For a date printed in a document, the phone uses the reading stored at import (and any reviewer reading in the log) and never redoes it; it runs the rules file only for dates with no stored reading and for display; every date is stored in the one normalized form (§ 3. The normalized form).
- GR-426. The dictionary text of the two new date roles: received, "The day the lab or office received the specimen or document."; signed, "The day a document or result was signed."
- GR-427. Every date the lab extractor returns is stored on the atom of its matching printed date, with its role. No extractor date is ever dropped, including two dates with the same value.
- GR-428. signed goes last on a lab result's date ladder: collected, then visit or service, then report, then signed, then the record's own date.
- GR-429. The date reader also reads 12-hour times (2:30 PM), a comma between date and time, one-digit ISO months and days (2024/3/1), 2024/03, 03-2024, two-digit years in month-name forms (March 1, 24), offsets written -0800 or -08, and Sept.
- GR-430. Every printing of a date gets its own atom. Nothing folds a printing into another atom or deletes a date atom because its text matches another. The Atom Pass emits every printing.
- GR-431. Each lab extractor date is stored on the atom of its matching printed date, with its role. One atom may hold several extractor dates. Amends GR-104: date_vendor and date_vendor_normalized hold every extractor date for that atom, each with its role.
- GR-432. When no atom exists at the matching printing, the extractor date becomes the atom there. When it matches no printing, it is kept with no position and needs attention.
- GR-433. An atom made from extractor dates alone takes the role that comes first on the ladder (collection, service, report, signed); every extractor date stays on it with its role.
- GR-434. Two date reasons for needs attention: "Not a date" (the text does not read as a date) and "Read day-first" (the date reads only day-first).
- GR-435. Every reviewer action that changes a date fact's text or makes a fact a date logs that fact's reading: a text correction, moving the fact onto other words, creating a date fact, and changing a fact's kind to date. Nothing is overwritten.
- GR-436. The phone's date links (each lab result to its dates) are built with the phone date work, following RELATIONSHIP_DESIGN, landing whole.
- GR-437. The date reader reads fractional seconds (2024-03-15T10:00:00.000Z) and keeps the time to the second; the fraction is dropped.
- GR-438. Phone wording: a date that does not read shows its printed text with "Couldn't read this date"; an age from a partial birth date that cannot be exact shows both possible ages, e.g. "39 or 40" (GR-439).
- GR-439. The phone app ships with a copy of the shared rules file, copied from the server code at every app build and never edited by hand; the build stops with an error if the file is missing. The rules file carries a version number. The phone uses the highest version it holds and downloads the server's copy only when the server's version is higher. 'Date format not loaded yet' is removed as a state (supersedes that clause of GR-438). Stored text (a record title, a care graph label) never holds a screen note; a date that cannot be shown is left out and the failure is logged.
- GR-440. The date reader also reads a US time zone word after a time (EST, EDT, CST, CDT, MST, MDT, PST, PDT, AKST, AKDT, HST, and UTC or GMT), stored as that zone's offset with the time kept as printed, never converted; 'at' between a date and a time; and a date with brackets or parentheses around it or glued to it from the scan. A date with no year stays unread.
- GR-441. Printed forms of the same birth date (3/15/1980, March 15, 1980) merge into one profile suggestion, shown in the standard display form. Patient filing is unchanged.

Behind them: GR-69 (checks live on screen, the normalized value shown beside the original), GR-73 and GR-82 (an emptied detail saves and the fact needs attention; the date role is required of the pipeline), GR-74 and GR-80 (the backend refuses only what the console cannot make, and otherwise marks the same state the screen shows), GR-75 and GR-76 (the lock refuses while any fact needs attention; amber is the catch-all), GR-83 (the amber box).

## 2. What exists today (the date audit)

Rulings: GR-77.

The later audit record is `ADI_GRADING_DESIGN.md` § 10. Build order step 7a.

Read from the code to describe it, not to design around it. Named by file, never by line.

**The import discards the vendor's date.** `recordhealth-api/src/llama-extract-adapter.mjs` reads the vendor's four date fields in one loop. The vendor returns each as an ISO day (`1977-01-16`). The loop generates surface forms for that day (`01/16/1977`, `January 16, 1977`, and the rest), finds the first that resolves to a line in the parsed page, and writes that surface form as the fact's `source_text`; the ISO value itself is not written to the fact. When no surface form resolves, the ISO value is tried as the text, and the fact reaches the validator unlocated, the honest outcome the file's own comment names. Either way the vendor's reading is gone once the fact is built: `source_text` is later re-derived as the parser's words at the pointer (`src/result-schema.mjs`, the `source_text` derivation), and no field on the wire holds a normalized date. `result-schema.mjs` declares none.

**The import produces four of the eight roles.** The same loop maps `collection_date` to `collection`, `report_date` to `report`, `service_date` to `service`, and `received_date` to `narrativeReference`. The last is a misuse by `../RecordHealth_App/docs/DATA_MODEL.md` § 4.7 DateRole and walker mapping's own definition, which reserves `narrativeReference` for prose mentions. The Atom Pass prompt (`src/pipeline-shared.mjs`) offers all eight roles on narrative dates, and duplicate removal never merges dates printed at different places (GR-334). The eight roles are a closed list in `src/ingest-vocab.mjs` (`DATE_ROLES`), published through the dictionary; the file notes "no server enforcement, prompt prose only".

**The phone has no date reader of its own.** Every phone date goes through the one rule set (GR-336, GR-338). Apple Health dates go through `Data/Import/FHIRDateText.swift`: internet date-time or `yyyy-MM-dd`, printed as `yyyy-MM-dd` wherever the text can reach the AI, year-only exempt from minting, year-month printed as written (`../RecordHealth_App/docs/ARCHITECTURE.md` § 3.4.4 Apple Health import: positional PHI).

**The backend checks nothing about a date.** The write route (`src/package-amendments.mjs`) checks that `date_role` is carried by the fact's kind (GR-33) and that a corrected role is a live term of the dictionary's closed list; it reads the date's text as any other text. Nothing checks that a date fact's text is a date, nothing normalizes it, nothing compares it with anything, and an empty role on a correction is whatever the value check makes of an empty string, unaudited (§ 9. The date role item 28 of the grading design puts that in the item 23 audit). The receive route validates the package boundary and records PHI findings; it looks at no date.

**The console checks nothing about a date.** `adi-console/app.js` renders `date_role` as a dropdown from the published declaration and the fact's text as text. No format check, no normalized value beside the original, no amber.

**The token reads the text.** A PHI date's token is an HMAC over the PHI type and the trimmed text (`src/result-schema.mjs`, the token derivation). The normalized date and the display form play no part in it, and must not: changing either must not move a token. A reviewer's text correction moves the token by the shipped rule (PACKAGE_DESIGN OR-18 i).

**Display today.** The phone formats dates in some sixty places with its own formatters; the console shows a date fact's text as written and formats no date of its own.

## 3. The normalized form

Rulings: GR-90.

The normalized date is a string in one of these shapes, and its length is its precision:

- `2024`
- `2024-03`
- `2024-03-01`
- `2024-03-01T14:30` or `2024-03-01T14:30:00`, a local time with no offset (GR-95)
- `2024-03-01T14:30:00-08:00`, an instant with its offset

Nothing is padded. A text that names a month and a year produces `2024-03` and nothing longer, anywhere, on any side. A text that names a day and no time produces `2024-03-01` and never a time. A time is kept only when the source states one.

**A date-time with no offset in the source (GR-95).** A printed "03/01/2024 14:30" says nothing about its zone. The normalized form keeps the time and carries no offset (`2024-03-01T14:30`), which ISO 8601 allows as a local time. Programmatic use treats it as the wall time at the place the document came from; a comparison or sort against an offset-bearing instant is done at day precision. The time is never filled in with UTC or the device's zone, which invents an offset the source does not have (GR-86), and never dropped, which discards precision the source has (GR-89).

**The phone's value type (GR-96).** A Swift `Date` cannot hold a partial date without inventing the rest, so the phone's `.dateAtom(role:date:)` payload takes a value that carries exactly the components the normalized string names (year, optional month, optional day, optional time, optional offset), with an ordering over it. Sorting: lexical order of the normalized string sorts dates of one shape correctly, and a partial sorts before every fuller form of the same span (`2024` before `2024-03` before `2024-03-01`); across shapes the comparison is at the coarser precision, and an instant with an offset is compared as a day in its own offset. A longitudinal view places a partial at the start of its span and draws it as a span, never as a day. Matching (the walker's date edges) compares at the coarser precision as well; duplicate removal never merges dates printed at different places (GR-334). The record-level `serviceDate` and `reportDate` on `RecordV2` hold the normalized form (GR-337).

## 4. Reading text

Rulings: GR-87.

A date fact's text is read whole: trimmed, ordinals stripped, month names read in any case, and the whole must be one date or one date-time. The reader recognizes:

- Numeric US order: `3/1/2024`, `03/01/2024`, `03-01-2024`, `03/01/24`, `3-1-24`
- ISO: `2024-03-01`, `2024-03`, `2024`, `2024/03/01`
- Month-name forms: `March 1, 2024`, `Mar 1, 2024`, `Mar. 1, 2024`, `1 March 2024`, `01-Mar-2024`, `March 1st, 2024`
- Month and year: `March 2024`, `Mar 2024`, `03/2024`
- Dotted: `01.03.2024` (GR-97 says how it is read)
- Date-time: any of the day forms followed by a time, with or without seconds, with or without an offset or a `Z`

The exact list is the rule set's, not this document's, and it is published with the rule set so the console, the backend and the phone read the same one (§ 5. Where the one rule set lives). This document says what family it covers and how the hard cases go.

**Ambiguous numeric dates (GR-97).** `03/04/2024` is March 4 in US order and April 3 in day-first order. The rule set reads slash and dash numeric dates in US order, always, and does not mark a fact amber for the ambiguity alone; the check for the cases that matter is the reviewer's: the printed text is shown with our normalized date beside it, and the reviewer confirms or fixes it (GR-92, § 6. The vendor's date and ours). A numeric date whose first number exceeds 12 is read day-first only when that makes a valid day, and the fact needs attention, since the document has told us its order is not the one we assume. The dotted form reads the same way. Day-first is never read when both readings are valid days, which guesses, and no ambiguous text is refused, which would mark most US lab headers.

**Two-digit years (GR-98).** A fixed window stated once in the rule set, 00 to 29 read as 2000 to 2029 and 30 to 99 as 1930 to 1999, the window the phone applies today, chosen so a birth year in the 1930s and a service date in the 2020s both read. The date-of-birth rule that flips a future year back a century (`DOBNormalizer`) stays a rule of that one field, downstream of the rule set, not part of it. There is no sliding window relative to today, which makes the same text normalize differently in different years and breaks the fixture.

**A text that cannot be read.** The fact keeps its text, has no normalized date, and needs attention (GR-76, GR-83). Nothing is substituted, nothing falls back to plain text quietly, and the lock refuses while it stands (GR-75). This holds on import, on the reviewer's save of a typed text, and on the phone. The reviewer's way out is to fix the text, move the fact's words, change its kind, or delete it. The screen shows the reader's result as the reviewer types: the normalized date beside the text when it reads, and "not a date" when it does not (GR-69).

**A label inside the fact's words (GR-99).** A fact whose words are "Collected: 03/15/2024" is not a date under the whole-text rule. It needs attention like any unreadable text, and the fix is to move the fact's words (GR-53), because the fact's position is ground truth and a reader that hunts inside the text would make the position lie. There is no lenient reader that finds the date inside the text, which hides a position defect.

**Out of scope.** The reader is applied to date facts (kind `dateAtom`) and to any other field the schema declares as a date. A date-shaped text on a fact of another kind is not read and is not marked.

## 5. Where the one rule set lives

The rule set is: the reader of § 4. Reading text, the normalized form of § 3. The normalized form with its ordering, the display of § 7. Display, and the fixture that pins them. Three consumers need it: the backend at import and at the write route, the console live as the reviewer types (GR-69), and the phone.

**Option A. One JavaScript module, and the phone runs it through JavaScriptCore.** One JavaScript module is the rule set (it is not a file of its own; the date rules live in the one shared rule file, GR-127 and GR-141 in the grading design); the backend imports it, the console is served the same file (the console already runs as modules from the same repo), and the phone evaluates it in a JavaScriptCore context at Layer 2 rebuild and wherever it formats a date. Cost: a JavaScript runtime on the phone's rebuild path, a bridge to marshal strings both ways, one more thing to start up and to debug on device, and the phone's build no longer stands alone. Truest to the ruling: there is one file. Option A is the choice (GR-338), with the phone reading stored readings for document dates (GR-339); the cost is accepted.

**Option B. A declarative rule table plus a small interpreter per language.** The formats, the two-digit window, the display forms and the comparison rule are data, in one JSON file shipped with the schema; Swift and JavaScript each hold an interpreter of that table, and the fixture pins the two interpreters equal. Cost: two interpreters are two hand-kept copies of the part that is hardest to get right (the matching), and the table's expressiveness decides the whole design. Drift is confined to interpreter bugs, which the fixture catches. Not chosen; the choice is Option A (GR-338), with the phone reading stored readings for document dates (GR-339).

**Option C. Two implementations pinned equal by one shared fixture.** Swift and JavaScript each implement the rules; `test/harness/fixtures/date-rules.json` holds the vectors (text in, normalized form or "unreadable" out, display form out, ordering verdicts), and both suites run it. This is the repo's existing pattern for the fold and for the package hash. Cost: it is exactly two hand-kept copies, which GR-84 rules out, unless the fixture is read as the rule set and the two implementations as its executors. Not chosen; the choice is Option A (GR-338), with the phone reading stored readings for document dates (GR-339).

**Option D. The backend computes, the phone reads.** The normalized date is a field on the core atom, written by the backend from the text at import and rewritten by the write route whenever the text is corrected. The console runs the same module the backend runs. The phone never reads a date fact's text: Layer 2 reads the stored normalized date. Cost: the phone still formats the normalized form for display (§ 7. Display), a small piece of Swift; and the phone's own dates (profile date of birth, Apple Health, record dates) are outside the rule set until the owner brings them in. The phone's rebuild loses a parse and gains nothing to keep in sync for facts. Not chosen as written; the choice is Option A (GR-338), with the phone reading stored readings for document dates (GR-339). Its stored-field read survives for document dates only.

**The choice is Option A (GR-338).** The phone runs the shared rules file and keeps no Swift display or reader, and the phone's own dates (profile date of birth, Apple Health, record dates, chat digests) are inside the rule set (GR-336). The rule set is used by the backend and served unchanged to the console (GR-100); it lives in the one shared rule file in `recordhealth-api` (GR-127, GR-141 in the grading design), not in a module of its own. The normalized date and the vendor's date are fields on the core atom (§ 8. The date on the wire).

How the rules reach the console: the one shared rule file is served by the Worker it talks to, `ADI_GRADING_DESIGN.md` GR-123 and GR-141. The phone also runs the same file inside the app (GR-338).

## 6. The vendor's date and ours

Rulings: GR-85.

There is no comparison between the vendor's date and ours, and no amber box for a disagreement (GR-92).

**What the import keeps.** The vendor's value goes on the fact as its own field (GR-104 names it), exactly as the vendor returned it, alongside the text the pointer resolves to. Nothing is discarded, and nothing reads it to decide anything about the fact: not the fact's state, not its normalized date, not the lock.

**What is normalized.** Every date fact goes through the one rule set (GR-84), whether the vendor extracted it, the AI extracted it or a reviewer typed it. The normalized date is the rule set's reading of the fact's text, as § 3. The normalized form and § 4. Reading text say. The vendor's value is run through the same rules (GR-93): the vendor usually returns an ISO day, but whatever it returns is read by the reader of § 4. Reading text and written in the form of § 3. The normalized form, so the vendor's date and ours can be scored against each other in one form. A vendor value the rules cannot read has no normalized form; that marks nothing and is not a comparison (GR-92). So each date fact holds the vendor's value as returned, where the vendor gave one, the vendor's value normalized, and our normalized value.

**Nothing is overwritten (GR-94).** The import-time normalized date stays on the fact as the import made it. A reviewer's text correction does not change it; the reviewer's normalized date is added as a new value in the log (§ 8. The date on the wire), and every prior value stays there. The date the fact is read at, its current normalized date, is the newest value in the log over the import-time one, the same way every other reviewed field is read.

**The signal.** Four values can differ on one date: the vendor's value as returned, the vendor's value normalized, our import-time normalized date, and the reviewer's normalized date. All but the first are in the one normalized form, so they are compared as they stand. The reviewer-confirmed date is ground truth, and the vendor is scored against it. The confirmed date is the reviewer's normalized date when the reviewer corrected the text, and our import-time normalized date when the reviewer vetted the fact unchanged. The differences between them are training and scoring signal, and because nothing is overwritten none of them is lost.

**The check for an ambiguous date.** The reviewer sees the printed text with our normalized date beside it (GR-69, § 7. Display) and confirms or fixes it. That is the whole check. A text that cannot be read at all still needs attention (§ 4. Reading text); a date that reads is not marked for its ambiguity alone (GR-97), and the reviewer's confirmation is what settles it. The reviewer confirms by vetting the fact (GR-28) or fixes it by correcting the text (§ 8. The date on the wire adds the reviewer's normalized date to the log and leaves the import-time one as it was).

**Dedup.** Duplicate removal (`src/ingest-dedup.mjs`) never merges dates printed at different places; the same date text printed elsewhere is its own atom (GR-334). It has nothing to do with the vendor's value.

## 7. Display

Rulings: GR-91.

A date that arrived as text is shown as its text, exactly as written, wherever the fact is shown: the console's list row and panel, the phone's tap-to-source, any view that shows the fact itself. The normalized date is shown beside it where the reviewer is checking it (GR-69) and is what every derived view sorts and plots by (GR-87).

A date the system produces itself (a record's date on the dashboard, an axis label, a header, a date resolved through an edge and shown on a lab result) displays in one format, from the normalized form:

- `2024-03-01` displays as March 1, 2024
- `2024-03` displays as March 2024
- `2024` displays as 2024
- No ordinal suffix, no leading zero, the month spelled out

A partial record date displays as "March 2024", and a query marks it approximate when its span only overlaps the range (GR-337).

**The device's locale outside the US (GR-101).** The display form does not follow the device locale; it is March 1, 2024 on every device and on the console. A printed date shows as printed anyway, so the locale question only touches system-produced dates, and one fixed form is what GR-88 asks for. The platform's long style is not used, which gives "1 March 2024" on a UK device and would make the phone and the console disagree. To revisit if the product ships outside the US.

**A date-time (GR-102).** It displays as March 1, 2024, 2:30 PM, the time in the source's own offset when it has one and as the local time it states when it has none; the offset is not shown. Seconds are not shown. It is never converted to the device's zone, which shows a lab drawn at 2:30 PM as an evening draw to a traveler.

**Apple Health.** `FHIRDateText` prints an Apple Health date as `yyyy-MM-dd` wherever the text can reach the AI, so the minted text and the vault entry match (`../RecordHealth_App/docs/ARCHITECTURE.md` § 3.4.4 Apple Health import: positional PHI). That is the AI-facing form and it stays. GR-103: what a person sees for the same date (a Health record's header, title and body on screen) is the display form above; the two surfaces are different and the vault matches the AI-facing one. This overrides the file's own comment that every place a Health record prints a date goes through it; the comment changes when this builds. Reading the date goes through the one rule set and the current date is never filled in (GR-336).

## 8. The date on the wire

**Three fields on the core atom, and one value in the log entry (GR-104).** For a date printed in a document the phone reads these stored fields and the log and never redoes the reading; the stored form is the one normalized form of § 3. The normalized form (GR-339). A date fact carries three fields, written once at import and never rewritten, published in the schema:

- `date_normalized`: our import-time reading of the text through the rule set (nullable when unreadable).
- `date_vendor`: the vendor's value exactly as returned (nullable when the vendor gave none).
- `date_vendor_normalized`: the vendor's value run through the rule set (nullable when there is no vendor value or the rules cannot read it).

`date_vendor` and `date_vendor_normalized` hold every extractor date for the atom, each with its role (GR-431, GR-104).

All three are declared in `src/result-schema.mjs` on the atom shapes and bump `SCHEMA_VERSION`; the phone's drift beacon sees the bump. None is a field the console edits, and none is corrected on its own (GR-94). When a reviewer corrects a date fact's text, the write route runs the corrected text through the rule set and records the result as a value on the log entry that carries the text correction (named `date_normalized`, null when the corrected text is unreadable, in which case the fact needs attention as § 4. Reading text says). The core atom's `date_normalized` is not touched, and every earlier log entry stays. A fact's current normalized date is read as the newest log entry's value over the core atom's, the same read as every reviewed field. The rebuild at lock reads that value; it does not overwrite the import-time one. When the rule set itself changes and a stored value would read differently, the new reading is another new value in the log, never a rewrite.

**Why this does not break sacred rule 8.** `../RecordHealth_App/docs/ARCHITECTURE.md` § 3.2 Layer 2 — ContextLayer and `../RecordHealth_App/docs/DATA_MODEL.md` § 3.3 Layer 2 — ContextAtom (read surface) say a storage atom never holds an AI-restated value. `date_normalized` and `date_vendor_normalized` are deterministic functions of a text and a vendor value, regenerable from them, and no AI wrote them; that is the same standing as `source_text`, which is the parser's words at the pointer. `date_vendor` is an AI's value, and it is kept as evidence and as scoring signal (GR-92, GR-93), not as a value any consumer reads for the date. The owner confirmed that reading 2026-09-26 (GR-107, § 11. Conflicts opened for the owner): none of the three is used as the fact's text, the normalized date is a fixed-rule derivation of the printed text, and the vendor's value is its graded answer.

**The token.** None of the fields, and no log entry's normalized value, enters the token. The token is over the trimmed text, as today.

**The amber state's carrier.** How "needs attention" is stored and served is `ADI_GRADING_DESIGN.md` § 10. Build order step 7's build; the date states of § 9. The date role ride whatever that step builds.

## 9. The date role

The role is required of the pipeline's output (GR-82). The Atom Pass emits it on every date it emits; the import's four mappings stand as the roles they name, except `received_date` (GR-105). A date fact that arrives with no role, from either path, needs attention at import; the receive marks it, the console shows it amber, and the lock refuses it (GR-75, GR-76). A reviewer who empties the role is not refused; the fact needs attention (GR-82). A reviewer's role must be a live term of the closed list; the console's dropdown cannot produce anything else, so the backend's refusal of an off-list role stands under GR-74.

**The phone's silent default retires.** `ContextLayerBuilder` today reads a missing role as `report` with a print. Under GR-84 and GR-76 that is a second rule set and a silent fallback both. A date fact with no role produces no date edge and is not read as a report date; it stays a fact that needs attention, and the phone's build summary names it as it names an inert custom-kind fact. Nothing is substituted.

**`received_date` (GR-105).** The import mapped it to `narrativeReference`, which `../RecordHealth_App/docs/DATA_MODEL.md` § 4.7 DateRole and walker mapping reserves for prose mentions. The closed list gains `received` (the day a specimen or document was received), walker-ignored like `study`, `admission` and `discharge`, and the import maps `received_date` to it. The role is not left off, which would mark a fact amber on most lab documents, and the field is not dropped, which discards a real date. This changes the list in `../RecordHealth_App/docs/DATA_MODEL.md` § 4.7 DateRole and walker mapping and `src/ingest-vocab.mjs` when it builds. With `signed` (GR-335) the list is ten.

**A signing date (`F-NEW-YX`).** The closed list holds `signed`, the day a document or result was signed (GR-335), alongside `received`.

## 10. Open, and where this builds

- **Placement (GR-106).** The build order of `ADI_GRADING_DESIGN.md` § 10. Build order (GR-64) had no date step. The date work is one step of its own, step 7a, after step 7 (the amber box has to exist before a date can need attention) and before step 8, shipping whole (GR-41): the date rules, in the one shared rule file (GR-141, GR-146), and their fixture, the three wire fields with the schema bump, the import keeping the vendor's date raw and normalized, the write route adding the reviewer's normalized date to the log on a text correction and leaving the import-time one as it was, the console's live check with the normalized value beside the text, the role required on import, and the phone reading stored readings for document dates and running the rules file only for dates with no stored reading and for display (GR-338, GR-339), with its default retired (GR-336). Steps 8 through 12 keep their numbers.
- **The phone's other dates (GR-336).** Every date the phone reads goes through the one set of date rules; the phone has no date reader of its own (`DateParser` retires, GR-338); a date that does not read shows its printed text with a note; Apple Health never fills in the current date.
- **Record dates (GR-337).** `RecordV2.serviceDate` and `reportDate` hold the same normalized form as every date (§ 3. The normalized form), partials included; a month-and-year record shows as "March 2024", sorts by its normalized form, and a query treats it as a span.
- **Keeping the three values apart (GR-94, GR-93).** Nothing is overwritten. Our import-time normalized date stays on the fact; a reviewer's fix adds the reviewer's normalized date as a new value in the log; the vendor's value is kept raw and normalized. § 6. The vendor's date and ours and § 8. The date on the wire (GR-104) say how.
- **The eight roles' walker mapping** stays `../RecordHealth_App/docs/DATA_MODEL.md` § 4.7 DateRole and walker mapping's and is not changed here. `signed` (GR-335) goes last on the ladder, after report (GR-428).
- **The fixture** is the contract between the date rules and the phone's display formatter, and between today's reader and any later one: every format of § 4. Reading text, every partial, every ambiguous case of GR-97, every unreadable case, and every display case of § 7. Display.

## 11. Conflicts opened for the owner

- **`../RecordHealth_App/docs/ARCHITECTURE.md` § 3.2 Layer 2 — ContextLayer, `../RecordHealth_App/docs/DATA_MODEL.md` § 3.3 Layer 2 — ContextAtom (read surface), sacred rule 8** against § 8. The date on the wire (GR-107): storing the three fields on the core atom does not break sacred rule 8, since none is used as the fact's text; the normalized date is a fixed-rule derivation of the printed text and the vendor's value is its graded answer. § 8. The date on the wire stands as written.
- **`../RecordHealth_App/docs/ARCHITECTURE.md` § 3.2 Layer 2 — ContextLayer** says the walker parses each date fact's text at Layer 2 through `DateAtomParser`. For a date printed in a document the phone uses the stored reading and does not parse its text; it runs the one rules file only for dates with no stored reading and for display, and no Swift reader remains (GR-336, GR-338, GR-339). The section's description of emission changes when this builds. Ruled 2026-09-26.
- **`../RecordHealth_App/docs/ARCHITECTURE.md` § 3.2 Layer 2 — ContextLayer** and the phone's `.dateAtom(role:date:)` payload hold a Swift `Date`, an instant, which cannot carry a partial without inventing the rest. GR-86 requires GR-96's value type. Ruled 2026-09-26; the section changes when this builds.
- **`../RecordHealth_App/docs/ARCHITECTURE.md` § 3.4.4 Apple Health import: positional PHI and `FHIRDateText`** print an Apple Health date as `yyyy-MM-dd` everywhere a Health record prints a date. GR-88 and GR-91 require the long US form for what a person sees. GR-103 splits the AI-facing form from the display form. Ruled 2026-09-26; the file's comment changes when this builds. Reading the date goes through the one rule set and the current date is never filled in (GR-336).
- **`../RecordHealth_App/docs/DATA_MODEL.md` § 4.7 DateRole and walker mapping's role list** against GR-105: a ninth role, `received`. Ruled 2026-09-26; the list changes when this builds. With `signed` (GR-335) the list is ten.
- **GR-46 and GR-33** (the console holds no list of its own, structure declared by the server): the console running the served rule module is not a list of its own, and the date format list is not per-kind structure; recorded so the two readings are not confused.
- **Where the rule set lives (GR-141, GR-146).** The date rules are in the one shared rule file of GR-127, not in a module of their own (GR-100, § 5. Where the one rule set lives, § 10. Open, and where this builds). The rules file is served to the console and the phone also runs the same file (GR-338). No conflict remains.
- **GR-71 as originally written** (refuse out loud on any input a check depends on) would refuse an unreadable date; GR-79 and GR-80 already superseded that to needs attention, and § 4. Reading text follows them. No conflict remains; recorded because the older text still reads as a refusal.
- **GR-77** is done by § 2. What exists today (the date audit); § 9. The date role item 30 of the grading design closes against GR-84 through GR-91; GR-92 corrects GR-85; GR-93 and GR-94 extend GR-92 and close § 10. Open, and where this builds's "Keeping the three values apart"; GR-95 through GR-106 are the owner's approval of every remaining proposal of this document as written, 2026-09-26, and the document holds no proposal now; GR-107 closes the sacred rule 8 conflict above, and this section holds no open conflict. GR-334 to GR-339 are the dates design session's rulings, recorded in the grading design. GR-437 extends § 4. Reading text's time reading to fractional seconds. GR-438 sets the phone wording for an unread date and for an age from a partial birth date (§ 7. Display). GR-439 rules the phone's shipped rules file with a version number (§ 1. The rulings this rests on, § 5. Where the one rule set lives).
