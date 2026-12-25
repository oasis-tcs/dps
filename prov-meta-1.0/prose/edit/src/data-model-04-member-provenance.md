### Member `provenance` {#member-provenance}

The `provenance` member describes the provenance of the dataset.

The required members are `origin-geography`, `date`, and `generation-method`.
The optional members `source`, `origin`, `previous-date`, `generation-period`, `format`, `sub-provenance`, `source-digest`, and `notes` MAY also be present.

```{.yaml json-path="$['$defs']['provenance-type'].properties"}
DataProvenance:
  # ...
  provenance:
    origin-geography: $defs.geographic-regions-type
    date: String.Date
    generation-method: Sequence
    source: String.URI                     # optional
    origin: $defs.orga-type                # optional
    previous-date: String.Date             # optional
    generation-period: Mapping             # optional
    format: Sequence                       # optional
    sub-provenance: $defs.provenance-type  # optional
    source-digest: $defs.digest-type       # optional
    notes: $defs.notes-type                # optional
  # ...
```

The members of `provenance` are described in the following subsections, the required ones first.

#### Member `provenance.origin-geography` {#member-provenance-origin-geography}

The `provenance.origin-geography` member identifies the geographical locations where the data was originally collected, which can be important for compliance with regional laws and understanding the data's context.

The value is a sequence of geographic region objects. Each entry MUST contain a `country`. The optional `state` member MAY also be present. The sequence MUST contain at least one entry and all entries MUST be unique.

```{.yaml json-path="$['$defs']['geographic-regions-type'].items.properties"}
DataProvenance:
  # ...
  provenance:
    origin-geography:
      - country: String
        state: String  # optional
    # ...
  # ...
```

*Example 1:*

```{.json twin="data-model-04-member-provenance_member-provenance-origin-geography_example-1.json"}
[
  {"country": "US"},
  {"country": "DE", "state": "Bavaria"}
]
```

#### Member `provenance.date` {#member-provenance-date}

The `provenance.date` member provides the date when the dataset was compiled or created, providing a temporal context for the data.

```{.yaml json-path="$['$defs']['provenance-type'].properties.date.format"}
DataProvenance:
  # ...
  provenance:
    # ...
    date: String.Date
    # ...
  # ...
```

The value of `provenance.date` MUST be a valid date string in full-date format (YYYY-MM-DD).

*Example 1:*

```
2000-01-01
```

#### Member `provenance.generation-method` {#member-provenance-generation-method}

The `provenance.generation-method` member describes the methodology or procedures used to collect, generate, or compile the data, giving insight into its reliability and validity.

The value is a sequence of method objects. Each method MUST contain a `code` drawn from the `GenerationMethodCode` vocabulary. The optional members `system` and `long-description` MAY also be present. The sequence MUST contain at least one method and all entries MUST be unique.

```{.yaml json-path="$['$defs']['provenance-type'].properties['generation-method'].items['$ref']"}
DataProvenance:
  # ...
  provenance:
    # ...
    generation-method:
      - code: $defs.generation-method-code-type
        system: String            # optional
        long-description: String  # optional
    # ...
  # ...
```

*Example 1:*

```{.json twin="data-model-04-member-provenance_member-provenance-generation-method_example-1.json"}
[
  {"code": "web-scraping-crawling"},
  {"code": "primary-user-source", "long-description": "Direct survey responses from participants."}
]
```

#### Member `provenance.source` {#member-provenance-source}

The `provenance.source` member identifies where the metadata for the source dataset contributing to the current dataset can be found, establishing lineage.

```{.yaml json-path="$['$defs']['provenance-type'].properties.source.format"}
DataProvenance:
  # ...
  provenance:
    # ...
    source: String.URI  # optional
    # ...
  # ...
```

The value of `provenance.source` MUST be a valid URI.

*Example 1:*

```
https://example.com/datasets/source-dataset-42/provenance.json
```

#### Member `provenance.origin` {#member-provenance-origin}

The `provenance.origin` member identifies the original source organization when it differs from the issuer of the dataset.
The value is a sequence of organization objects following the same structure as `source.issuer`.

```{.yaml json-path="$['$defs']['provenance-type'].properties.origin['$ref']"}
DataProvenance:
  # ...
  provenance:
    # ...
    origin:  # optional
      - legal-name: String
        address: $defs.address-type  # optional
        url: String.URI              # optional
    # ...
  # ...
```

*Example 1:*

```{.json twin="data-model-04-member-provenance_member-provenance-origin_example-1.json"}
[{"legal-name": "Original Data Collector Inc."}]
```

#### Member `provenance.previous-date` {#member-provenance-previous-date}

The `provenance.previous-date` member provides the release date of the previous version of the dataset, to track changes and updates over time.

```{.yaml json-path="$['$defs']['provenance-type'].properties['previous-date'].format"}
DataProvenance:
  # ...
  provenance:
    # ...
    previous-date: String.Date  # optional
    # ...
  # ...
```

The value of `provenance.previous-date` MUST be a valid date string in full-date format (YYYY-MM-DD).

*Example 1:*

```
1999-06-15
```

#### Member `provenance.generation-period` {#member-provenance-generation-period}

The `provenance.generation-period` member describes the span of time during which the data within the dataset was collected or generated.
Both `start` and `end` are optional but MUST each conform to \[RFC 3339\] when present.

```{.yaml json-path="$['$defs']['provenance-type'].properties['generation-period']"}
DataProvenance:
  # ...
  provenance:
    # ...
    generation-period:  # optional
      start: String.DateTime  # optional
      end: String.DateTime    # optional
    # ...
  # ...
```

*Example 1:*

```{.json twin="data-model-04-member-provenance_member-provenance-generation-period_example-1.json"}
{
  "start": "1998-01-01T00:00:00Z",
  "end": "1999-12-31T23:59:59Z"
}
```

#### Member `provenance.format` {#member-provenance-format}

The `provenance.format` member describes the modality or media type of the data within the dataset.
The value is a sequence of `ModalityFormat` values. The sequence MUST contain at least one entry and all entries MUST be unique.

```{.yaml json-path="$['$defs']['provenance-type'].properties.format"}
DataProvenance:
  # ...
  provenance:
    # ...
    format:  # optional
      - String.Enum  # application/json | application/jsonld | application/msword | application/vnd.ms-excel | application/zip | image/bmp | image/gif | image/jpeg | image/png | image/x-png | other | text/csv | text/plain
    # ...
  # ...
```

*Example 1:*

```{.json twin="data-model-04-member-provenance_member-provenance-format_example-1.json"}
["text/csv", "application/json"]
```

#### Member `provenance.sub-provenance` {#member-provenance-sub-provenance}

The `provenance.sub-provenance` member holds provenance information for a component of the current dataset, enabling a recursive provenance tree.
Its structure is identical to the enclosing `provenance` member.

```{.yaml json-path="$['$defs']['provenance-type'].properties['sub-provenance']['$ref']"}
DataProvenance:
  # ...
  provenance:
    # ...
    sub-provenance:  # optional
      origin-geography: $defs.geographic-regions-type
      date: String.Date
      generation-method:
        - $defs.generation-method-item-type
      source: String.URI          # optional
      origin: $defs.orga-type     # optional
      previous-date: String.Date  # optional
      generation-period:  # optional
        start: String.DateTime  # optional
        end: String.DateTime    # optional
      format:  # optional
        - String.Enum
      sub-provenance: $defs.provenance-type  # optional
      source-digest: $defs.digest-type       # optional
      notes: $defs.notes-type                # optional
    # ...
  # ...
```

#### Member `provenance.source-digest` {#member-provenance-source-digest}

The `provenance.source-digest` member records a cryptographic digest of the metadata record that `provenance.source` references,
computed when the current record is issued.
It lets a consumer who retrieves the referenced record check that it is the record the current one was issued against.
If `provenance.source-digest` is present, `provenance.source` MUST be present.

```{.yaml json-path="$['$defs']['provenance-type'].properties['source-digest']"}
DataProvenance:
  # ...
  provenance:
    # ...
    source-digest:  # optional
      algorithm: $defs.digest-algorithm-type
      value: String.Pattern
    # ...
  # ...
```

The value MUST contain the members `algorithm` and `value`.
The `algorithm` member names the hash function, for example `sha256`, and MUST conform to `$defs.digest-algorithm-type`; it SHOULD be one of the names of hash functions in [sec](#member-source-id).
The `value` member MUST be the hex-encoded digest value with at least 32 hexadecimal digits.
The `value` member MUST be the full, untruncated output of the algorithm;
for the names of hash functions in [sec](#member-source-id) it has exactly the number of hexadecimal digits given there.

The digest MUST be computed over the referenced metadata record in the canonical form of the JSON Canonicalization Scheme
[cite](#RFC8785), encoded in UTF-8, without any compression or signing envelope applied.
A consumer who retrieves the record in any serialization or envelope can thus recompute the digest and compare it.

*Example 1:*

```
{
  "algorithm": "sha256",
  "value": "bb121f5f3ae0ee44d8e21d50b92ed8bcdd1f3a20887615b2f81083a6edf190e5"
}
```

#### Member `provenance.notes` {#member-provenance-notes}

The `provenance.notes` member contains notes about how the data came to be,
for example a processing step that the structured members cannot express.
In `provenance.sub-provenance`, the notes belong to that earlier step.

```{.yaml json-path="$['$defs']['provenance-type'].properties.notes['$ref']"}
DataProvenance:
  # ...
  provenance:
    # ...
    notes:  # optional
      - text: String
        category: String.Enum  # optional
        audience: String       # optional
        title: String          # optional
  # ...
```

The value of `provenance.notes` MUST conform to `$defs.notes-type`; the members of a note are described in [sec](#member-set-notes).
A note belongs to the member it appears in. It explains, and it does not change what the other members state;
where a note and a member disagree, the member applies.
