# Ubytec opcode encoding

This document defines the canonical byte-level opcode namespace for Ubytec.

## Core opcodes

Core instructions use one byte in the range `0x00..0xFE`.

`0xFF` is permanently reserved as the opcode escape byte and MUST NOT be assigned to a core instruction.

## Recursive extended opcodes

An extended opcode is encoded as:

```text
FF...FF <ExtensionGroup> <ExtendedOpCode>
└ n>=1 ┘
```

The number of leading consecutive `0xFF` bytes is the **EscapeDepth** and is part of the opcode identity.

Both `ExtensionGroup` and `ExtendedOpCode` MUST be in `0x00..0xFE`. The value `0xFF` is reserved at every escape-sensitive position and MUST NOT be allocated.

Examples:

```text
01                core opcode 0x01
FF 10 11          depth 1, group 0x10, opcode 0x11
FF FF 10 11       depth 2, group 0x10, opcode 0x11
FF FF FF 10 11    depth 3, group 0x10, opcode 0x11
```

These extended encodings identify different opcodes. No implementation may normalize one escape depth into another.

A sequence consisting only of escape bytes is incomplete and is never an instruction:

```text
FF
FF FF
FF FF FF
...
```

The abstract namespace therefore has no finite maximum escape depth and cannot be exhausted by a finite number of allocations.

## Implementation limits

The specification does not define a maximum `EscapeDepth`. Implementations MAY impose a finite defensive limit.

An implementation that encounters a syntactically valid opcode whose escape depth exceeds its supported limit MUST report it as unsupported rather than reinterpret it at another depth.

Implementations MUST reject truncated escape sequences.

## AST representation

Core opcode:

```json
{
  "OpCode": 1
}
```

Extended opcode at depth 1:

```json
{
  "OpCode": {
    "OpCode": 255,
    "EscapeDepth": 1,
    "ExtensionGroup": 16,
    "ExtendedOpCode": 17
  }
}
```

Extended opcode at depth 3:

```json
{
  "OpCode": {
    "OpCode": 255,
    "EscapeDepth": 3,
    "ExtensionGroup": 80,
    "ExtendedOpCode": 16
  }
}
```

For backward compatibility, an extended AST opcode that omits `EscapeDepth` has an implicit `EscapeDepth` of `1`.

## Registry

`registry/opcodes.json` is the canonical allocation registry.

An opcode or extension group is not part of the standard merely because an implementation accepts it. Standard allocations MUST be registered before use.

Registry statuses are:

- `assigned`: stable allocation with defined semantics.
- `draft`: official allocation under active specification.
- `reserved`: allocation held for a defined family or future standardization; no instruction semantics implied.
- `deprecated`: historical allocation that MUST NOT be reused.
- `experimental`: unstable/private allocation space.
- `vendor`: vendor-controlled allocation space.

The historical grammar families are rationalized as follows:

- `vector` -> `vector-simd`
- `threading` -> `atomics` + `concurrency`
- `exception` -> `exceptions`
- `ml` -> `tensor` + `linear-algebra` + `accelerator`
- `security` -> `cryptography`
- `audio` -> `dsp`
- `quantum` -> `quantum`

Historical `system`, `syscall`, and `power` concepts are represented as execution-environment capabilities in `registry/capabilities.json`, not as portable opcode families.

## Extension package binding (draft admission contract)

A package manifest declares symbolic bindings, not executable implementation
or authority. See `registry/extension-package.schema.json` and
`registry/packages/extended-stack.json`.

The package key is (authority, namespace, version); semantic opcode identity
is that key plus its local opcode path. The selected ISA registry is identified
by (registryAuthority, registryVersion) and supplied by a trusted host, not
trusted because a manifest names it. Version strings are exact identifiers,
not compatibility ranges. A link context admits at most one package per
namespace (side-by-side versions require future explicit alias semantics).
Within a package, mnemonics (ordinal case-insensitive) and local paths and
groups are unique. Namespace comparison is ordinal case-sensitive.
Different packages may declare identical mnemonics and identical local paths.

### Canonical and relocatable groups

A canonical manifest retains its wire addresses. Each group must explicitly
bind authority, package and packageVersion in the trusted ISA registry and
have assigned status; each declared opcode must match an assigned registry
entry and canonical mnemonic (ordinal case-insensitive). Draft, reserved,
vendor and experimental registry entries cannot be admitted as canonical
instructions in this initial profile. The manifest need not expose every
assigned opcode; omitted symbols are not admitted by that manifest.

A relocatable manifest declares only package-local paths; it does not claim
any global assignment. Local groups may use any valid depth and byte.
The linker maps each local group to a distinct effective group, preserving
the operation byte. In link profile v0, effective relocatable groups are
allocated in ascending depth then group order (0xF0..0xFE at every depth),
skipping every explicitly allocated or reserved registry group. Sort
packages by ordinal (authority, namespace, version), then local groups by
(depth, group), before assigning. No discovery-order dependence. Every
relocatable group uses this region, even if its local address was free.
A finite implementation depth bound may cause explicit exhaustion; no
silent aliasing or truncation. The abstract namespace remains unbounded.
Canonical groups and core opcodes are never moved.

### Addressing and artifact binding

A qualified mnemonic or package-local address resolves to semantic identity
and then to the effective wire path. An unqualified lookup is valid only
if visible namespaces yield one match. An explicitly absolute address is
interpreted in the effective link context, never automatically relocated.
The same bytes can have different meanings in distinct link contexts.
No automatic fallback, overwrite or implicit import is permitted.

A linked portable artifact persists its exact registry and package manifest
bindings with the local-to-effective group mapping in section 0x001A; see
`indexed-extension-bindings-v0.md`. Full executable package content identity
and provider admission remain separate requirements. The independent verifier must validate
that mapping and resolve effective paths before checking operands, semantics
and authority. Changing prefix lengths requires instruction-boundary-aware
re-encoding, including affected offsets, control metadata, provenance and
artifact digest; byte-pattern replacement is invalid. Precompiled packages
must preserve symbolic/local relocation information or remain fixed to their
original link context. The binding table is not a relocation record format and cannot make a
relocatable opcode executable on its own.

The v0 linker is symbolic only. A manifest cannot load arbitrary host code,
confer capabilities or make an instruction executable. Operand contracts,
implementation identity, verifier support, backend admission and trust in
package content are independent gates. Reject duplicate JSON properties and
conflicting or incomplete manifests. Existing recursive wire encoding is unchanged.
