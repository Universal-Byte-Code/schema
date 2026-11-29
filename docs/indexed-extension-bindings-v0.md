# Indexed extension link bindings v0 (draft)

Critical PMF section 0x001A; requires the complete indexed executable group.
It binds effective opcode addresses to an exact registry and declared package
manifests. A hash is not a trust grant. The host must select trusted registry
and package content independently of the artifact.

## Payload

All integers unsigned little endian. A string is u32 byte length followed by
strict UTF-8 without BOM. Hashes are exactly 32 raw SHA-256 bytes. Hash the
exact UTF-8 document bytes (no BOM, no implicit newline or JSON normalization).
No padding or trailing data. Version strings are exact identifiers.

| Field | Encoding |
| --- | --- |
| Binding format version | u32 = 0 |
| Registry authority | string |
| Registry version | u32 |
| Registry document digest | 32 bytes |
| Package count | u32, nonzero |
| Package records | repeated count times |

Package records in ascending ordinal (authority, namespace, version) order:

| Field | Encoding |
| --- | --- |
| Authority, namespace, version | three strings |
| Manifest document digest | 32 bytes |
| Binding kind | u8: 0 canonical, 1 relocatable |
| Group count | u32, nonzero |
| Group records | repeated count times |

Group records in ascending local (depth, group) order:

| Field | Encoding |
| --- | --- |
| Local depth, group | u32, u8 |
| Effective depth, group | u32, u8 |
| Operation count | u32, nonzero |
| Operations | ascending local opcode: u8 opcode, string mnemonic |

The operation byte is preserved by relocation. Every declared group and
operation is recorded exactly once, even if unused. No effective group
has two owners. Names and package keys obey the manifest rules.

## Verification and admission

Reconstruct the expected canonical payload from the host-selected registry
and exact admitted manifests with the deterministic link algorithm in
`opcode-encoding.md`; require exact byte equality. Never fetch or load
providers based on untrusted section contents. This comparison rejects
modified hashes, inconsistent assignments, duplicate entries, invalid
framing, incorrect ordering and trailing bytes without allocating based on
untrusted table counts. Reject missing or unsupported package versions.

The initial executable admission implementation recognizes only the exact
bundled canonical extended-stack manifest and registry snapshot. Existing
core and profile-defined callable encodings retain their fixed semantics.
The section is opt-in for the fixed executable profile; existing artifacts
without it retain their existing fixed ISA interpretation. Relocatable
tables can be encoded and checked against a trusted symbolic link, but
cannot yet be admitted by the executable verifier or executed. No
third-party provider, operand decoder or capability is authorized by a table.

An implementation that has not integrated this section must reject it;
incorrectly marking this recognized section noncritical cannot bypass
admission. ExecutableDigestV2 includes the exact critical section header and
payload (see `instruction-identity-v0.md`). Code relocation and rebuilding
instruction boundaries, function ranges, provenance and control metadata
are separate from table persistence and must occur before final verification.
