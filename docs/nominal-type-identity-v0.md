# Nominal type identity v0 (draft)

A custom type declaration is not identified by its display name, a table
index, or its structural layout. The declaration key is

    (authority, module identity, exact module version, semantic declaration UUID)

Authority and module identity are selected by the trusted linking context,
not inferred from the source Author field. Strings compare ordinally; module
versions are exact identifiers. The UUID is the normalized semantic UUIDv8
for a declaration (interface, class, struct, record or enum), not the parser
instance GUID or runtime instance identity. The UUID by itself is not a
globally authenticated identity.

A declaration claim additionally specifies its kind, canonical display name
and definition-contract digest. The digest is SHA-256 over ASCII
UBYTEC-NOMINAL-DEFINITION-V0 followed by a zero byte and the exact nonempty
definition contract bytes selected independently by the host; display
representation is 64 uppercase hexadecimal characters. The definition
contract encoding, recursive type graph, layout, visibility and
compatibility rules remain to be specified. Arbitrary caller-supplied bytes
are not proof that a declaration implements the claimed layout.

A catalog admits identical repeated claims once and rejects conflicting
claims for the same key (including different definition digests or kinds).
Different declaration keys remain distinct even with identical definitions.
A use references the full key and expected definition digest; names and
aliases do not establish identity. Qualifiers, array extent and designation
depth belong to the type use and are not part of the underlying declaration
key. Type-use equality is not assignability, subtyping or ABI compatibility.

The current reference catalog accepts only already resolved semantic
references carrying the corresponding normalized declaration ID, plus
explicit origin. No global name lookup or missing-ID fallback is permitted
in this catalog. Integration with the source resolver and propagation of
normalized declaration IDs to references are separate pending work. The
existing UType name-based global lookup is not a valid inter-module identity
mechanism and must be replaced before relying on nominal resolution.

## Portable executable limitations

The existing 25-byte indexed type row contains a name index for CustomType,
not its nominal origin or full declaration identity. It cannot establish
cross-module nominal equivalence; the executable table linker continues to
reject custom types. The current scalar-cell ABI does not admit custom type
arguments, locals or results. This draft does not allocate a UBCM section,
alter the type table wire format or introduce aggregate calling semantics.

Future wire admission must bind complete declaration identities and exact
definition contracts, reconstruct canonical type-use references, validate
layouts and recursive dependencies, and incorporate all executable-semantic
metadata into executable identity. Matching names or layout hashes alone
must never collapse declarations. Nominal identity does not confer access.
