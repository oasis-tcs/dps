### Member `source` {#member-source}

The `source` member characterizes the content and source of the dataset.
The members `about`, `id`, `issuer`, `location`, and `name` are required.
The member `data-version` is required when the dataset has a version of its own.
The optional members `notes` and `references` MAY also be present.

```{.yaml json-path="$['$defs']['source-type'].properties"}
DataProvenance:
  # ...
  source:
    about: $defs.about-type
    id: $defs.identity-type
    issuer: $defs.orga-type
    location: String.URI
    name: String
    data-version: $defs.version-label-type  # optional
    notes: $defs.notes-type                 # optional
    references: $defs.references-type       # optional
  # ...
```

The members of `source` are described in the following subsections.

#### Member `source.about` {#member-source-about}

The `source.about` member contains a detailed narrative that explains the contents, scope, and purpose of the dataset.
The required members are `content` and `purpose`. The optional member `scope` MAY also be present.

```{.yaml json-path="$['$defs']['about-type'].properties"}
DataProvenance:
  # ...
  source:
    about:
      content: String
      purpose: String
      scope: String  # optional
    # ...
  # ...
```

- `content`: Provides essential contextual information that helps users understand what the data represents and how it was collected.
- `purpose`: Explains the recommended uses.
- `scope`: Points out any limitations of the dataset.

*Example 1:*

```{.json twin="data-model-03-member-source_member-source-about_example-1.json"}
{
  "content": "We found these numbers on the parking lot.",
  "purpose": "Use only for learning regression modeling. Not for production use.",
  "scope": "We did not verify anything. Use at your own risk."
}
```

#### Member `source.id` {#member-source-id}

The `source.id` member provides a unique identifier for the dataset's metadata. At least one identification method MUST be provided.

```{.yaml json-path="$['$defs']['identity-type'].minProperties"}
DataProvenance:
  # ...
  source:
    # ...
    id:  # at least one of these members
      hashes:
        - tree-hashes:
            - $defs.digest-type
          path: String
      uris:
        - String.URI
      uuids:
        - String
      custom-ids:
        - method: String
          value: String
          tool: String  # optional
          parameter-list:  # optional
            - String
    # ...
  # ...
```

The following identification methods are available:

- `hashes`: A list of cryptographic hash entries, each containing `tree-hashes` (a list of `{algorithm, value}` pairs) and a `path`.
- `uris`: A list of identifiers in URI format.
- `uuids`: A list of identifiers in UUID format.
- `custom-ids`: A list of identifiers in any text format, each with a required `method` and `value`, and optional `tool` and `parameter-list`.

The value of `algorithm` MUST conform to `$defs.digest-algorithm-type`:
lowercase letters and digits, in parts separated by single hyphens or underscores.
It is the name of a hash function or the name of a tree hash.

With the name of a hash function, the value depends on what `path` names:

- For a file, the value is the hash function over the content of the file.
- For a folder, the value is the root of a Merkle tree [cite](#MERKLE) of the folder.
  The digest of a file is the hash function over its content.
  The digest of a folder is the hash function over the canonical JSON [cite](#RFC8785), encoded in UTF-8,
  of an array with one item for each regular file and each folder directly in it, empty folders included:
  the array `[name, kind, digest]` of its name, `"file"` or `"folder"`, and its digest in lowercase hexadecimal digits.
  The items are in the order of their names, compared by UTF-16 code units as in [cite](#RFC8785) section 3.2.3.
  Symbolic links and other entries are left out.
A producer SHOULD use the following names for the functions they name;
they are the names of an in-toto digest set [cite](#IN-TOTO-DIGEST):

| Name       | Hash function                            | Hexadecimal digits |
|:-----------|:-----------------------------------------|-------------------:|
| `blake2b`  | BLAKE2b, 512-bit output [cite](#RFC7693) |                128 |
| `blake3`   | BLAKE3, 256-bit output [cite](#BLAKE3)   |                 64 |
| `sha256`   | SHA-256 [cite](#FIPS180-4)               |                 64 |
| `sha384`   | SHA-384 [cite](#FIPS180-4)               |                 96 |
| `sha512`   | SHA-512 [cite](#FIPS180-4)               |                128 |
| `sha3-256` | SHA3-256 [cite](#FIPS202)                |                 64 |
| `sha3-512` | SHA3-512 [cite](#FIPS202)                |                128 |

The names `md5` [cite](#RFC1321) (32 hexadecimal digits), `sha1` [cite](#FIPS180-4) (40),
and `sha224` [cite](#FIPS180-4) (56) also name the functions given.
The functions `md5` [cite](#RFC6151) and `sha1` no longer resist collisions;
a producer MAY record such a hash where the issuer of the dataset publishes one,
but SHOULD NOT let it be the only entry in `tree-hashes`.

A tree hash gives one value for the regular files below the folder at `path`, by their names and contents,
without the structure of a Merkle tree.
Its name has the form `sha512-<combination>-<function>`, where `<combination>` is `xor` or `sorted`
and `<function>` is the hash function of each file, one of
`blake2` (BLAKE2b, 512-bit output), `blake3`, `md5`, `sha1`, `sha224`, `sha256`, `sha384`, or `sha512`.
The value is calculated as follows:

1. The files are the regular files below the folder, at any depth; symbolic links and other entries are not files.
   The name of a file is its path relative to the folder, with `/` separating the parts, encoded in UTF-8.
2. With `xor`, the hash of each file is the hash function over its name followed by its content,
   and the hashes of all files are combined by bitwise exclusive or (no files: the empty byte string).
3. With `sorted`, the hash of each file is the hash function over the length of its name in bytes
   (an unsigned integer of 8 bytes, most significant byte first), its name, and its content,
   and the hashes of all files are concatenated in the order of their names,
   compared by UTF-16 code units as in [cite](#RFC8785) section 3.2.3.
4. The value is the SHA-512 hash [cite](#FIPS180-4) of the result of step 2 or 3.

A tree hash with `xor` notices accidental change: equal file hashes cancel each other,
and nothing separates a name from the content that follows it.
A consumer MUST NOT rely on a tree hash with `xor` against a party who chooses the files;
a producer SHOULD use `sorted` where that matters.

The entries of `tree-hashes` are digests of the type `$defs.digest-type`.
Its `value` MUST be the full, untruncated output of the algorithm, hex-encoded:
for the names of hash functions above exactly the number of hexadecimal digits given,
for a tree hash 128 hexadecimal digits (the output of SHA-512),
and for any other name at least 32 hexadecimal digits.
A consumer that meets a shorter value for a name it knows MUST treat the entry as not matching.

`source.id` identifies the dataset itself. It is distinct from `set.tracking.id`, which identifies this metadata record.

*Example 1:*

```{.json twin="data-model-03-member-source_member-source-id_example-1.json"}
{
  "uuids": ["e5471657-9ede-4335-843b-c1376ef29bfa"]
}
```

*Example 2:*

```{.json twin="data-model-03-member-source_member-source-id_example-2.json"}
{
  "hashes": [
    {
      "tree-hashes": [{"algorithm": "sha256", "value": "af1349b9f5f9a1a6a0404dea36dcc9499bcb25c9adc112b7cc9a93cae41f3262"}],
      "path": "example-data.tar.xz"
    }
  ]
}
```

#### Member `source.issuer` {#member-source-issuer}

The `source.issuer` member identifies the legal entity or entities responsible for creating the dataset.
The value is a sequence of organization objects. Each organization MUST provide a `legal-name`.
The sequence MUST contain at least one organization and all entries MUST be unique for the organization record members — `legal-name`, `address`, and `url` together — not by `legal-name` alone.
The optional members `address` and `url` MAY also be present in each organization.

```{.yaml json-path="$['$defs']['orga-type'].items.properties"}
DataProvenance:
  # ...
  source:
    # ...
    issuer:
      - legal-name: String
        address: $defs.address-type  # optional
        url: String.URI              # optional
    # ...
  # ...
```

*Example 1:*

```{.json twin="data-model-03-member-source_member-source-issuer_example-1.json"}
[
  {
    "legal-name": "Sampling Ltd.",
    "url": "https://example.com/smplng/about"
  }
]
```

#### Member `source.location` {#member-source-location}

The `source.location` member provides the web address where the dataset's metadata is published and can be accessed. Typically this will be a unique URI of the current dataset.

```{.yaml json-path="$['$defs']['source-type'].properties.location.type"}
DataProvenance:
  # ...
  source:
    # ...
    location: String.URI
    # ...
  # ...
```

#### Member `source.name` {#member-source-name}

The `source.name` member provides the official name of the dataset, which should be descriptive and help easily identify the dataset's content and purpose.

```{.yaml json-path="$['$defs']['source-type'].properties.name.type"}
DataProvenance:
  # ...
  source:
    # ...
    name: String
    # ...
  # ...
```

#### Member `source.data-version` {#member-source-data-version}

The `source.data-version` member specifies the version of the dataset this DP-Core set describes, allowing the dataset to evolve over time and keeping consistent labeling.

```{.yaml json-path="$['$defs']['source-type'].properties['data-version']['$ref']"}
DataProvenance:
  # ...
  source:
    # ...
    data-version: $defs.version-label-type  # optional
    # ...
  # ...
```

The value of `source.data-version` MUST conform to `$defs.version-label-type`.
It is the version as the issuer of the dataset writes it, for example `5.0`, `2026-09-17`, `v1.0.0`, a commit hash, or a release tag.

A consumer MUST compare values of `source.data-version` only for equality and MUST NOT infer an order from them;
whether one version of a dataset supersedes another is stated by the provenance chain ([sec](#member-provenance-source)), not by the label.

When the dataset has no version of its own, a producer MUST omit `source.data-version` and MUST NOT invent one;
`source.id` ([sec](#member-source-id)) then identifies the dataset, and `source.id.hashes` pins its content.

The `source.data-version` member versions the dataset, independently of the version of the metadata set in `set.tracking.version` ([sec](#member-set-tracking-version)).
A revision that changes only the metadata need not advance it, so the two values can differ (see the lineage example in [sec](#lineage-example)).

*Examples 1:*

```
1
2.0.0
```

#### Member `source.notes` {#member-source-notes}

The `source.notes` member contains notes about the dataset itself,
for example which files a tree hash in `source.id.hashes` leaves out and why, or how the dataset is organized.

```{.yaml json-path="$['$defs']['source-type'].properties.notes['$ref']"}
DataProvenance:
  # ...
  source:
    # ...
    notes:  # optional
      - text: String
        category: String.Enum  # optional
        audience: String       # optional
        title: String          # optional
    # ...
  # ...
```

The value of `source.notes` MUST conform to `$defs.notes-type`; the members of a note are described in [sec](#member-set-notes).
A note belongs to the member it appears in. It explains, and it does not change what the other members state;
where a note and a member disagree, the member applies.

#### Member `source.references` {#member-source-references}

The `source.references` member contains references to documentation of the dataset,
for example a datasheet, a data card, a paper that describes the dataset, or a manifest of its files.

```{.yaml json-path="$['$defs']['source-type'].properties.references['$ref']"}
DataProvenance:
  # ...
  source:
    # ...
    references:  # optional
      - summary: String
        url: String.URI
        category: String.Enum      # optional
        digest: $defs.digest-type  # optional
  # ...
```

The value of `source.references` MUST conform to `$defs.references-type`; the members of a reference are described in [sec](#member-set-references).
References about the metadata set rather than the dataset belong in `set.references`.
