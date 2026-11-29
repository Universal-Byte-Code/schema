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
