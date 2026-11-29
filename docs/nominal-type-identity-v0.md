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
in this catalog. The local frontend now predeclares immediate nominal declarations in each
module and class body before parsing its members. It derives declaration IDs
using the same semantic path algorithm as normalization and carries those
IDs in resolved UType references. The former global name lookup is removed.
Imported and explicitly qualified type references and full access-control
rules remain separate pending work.

## Local lexical resolution

Each parser invocation owns its declaration context stack. A scope indexes
only its immediate nominal declarations, not declarations in descendant
bodies. Declaration names compare ordinally; primitive type spellings
retain their existing case-insensitive interpretation. A reference searches
from the innermost context towards its lexical parents. The nearest matching
declaration wins; unknown names are errors, not implicit imports. Forward and
self references are possible because IDs are known before member parsing.
Nested module and class bodies have their own scopes; sibling declarations
are not implicitly visible across them.

A standalone statement parser without a nominal context rejects unresolved
nominal types. Low-level BLOCK and LOOP factories accept a resolved UType
operand rather than reconstructing an identity from a sequence of characters.
Other opcode operand contracts do not gain custom-type support implicitly.
The scalar execution profile still rejects custom types wherever their
representation is required. Lexical recognition does not by itself validate
recursive layout or authorize access; imported types and access modifiers
require further resolution rules.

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
