# Contextual symbol resolution v0 (draft)

A symbol is a contextual reference, not an identity or permission. Resolution
uses a selected symbol kind and an explicit visible owner set. Each owner
supplies its own name comparison and mapping from names to identities.

Three lookup policies share the same exact lookup primitive:

- Exact: look in one owner, without fallback. Qualified references use this
  policy after selecting the named owner.
- Lexical: search the supplied ordered owner chain and select the first
  matching declaration (nearest wins).
- Unique peer: search a caller-selected set of visible peer namespaces;
  zero matching owners means missing, one means found, more than one means
  ambiguous. Repeated visibility of one ordinal owner is not ambiguity.
  Distinct matching owners are ambiguous even if values compare equal.
  Failure must not return a usable candidate.

The policy is determined by the reference's semantic category, not by
arbitrary dictionary iteration or the spelling of the target. Opcode
mnemonics compare ordinal-ignore-case; namespaces and local nominal
declaration names compare ordinally. Existing function and binding
comparisons remain as defined by their own tables.

Nominal types and callable declarations use a lexical owner chain.
Activation-local storage uses exact frame lookup; an enclosing declaration
does not authorize a capture. Unqualified visible opcode namespaces use
unique-peer resolution, while qualified opcodes select exactly one namespace.
Linked package resolution retains semantic and effective address mappings
separately.

This is common lookup machinery, not a merged universal symbol table:
declaration collection, lexical owner topology, kind-specific shadowing,
visibility/access checking, imports, authority, and relocation remain
separate contracts. In particular, imported nominal types, aliases and
qualified cross-module type syntax are not added by these mechanics.
