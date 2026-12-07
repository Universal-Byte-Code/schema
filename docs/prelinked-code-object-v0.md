# UBCO v0 — prelinked code object (draft)

UBCO is an architecture-neutral, non-executable code object. It is not UBCM,
not a package provider, and not a complete independently linkable module.
It preserves instruction framing and opcode relocation information while
retaining one pre-existing module's function and table index space.

## Wire format

All integers unsigned little endian, no padding, no trailing bytes.

| Field | Encoding |
| --- | --- |
| Magic | ASCII UBCO |
| Version | u32 = 0 |
| Source link context digest | 32 bytes |
| Function count | u32, nonzero |
| Functions | repeated count times |

The context digest is SHA-256 of ASCII UBYTEC-OBJECT-LINK-V0 followed by one
zero byte and the exact canonical extension binding payload (0x001A, without
section header) reconstructed from a host-selected nonempty source link.
The package indices below are zero-based indices in that canonical table.
This is an exact context identifier, not a signature or trust grant. The
object must be distributed with sufficient trusted manifests and registry
information to reconstruct that context; it does not embed them.

A function is a u32 nonzero instruction count followed by that many records.
Each record begins with a u8 kind:

| Kind | Meaning | Remaining fields |
| --- | --- | --- |
| 0 | Fixed typed ISA instruction | payload |
| 1 | Package-local | u32 package index, path, payload |
| 2 | Previous effective, rebindable | path, payload |
| 3 | Previous effective, absolute | path, payload |

A path is u32 depth (positive), u8 group, u8 operation; neither byte may be
0xFF. A payload is u32 byte length followed by that many bytes.
For kind 0 the payload must be exactly one supported canonical typed wire
instruction, including its opcode; unknown instructions, empty records and
multiple instructions per record are rejected. This checks framing, not
semantic validity. For kinds 1–3 the payload is only the already framed
operand bytes; zero bytes are allowed. The object framing does not establish
the operand contract or authorize arbitrary opcodes.

Local and previous-effective coordinates cannot coexist in one function.
Functions and instructions remain in their original order. Counts, lengths
and arithmetic must be bounded; the reference limits are 64 MiB total,
65,536 functions and 1,000,000 instruction records. The fixed record maximum
is 4,107 bytes for the current typed contract (BLOCK with 1,024 inputs).
The reference path depth representation is bounded by signed 32-bit integer
range; effective output additionally obeys the runtime escape depth limit.

## Relinking and admission

Validate the exact source context digest before resolving any records.
Local and previous-effective references must resolve in the source context.
For every referenced package, require its unchanged manifest identity in the
target context. Require the same exact registry snapshot. Absolute references
retain their previous effective path and identity or fail. Relink with the
structured algorithm in indexed-extension-bindings-v0.md; output is only a
code layout candidate and a map of old/new function and instruction offsets.

A UBCM decoder or executor MUST reject UBCO magic. No object digest or
relocation result is an executable identity. Final executable assembly,
provider authentication, operand contracts, independent verification, and
artifact admission remain mandatory.

This initial format does not define cross-object symbol resolution, function
or type table merging, import/export relocation, or relocation of embedded
operand references. Fixed typed table indices remain in their original
module coordinate space. These restrictions must be lifted explicitly before
arbitrary separately compiled modules can be merged into one executable.
