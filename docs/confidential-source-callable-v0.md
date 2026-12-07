# Confidential source callable v0 (experimental)

The optional authoring API ConfidentialSourceCompiler.Compile parses and
normalizes source declarations, then produces a public callable interface
and a UBCE envelope per declaration. This is not a CLI or a mixed-module
compiler. The supported source profile is intentionally narrow: one module,
no requires/import/export directives, global/local module contexts,
non-callable declarations or submodules. Every top-level callable must be
concrete public secret with no additional declaration modifiers, scalar
unqualified primitive parameters/result, and no nested callable. Actions
have void results. Private/internal/protected declarations are rejected
rather than disclosed. Each callable is lowered in an isolated one-callable
module; sibling references cannot be resolved. The ordinary clear compiler
continues rejecting secret declarations.

## Canonical public interface

The canonical byte sequence is ASCII
"UBYTEC-SECRET-CALLABLE-INTERFACE-V0" followed by NUL, four framed strings
(authority, module, version, callable name), normalized declaration UUIDv8
(32 lowercase ASCII hex characters, RFC variant), kind (u8, 1 function or 2
action), result primitive (u8), parameter count (u32le), ordered parameter
primitives (u8 each). Strings are nonblank NFC, at most 1024 UTF-16 code
units, framed with u32le UTF-8 byte length; maximum 1024 arguments.
Primitive identifiers use the existing ISA type values. Void is permitted
only as a result; remaining supported types are Bool through Int64
(0x01..0x0b). The interface digest is SHA256 of these exact bytes.
No argument names, source, body digest, locals or private table metadata
are exposed. This is the public-secret scalar contract, not a general
nominal/aggregate ABI. The source author is not automatically a trusted
publisher; the authority argument and resulting artifact pin require
external authentication.

## UBCS protected payload

The UBCE plaintext is a UBCS frame, not a directly admitted UBCM image.
The frame starts with ASCII UBCS and u32le version 0. Exactly eight
length-prefixed frames follow, each u32le byte count and that many bytes:

1. IndexedStringTable (0x10)
2. IndexedTypeTable (0x11)
3. IndexedFunctionTable (0x12)
4. IndexedImportTable (0x13)
5. IndexedExportTable (0x14)
6. IndexedConstantTable (0x15)
7. IndexedFunctionContexts (0x18)
8. UBCO v0, one function with fixed typed instruction records

No trailing bytes. The total payload is limited by UBCE v0. The source
link is externally selected, using the existing UBCO context digest
(which currently requires a nonempty extension binding context).
Private tables and code are encrypted together; no public digest of the
private tables is required. UBCS has its own domain, distinct from raw
protected UBCO. The entity context input to ConfidentialProtectionContext
is SHA256(ASCII "UBYTEC-UBCS-CONTEXT-V0" || NUL ||
interface_digest[32] || UBCO_link_digest[32]).
The existing protection context additionally binds the profile and ordered
recipient keys.

## Lowering and verification

The authoring compiler makes a transient one-callable projection, clearing
the secret bit only for indexed lowering, never serializing or returning
that AST. Indexed lowering uses DirectOnly with empty boundary contracts.
Decode the fixed code into UBCO records; retain the indexed tables inside
the protected payload. Before sealing, and after authorized opening,
reconstruct a private canonical UBCM verification input with a synthetic
empty JSON object AST and code encoded from UBCO. Require independent raw
verification with the exact DirectOnly profile and typed decoding. Require
one function, zero imports/exports, and exact unqualified scalar argument
and result types matching the public interface. Neither the verification
image nor its AST is returned or written by this API. The output of
Validate is success or failure, not execution authority.

The producer inherits the existing source frontend and lowering limitations.
This is not a strict general source-language validator or a guarantee that
unrecognized source tokens cannot be ignored by the current parser.
The top-level plaintext arrays are cleared on exit where possible, but
managed serializers/decoders, streams and AST objects may retain copies.
Encrypted artifact size remains observable. No protection against an
untrusted authoring host or runtime host is implied.

Pending: general protected declaration and mixed-module extraction,
nonpublic metadata, calls across independently protected entities, table
reindexing and protected composition, UBCS rebind, runtime admission and
execution, protected memory, authenticated publisher manifests and source
diagnostics/strict parsing.
