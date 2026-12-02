# Review notes: vocabulary fixes on `development` (2026-12-02)

> **Delete this file once the maintainer has reviewed the changes** and applied them to the
> master spreadsheets on SharePoint. It is a temporary hand-over note, not documentation.

Both spreadsheets in this repository (branch `development`) were changed, and both TTL files were
regenerated from them. The result can be checked on the development server:
https://dev-voc.actris.nilu.no/skosmos/

Contents:

1. [ACTRIS vocabulary](#1-actris-vocabulary-actris_vocabularyxlsx) (`ACTRIS_vocabulary.xlsx` / `.ttl`)
2. [ACTRIS controlled lists](#2-actris-controlled-lists-actris_controlled_listsxlsx) (`ACTRIS_controlled_lists.xlsx` / `.ttl`)
3. [Applies to both](#3-applies-to-both)

---

## 1. ACTRIS vocabulary (`ACTRIS_vocabulary.xlsx`)

### Sheet `controlled-terminology`

| Cell(s) | Before | After | Why |
|---|---|---|---|
| B1, C2 | `https://vocabulary.actris.nilu.no/actris_vocab/` | `https://dev-voc.actris.nilu.no/actris_vocab/` | Development base URL (**dev file only** — keep `vocabulary.actris.nilu.no` in the prod file) |
| C3 | `https://vocabulary.actris.nilu.no/actris_controlled_lists/` | `https://dev-voc.actris.nilu.no/actris_controlled_lists/` | As above |
| P39 (header) | `owl:deprecated` | `owl:deprecated^^xsd:boolean` | The 79 deprecations were written as the text `"true"@en`. Skosmos only counts a boolean, so the vocabulary statistics showed 0 deprecated concepts |
| C39 (header) | `skos:altLabel(separator=";")` | `skos:altLabel@en(separator=";")` | Alternative labels get `@en` even if the converter's default language is not set |
| H4435–H4440 | entries separated by `,` | entries separated by `;` | The `skos:related` column uses `;` as separator; each list became one broken link. Now 24 working links for the six data centre units |
| F4846 | `cas:100-41-4; cas:108-38-3; cas:95-47-6; cas:106-42-3` | `cas:100-41-4, cas:108-38-3, cas:95-47-6, cas:106-42-3` | The `skos:exactMatch` column uses `,`; one broken CAS link became four |
| F4962 | `Cas:1576-96-1` | `cas:1576-96-1` | The prefix is `cas` (lower case); `Cas:` produced text instead of a link |
| Q4630 | `ACTRIS_vocab:Ångströmexponent` | `ACTRIS_vocab:Angstromexponent` | The replacement did not exist; all other deprecated `Å…` terms point to their ASCII successor |
| E4452 | `ACTRIS_vocab:CentreforAerosolRemoteSensing,ACTRIS_vocab:CentralFacilityUnit` | *(empty)* | Stray value in an otherwise empty row (fill went one row too far). Some converter versions turned it into a broken concept `…CentreforAerosolRemoteSensing,ACTRIS_vocab:CentralFacilityUnit` |
| B5066 (A5066 follows from its formula) | *(empty)* | `propachlor` | The row had altLabel, CAS 1918-16-7, broader concepts and creators, but no label, so the identifier formula in A was empty and the concept was dropped. J698–J700 already refer to `ACTRIS_vocab:propachlor` |

### New sheet `properties`

Replaces the five lines that were previously added to the TTL by hand after conversion
(labels for the I-ADOPT properties, shown on concept pages, e.g. "Object Of Interest"). See
[the sheet layout](#new-sheet-properties-in-both-files) below.

### Effect on `ACTRIS_vocabulary.ttl`

Compared triple by triple with the previous version; everything else is identical.

- 79 × `owl:deprecated "true"@en` → `owl:deprecated true` (boolean)
- 6 broken `skos:related` links → 24 working links
- 1 broken CAS link → 4 CAS links; 1 text value (`"Cas:1576-96-1"`) → CAS link
- 1 dangling `dct:isReplacedBy` → points to "Ångström exponent"
- Broken concept `…CentreforAerosolRemoteSensing,ACTRIS_vocab:CentralFacilityUnit` removed
- New concept `propachlor`
- The five I-ADOPT properties additionally get `a owl:ObjectProperty` (labels unchanged)

### Please check / decide (maintainer)

1. **References to concepts that do not exist** (left unchanged — intent unclear):

   | Cell(s) | Reference |
   |---|---|
   | E4989–E4992 (`arabitol`, `erythritol`, `ethanoldimer`, `butanol-water`) | `ACTRIS_vocab:carbohydrates` |
   | E5703 (`maltose`) | `ACTRIS_vocab:carbohydrates:alcohols` (perhaps meant `…:carbohydrates, …:alcohols`?) |
   | E5371 (`PCB11`) | `ACTRIS_vocab:polychlorinatedbiphenyls` |
   | J829–J831 | `ACTRIS_vocab:tolueneandp-cymene` |
   | J832–J834 | `ACTRIS_vocab:tolualdehydeandC9-aromatics` |
   | Q5667 (`mass61.033organiccompounds`) | `dct:isReplacedBy ACTRIS_vocab:mass61.056organiccompounds` |

2. **Deprecated concepts in search.** Now that Skosmos recognises the deprecations, it would hide
   them from search, the alphabetical list and the hierarchy by default. The server is configured
   with `skosmos:showDeprecated true` so they stay searchable, as before. Concept pages show a
   deprecation banner with a link to the replacement either way. Should deprecated concepts stay
   searchable, or be hidden?

### How to verify on the development server

- Vocabulary information (front page of the vocabulary): "Deprecated concept" shows **79** (was 0).
- Search for "light absorption": includes the deprecated "light absorption Ångström exponent",
  whose page says it is deprecated and links to "Ångström exponent".
- https://dev-voc.actris.nilu.no/skosmos/actris_vocab/en/page/propachlor exists.
- "In Situ Data Centre Unit" lists its related concepts as separate links.
- "(E)-2-penten-1-ol" and "C8-alkylbenzenes" link to CAS Common Chemistry.
- A concept page using an I-ADOPT property shows "Object Of Interest" etc. as property names.

---

## 2. ACTRIS controlled lists (`ACTRIS_controlled_lists.xlsx`)

The base URL was already `dev-voc.actris.nilu.no`. There are no deprecated concepts, so the
boolean fix does not apply.

### Sheet `controlled-terminology`

| Cell(s) | Before | After | Why |
|---|---|---|---|
| C20 (header) | `skos:altLabel(separator=";")` | `skos:altLabel@en(separator=";")` | The previous TTL was converted without default language `en`: all 28 alternative labels (e.g. "European Monitoring and Evaluation Programme" for EMEP) had no language, so Skosmos ignored them for English pages and search |
| C5 | `https://w3id.org/iadopt/ont/ ` (trailing space) | `https://w3id.org/iadopt/ont/` | The `iop` prefix would produce broken addresses as soon as an `iop:` column is used |
| C273 → E273 | parent in the altLabel column C | parent in the broader column E | Placeholder row (no label yet): the parent `ACTRIS_ctrl_lists:cloudremotesensingcontrolledlists` was in the wrong column |
| C276 → E276 | parent in the altLabel column C | parent in the broader column E | As above, parent `ACTRIS_ctrl_lists:reactivetracegasremotesensingcontrolledlists` |

### New sheet `properties`

Same sheet as in the vocabulary, with this file's scheme URI in B1. The controlled lists do not use
any `iop:` property yet; the sheet makes the labels available as soon as they do, without manual
edits to the TTL.

### Effect on `ACTRIS_controlled_lists.ttl`

Compared triple by triple with the previous version; everything else is identical (219 concepts).

- 28 `skos:altLabel` and the concept scheme's title, label, description, version and dates
  now have `@en`
- 5 I-ADOPT properties declared (`a owl:ObjectProperty` + English label)

### Please check (maintainer)

- **Placeholder rows** 217, 273, 276 and 277–282 have content (creator, parent) but no label yet,
  so the converter skips them. That is fine while they are unfinished; once a label is added in
  column B they become concepts.

---

## 3. Applies to both

### New sheet `properties` (in both files)

| | A | B | C |
|---|---|---|---|
| 1 | `ConceptScheme URI ` | the file's scheme URI (as in `controlled-terminology!B1`) | |
| 2 | `PREFIX` | `iop` | `https://w3id.org/iadopt/ont/` |
| 3 | `PREFIX` | `owl` | `http://www.w3.org/2002/07/owl#` |
| 4 | | | |
| 5 | `Identifier` | `rdf:type` | `rdfs:label@en` |
| 6 | `iop:hasObjectOfInterest` | `owl:ObjectProperty` | `Object Of Interest` |
| 7 | `iop:hasProperty` | `owl:ObjectProperty` | `Observed Property` |
| 8 | `iop:hasMatrix` | `owl:ObjectProperty` | `Observation Matrix` |
| 9 | `iop:hasContextObject` | `owl:ObjectProperty` | `Context Object` |
| 10 | `iop:hasConstraint` | `owl:ObjectProperty` | `Constraint` |

The `rdf:type` column is needed: without it xls2rdf would turn these rows into `skos:Concept`s.

### How the TTL files were generated

xls2rdf 3.2.1 (command-line version), **default language `en`**. The online converter
(https://xls2rdf.sparna.fr/web/convert) gives the same result when its default language is set
to `en`. Without it, the concept scheme's title, label and description lose their `@en`.

### Please check / decide (maintainer)

1. **Apply the same changes to the master spreadsheets on SharePoint**, both dev and prod. In the
   prod files keep `vocabulary.actris.nilu.no` in the base URL cells (vocabulary: B1, C2, C3;
   controlled lists: B1 and the prefix rows) and in `properties!B1`.
2. **Identifier column A is a formula** based on the label in column B. A row without a label
   silently disappears from the vocabulary (as happened with propachlor) — worth checking when
   adding rows.
3. **Cosmetic:** the `skos:relatedMatch` header (column G) in both files uses curly quotes,
   `separator=”,”`. The converter handles it correctly (tested), so no change is needed.

### Note for other systems

Skosmos' REST API now returns the deprecation flag as JSON `true` instead of
`{"lang": "en", "value": "true"}`. Code reading `owl:deprecated` from the REST API must accept
the new form (known case: `actris-statistics-api`, `updater/dvas_catalog_mapping/actris_vocab.py`).
