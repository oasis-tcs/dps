## Shared Types {#shared-types}

The following types are used in more than one of the sections above.

\columns=iiii,nnnnnnnnnnnnnnnnnnnnnn,tttttttttttttttttttttt,hhhhhh,dddddddddddddddddddddddddddddddddddddddddddddd

| ID | Name      | Type            | \# | Description                                                                                                   |
|---:|:----------|:----------------|:---|:--------------------------------------------------------------------------------------------------------------|
|  1 | algorithm | DigestAlgorithm | 1  | The hash function or tree hash that calculated the value (e.g. sha256, sha384, sha512, sha512-sorted-blake3). |
|  2 | value     | String          | 1  | The full, untruncated digest value, hex-encoded.                                                              |

Table: Type `Digest` (Record){#tab:digest-record}

\columns=iiii,nnnnnnnnnnnnnnnnnnnnnn,tttttttttttttttttttttt,hhhhhh,dddddddddddddddddddddddddddddddddddddddddddddd

| ID | Name       | Type        | \#   | Description                             |
|---:|:-----------|:------------|:-----|:----------------------------------------|
|  1 | legal-name | String      | 1    | The legal name of the organization.     |
|  2 | address    | Address     | 0..1 | The postal address of the organization. |
|  3 | url        | String /uri | 0..1 | A URL for the organization.             |

Table: Type `Organization` (Record){#tab:organization-record}

The value of `url` SHOULD use the `https` scheme.

\columns=nnnnnnnnnnnnnnnnn,ttttttttttttttttt,dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd

| Type Name | Type Definition | Description                                       |
|:----------|:----------------|:--------------------------------------------------|
| Address   | ArrayOf(String) | Lines of a postal address. At least one required. |

Table: Type `Address` (ArrayOf(String)){#tab:address-array}

\columns=iiii,nnnnnnnnnnnnnnnnnnnnnn,tttttttttttttttttttttt,hhhhhh,dddddddddddddddddddddddddddddddddddddddddddddd

| ID | Name    | Type   | \#   | Description                         |
|---:|:--------|:-------|:-----|:------------------------------------|
|  1 | country | String | 1    | The country name or code.           |
|  2 | state   | String | 0..1 | The state or province name or code. |

Table: Type `GeographicRegion` (Record){#tab:geographic-region-record}

\columns=iiii,nnnnnnnnnnnnnnnnnnnnnn,tttttttttttttttttttttt,hhhhhh,dddddddddddddddddddddddddddddddddddddddddddddd

| ID | Name             | Type   | \#   | Description                                                          |
|---:|:-----------------|:-------|:-----|:---------------------------------------------------------------------|
|  1 | code             | String | 1    | A short code identifying the method, regulation, or classification.  |
|  2 | system           | String | 0..1 | The code system used to interpret the code value.                    |
|  3 | long-description | String | 0..1 | A detailed description of the method, regulation, or classification. |

Table: Type `Method` (Record){#tab:method-record}

The `Acknowledgment` type describes a contributor. At least one of its fields MUST be present.

\columns=iiii,nnnnnnnnnnnnnnnnnnnnnn,tttttttttttttttttttttt,hhhhhh,dddddddddddddddddddddddddddddddddddddddddddddd

| ID | Name         | Type        | \#    | Description                                             |
|---:|:-------------|:------------|:------|:--------------------------------------------------------|
|  1 | names        | String      | 0..\* | Names of individual contributors being acknowledged.    |
|  2 | organization | String      | 0..1  | Name of a contributing organization being acknowledged. |
|  3 | summary      | String      | 0..1  | Contextual details about the acknowledgment.            |
|  4 | urls         | String /uri | 0..\* | URLs of references being acknowledged.                  |

Table: Type `Acknowledgment` (Map){#tab:acknowledgment-map}

\columns=nnnnnnnnnnnnnnnnn,ttttttttttttttttt,dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd

| Type Name       | Type Definition | Description                                                                                                                                                    |
|:----------------|:----------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| DigestAlgorithm | String          | The name of a hash function, or of a tree hash over the files below a path: lowercase letters and digits, in parts separated by single hyphens or underscores. |

Table: Type `DigestAlgorithm` (String){#tab:digest-algorithm-string}

\columns=nnnnnnnnnnnnnnnnn,ttttttttttttttttt,dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd

| Type Name     | Type Definition | Description                                                                                                                                                 |
|:--------------|:----------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------|
| RecordVersion | String          | A version of the metadata set itself: a positive integer, written as a string without leading zeros. Versions of one metadata set are compared as integers. |

Table: Type `RecordVersion` (String){#tab:record-version-string}

\columns=nnnnnnnnnnnnnnnnn,ttttttttttttttttt,dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd

| Type Name    | Type Definition | Description                                                                                                                                                                                                                     |
|:-------------|:----------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| VersionLabel | String          | A version of something a metadata set describes or names, such as a dataset or a tool, written as whoever versions it writes it. A label is compared only for equality, never for order. MUST NOT start or end with whitespace. |

Table: Type `VersionLabel` (String){#tab:version-label-string}

\columns=nnnnnnnnnnnnnnnnn,ttttttttttttttttt,dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd

| Type Name | Type Definition | Description                                          |
|:----------|:----------------|:-----------------------------------------------------|
| Language  | String          | A language tag conforming to IETF BCP 47 / RFC 5646. |

Table: Type `Language` (String){#tab:language-string}
