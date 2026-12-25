## Note accompanying `alkupera-inclusion-example.json`

alkupera, a validator of DPS PM records, bundles each stage of the specification it validates against, so that validation needs no network.
For each stage it writes a provenance record of the bundle: which files, from which tag and commit of the TC repository, and their digests.
This is that record for the CSD02 bundle, revision 3, re-expressed for the schema changes suggested for CSD03 (branch `schema-fixes-and-practical-usability-enhancements`).
The files it describes did not change; only the record did.

What the record exercises of the suggested changes:

- **Two kinds of version.** `set.tracking.version` and `revision-history[].version` are record versions (positive integers as strings, compared as integers).
  `source.data-version` is a version label (the TC's tag, compared for equality only).
  CSD02 had `number` in the revision history; the version 2 record fails the suggested schema on exactly that member.
- **Named digests.** `LICENSE.md` carries `sha256` and `sha3-256` of its content.
  Each folder carries `sha256`, the root of its Merkle tree, and `sha512-sorted-sha256`, the sorted tree hash of the files below it.
  Each value has the number of hexadecimal digits its algorithm gives (64, 64, 64, 128).
- **A digest of a referenced record.** `set.references[1].digest` is the sha256 of the version 2 record, so a reader can tell whether the record behind that URL is the one this revision replaced.
- **Notes by what they do.** A `summary` on the set, `details` on paths and digests and on formats, a `limitation` (a release candidate tag, not the published stage), and a `legal` note on use.

How to check the digests: in an unpacked alkupera source distribution, the paths are relative to `alkupera/pm/v10csd02/`.
The file digests agree with `source.json` there, which alkupera's `make check-stages` holds against the TC tag.

The record validates against the suggested `prov-meta-1.0/json/data-provenance.json` with format checking on.
