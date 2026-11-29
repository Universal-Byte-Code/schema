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

## Structured relocation and layout (draft)

A relocatable input consists of ordered function instruction lists. Fixed ISA
instructions retain their typed canonical encoding. Extension references
carry either (package key, local opcode path) or a previous effective opcode
path with an explicitly supplied previous binding context. Operand bytes
must already be framed by the applicable operand contract; an opaque operand
array is not evidence of validity. A function must not mix local-layout and
previous-effective-layout coordinates.

For previous-effective references, resolve the old path to package and local
identity, require the same registry snapshot and package manifest identity,
and resolve that identity in the target context. An explicitly absolute
reference must retain both its effective path and identity; otherwise reject.
A local reference resolves directly in the target context. Never search or
replace opcode byte patterns inside operands.

Re-encode instructions in order, recording for each ordinal its old and new
function-relative byte offset and length. Recompute contiguous old and new
function ranges. Only actual instruction starts translate to another
instruction start; exclusive ends and operand bytes are not occurrences.
Local-layout offsets are conceptual input positions, not verified UBCM
occurrences. Fixed structured control ordinals and function indices are
unchanged when instruction/function order is unchanged.

This produces a code-layout candidate, not an admitted executable. Operand
fields containing relocatable addresses or references require their own
typed relocation contracts; opaque bytes are copied verbatim. A package object
wire format must preserve boundaries and relocation kinds before such objects
can be distributed. Full artifact assembly must regenerate dependent tables,
verify the final bytes independently and only then derive the executable
digest and static occurrence identities. Old occurrence identities are not
reused as the new ones; provenance may retain an explicit relation.

The framed non-executable code object wire format is specified in `prelinked-code-object-v0.md`.
