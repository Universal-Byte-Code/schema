# Indexed module linking v0 (draft)

This stage combines verified fixed-ISA indexed library projections. It is not
an executable admission policy, a package provider loader, or a merged AST
producer. Input module identities are explicitly selected by the host, not
inferred from filenames, declarations or untrusted import names.

All inputs must have the same execution profile. The initial implementation
rejects process entrypoints, separate contract/capability manifests, unknown
optional metadata and custom nominal types rather than lose their semantics.
It must not treat this operation as establishing isolation between modules.

Sort modules by ordinal identity and retain function order within each.
Reconstruct the canonical tables and old-to-new index maps:

- Strings: unique, sorted by UTF-8 bytes. Add qualified export names.
- Types: structurally equal primitive records deduplicated, sorted by the
  exact encoded type entry. Custom type names are not nominal identities.
- Functions: concatenate, preserving lexical preorder and remapping parents.
- Constants: unique byte sequences, sorted by length then payload bytes.
- Imports: rebase string and type indices, sort by encoded row; equal rows
  remain distinct authority slots, tie-broken by source module and old index.
- Exports: qualify names as module::symbol, rebase function and signature
  indices, order by UTF-8 name. Existing qualified names are rejected pending
  a separate namespace policy.
- Callable slot banks: retain activation-local slot indices and order, rebase
  signature types and CAP_BIND function references.

Rebase typed operand references, including local CALL targets, import CALL
targets, FNADDR function indices, RETURN and BLOCK types, and CAP_BIND target
functions. Binding indices, callable slot indices, primitive tags, structured
control ordinals, literals and byte payloads are not global table indices.
No scanning of opaque data for numeric addresses is permitted. Unsafe
untyped address arithmetic is not transparently relocatable.

An import CALL is not a direct local CALL. Its mediated stack contract
includes budget and result address (or legacy buffer framing), loan modes,
authority and a status result. A matching export does not authorize a
rewrite to a local CALL. External imports remain independent; actual provider
resolution requires explicit mediation and admission.

The result is an indexed projection plus index maps and source full-container
SHA-256 identities. The final producer must supply a coherent merged semantic
AST, resolve other metadata explicitly, regenerate code ranges, and verify
the final UBCM independently. UBCO table metadata and arbitrary extension
operand relocations are subsequent contracts.

## Mediated dependency resolution

The dependency planner consumes the same explicitly selected verified library
set as the indexed table linker. Each output import row retains the requesting
module identity, source full-container SHA-256, original ImportIndex and linked
ImportIndex. Rows are ordered by linked ImportIndex. Requests are resolved by
exact ordinal module and symbol identity, without alias guessing or fallback.

* If the requested module is present, its qualified export must exist and its
  function must belong to that module. The return TypeIndex and ordered
  (passing mode, TypeIndex) argument descriptors must match exactly after
  canonical type rebasing. Otherwise reject the link.
* If the module is absent, record an external unresolved slot, or reject when
  closed library dependency resolution is required.
* The reserved supervisor namespace ubytec.runtime cannot be supplied as a
  library provider. Such imports are classified separately, never bound to
  guest functions.

A linked-provider record names the provider module, source full-container
SHA-256, requested symbol, linked ExportIndex and linked FunctionIndex.
Equal destination/signature pairs do not collapse distinct requester slots.
CALL ImportIndex instructions remain mediated CALLs. There is no automatic
direct-call substitution, transitive grant or authority propagation.

The resolution table is a planning result, not serialized executable
metadata, an authenticated provider association, or a runtime capability.
Before execution the loader must independently admit the exact provider
instance and policy for each requesting slot; the supervisor must enforce
budget, loan rights, result-address validation and isolation. The flattened
indexed projection does not itself enforce a module boundary. Closed library
resolution does not mean supervisor imports are granted or validated.
