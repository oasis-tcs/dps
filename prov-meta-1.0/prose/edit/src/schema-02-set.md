## Set {#set}

The `set` member captures metadata about the provenance metadata record itself.

\columns=iiii,nnnnnnnnnnnnnnnnnnnnnn,tttttttttttttttttttttt,hhhhhh,dddddddddddddddddddddddddddddddddddddddddddddd

| ID | Name            | Type           | \#    | Description                                                                                                                        |
|---:|:----------------|:---------------|:------|:-----------------------------------------------------------------------------------------------------------------------------------|
|  1 | category        | String         | 1     | A short canonical name, chosen by the set producer, informing the end user of the category of the metadata set.                    |
|  2 | schema-version  | String         | 1     | The version of the Data Provenance Core specification this record was generated for. The value for this version is always `"1.0"`. |
|  3 | publisher       | Publisher      | 1     | Information about the publisher of the metadata set.                                                                               |
|  4 | label           | String         | 1     | The per-publisher unique title of this metadata set.                                                                               |
|  5 | tracking        | Tracking       | 1     | Management attributes used to track this metadata set as a whole.                                                                  |
|  6 | language        | Language       | 0..1  | The language used in this document, corresponding to IETF BCP 47.                                                                  |
|  7 | source-language | Language       | 0..1  | If this is a translation, the language this document was translated from.                                                          |
|  8 | acknowledgments | Acknowledgment | 0..\* | Acknowledgment elements associated with the whole set.                                                                             |
|  9 | notes           | Note           | 0..\* | Notes associated with this metadata set.                                                                                           |
| 10 | references      | Reference      | 0..\* | References associated with this metadata set.                                                                                      |

Table: Type `Set` (Record){#tab:set-record}

\columns=iiii,nnnnnnnnnnnnnnnnnnnnnn,tttttttttttttttttttttt,hhhhhh,dddddddddddddddddddddddddddddddddddddddddddddd

| ID | Name            | Type        | \#   | Description                                                                                        |
|---:|:----------------|:------------|:-----|:---------------------------------------------------------------------------------------------------|
|  1 | name            | String      | 1    | The name of the issuing party.                                                                     |
|  2 | namespace       | String /uri | 1    | A URI under the control of the issuing party, used as a globally unique identifier for that party. |
|  3 | contact-details | String      | 0..1 | Information on how to contact the publisher.                                                       |

Table: Type `Publisher` (Record){#tab:publisher-record}

\columns=iiii,nnnnnnnnnnnnnnnnnnnnnn,tttttttttttttttttttttt,hhhhhh,dddddddddddddddddddddddddddddddddddddddddddddd

| ID | Name                 | Type              | \#    | Description                                                                                                                                  |
|---:|:---------------------|:------------------|:------|:---------------------------------------------------------------------------------------------------------------------------------------------|
|  1 | current-release-date | String /date-time | 1     | The date when the current revision of this document was released.                                                                            |
|  2 | id                   | String            | 1     | A unique identifier for this metadata set, assigned and maintained by the original issuing authority. MUST NOT start or end with whitespace. |
|  3 | initial-release-date | String /date-time | 1     | The date when this metadata set was first published.                                                                                         |
|  4 | revision-history     | Revision          | 1..\* | One revision item for each version of the metadata set, including the initial one; each version appears once.                                |
|  5 | status               | TrackingStatus    | 1     | The status of the metadata set: how far its publisher stands behind it.                                                                      |
|  6 | version              | RecordVersion     | 1     | The version of the current metadata set; it equals the greatest `version` in `revision-history`.                                             |
|  7 | aliases              | String            | 0..\* | Alternate names for this metadata set.                                                                                                       |
|  8 | generator            | Generator         | 0..1  | Information about the engine that generated this metadata set.                                                                               |

Table: Type `Tracking` (Record){#tab:tracking-record}

\columns=iiii,nnnnnnnnnnnnnnnnnnnnnnnnnnnnnnnn,dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd

| ID | Item      | Description                                                                         |
|---:|:----------|:------------------------------------------------------------------------------------|
|  1 | draft     | The metadata set is in preparation; its statements may change without notice.       |
|  2 | final     | The publisher stands behind the statements of the metadata set.                     |
|  3 | interim   | The publisher stands behind the statements known so far and expects to revise them. |
|  4 | withdrawn | The publisher no longer stands behind the statements of the metadata set.           |

Table: Type `TrackingStatus` (Enumerated){#tab:tracking-status-enum}

\columns=iiii,nnnnnnnnnnnnnnnnnnnnnn,tttttttttttttttttttttt,hhhhhh,dddddddddddddddddddddddddddddddddddddddddddddd

| ID | Name           | Type              | \#   | Description                                                                                                   |
|---:|:---------------|:------------------|:-----|:--------------------------------------------------------------------------------------------------------------|
|  1 | date           | String /date-time | 1    | The date of this revision entry.                                                                              |
|  2 | version        | RecordVersion     | 1    | The version of the metadata set that this revision produced.                                                  |
|  3 | summary        | String            | 1    | A short description of the changes in this revision.                                                          |
|  4 | legacy-version | VersionLabel      | 0..1 | A version label from an existing set with the same content, tracing from DP-Core compliant to historic items. |

Table: Type `Revision` (Record){#tab:revision-record}

\columns=iiii,nnnnnnnnnnnnnnnnnnnnnn,tttttttttttttttttttttt,hhhhhh,dddddddddddddddddddddddddddddddddddddddddddddd

| ID | Name   | Type              | \#   | Description                                                      |
|---:|:-------|:------------------|:-----|:-----------------------------------------------------------------|
|  1 | engine | GeneratorEngine   | 1    | Information about the engine used to generate this metadata set. |
|  2 | date   | String /date-time | 0..1 | The date this metadata set was generated.                        |

Table: Type `Generator` (Record){#tab:generator-record}

\columns=iiii,nnnnnnnnnnnnnnnnnnnnnn,tttttttttttttttttttttt,hhhhhh,dddddddddddddddddddddddddddddddddddddddddddddd

| ID | Name    | Type         | \#   | Description                                                                         |
|---:|:--------|:-------------|:-----|:------------------------------------------------------------------------------------|
|  1 | name    | String       | 1    | The name of the engine that generated this metadata set.                            |
|  2 | version | VersionLabel | 0..1 | The version of the engine that generated this metadata set, as its maker writes it. |

Table: Type `GeneratorEngine` (Record){#tab:generator-engine-record}

\columns=iiii,nnnnnnnnnnnnnnnnnnnnnn,tttttttttttttttttttttt,hhhhhh,dddddddddddddddddddddddddddddddddddddddddddddd

| ID | Name     | Type         | \#   | Description                                                                       |
|---:|:---------|:-------------|:-----|:----------------------------------------------------------------------------------|
|  1 | text     | String       | 1    | The content of the note.                                                          |
|  2 | category | NoteCategory | 0..1 | What the note does for the reader; a note without a category is a `details` note. |
|  3 | audience | String       | 0..1 | The intended audience for the note.                                               |
|  4 | title    | String       | 0..1 | A concise description of what is contained in the text of the note.               |

Table: Type `Note` (Record){#tab:note-record}

\columns=iiii,nnnnnnnnnnnnnnnnnnnnnnnnnnnnnnnn,dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd

| ID | Item       | Description                                                                                                                         |
|---:|:-----------|:------------------------------------------------------------------------------------------------------------------------------------|
|  1 | details    | Supplemental information; a question and its answer has the question as title.                                                      |
|  2 | legal      | A legal statement that the structured members of `use` do not express, such as a disclaimer or a condition of a data use agreement. |
|  3 | limitation | A known gap, bias, error, or caveat of the dataset or of a step in its provenance.                                                  |
|  4 | summary    | A short overview, to be read first.                                                                                                 |

Table: Type `NoteCategory` (Enumerated){#tab:note-category-enum}

\columns=iiii,nnnnnnnnnnnnnnnnnnnnnn,tttttttttttttttttttttt,hhhhhh,dddddddddddddddddddddddddddddddddddddddddddddd

| ID | Name     | Type              | \#   | Description                                                                                |
|---:|:---------|:------------------|:-----|:-------------------------------------------------------------------------------------------|
|  1 | summary  | String            | 1    | A short description of what this reference refers to.                                      |
|  2 | url      | String /uri       | 1    | The URL of the referenced resource.                                                        |
|  3 | category | ReferenceCategory | 0..1 | Whether this reference is external or self-referential.                                    |
|  4 | digest   | Digest            | 0..1 | A cryptographic digest of the metadata record that `url` references, computed at issuance. |

Table: Type `Reference` (Record){#tab:reference-record}

\columns=iiii,nnnnnnnnnnnnnnnnnnnnnnnnnnnnnnnn,dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd

| ID | Item     | Description                                                      |
|---:|:---------|:-----------------------------------------------------------------|
|  1 | external | The reference points to an external resource.                    |
|  2 | self     | The reference points back to the same information item in focus. |

Table: Type `ReferenceCategory` (Enumerated){#tab:reference-category-enum}
