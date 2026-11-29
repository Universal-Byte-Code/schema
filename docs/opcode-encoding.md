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

The package key is (authority, namespace, version). The selected ISA registry
is identified by (registryAuthority, registryVersion) and MUST be supplied by
a trusted admission context, not downloaded or trusted because a manifest
names it. A catalog admits at most one package per namespace and one owner per
(depth, group); a package may own several groups. The registry group must
explicitly bind authority, package and packageVersion and have assigned
status; each declared opcode must match an assigned registry entry and its
canonical mnemonic (ordinal case-insensitive). Group names are descriptive,
not ownership. This initial admission profile rejects draft, reserved, vendor
and experimental allocations until a separate explicit policy exists.

Within a package, mnemonics (ordinal case-insensitive) and full opcode paths
are unique. Namespace comparison is ordinal case-sensitive. Identical
mnemonics in different packages are permitted. A qualified lookup is exact;
an unqualified lookup is valid only if the visible namespaces yield one
match. No fallback, allocation, overwrite or implicit import is allowed.
Reject duplicate JSON properties and incomplete or conflicting manifests.
Version strings are exact contract identifiers, not compatibility ranges.
The manifest need not expose every assigned opcode; omitted symbols are not
admitted by that manifest.

Wire encoding is unchanged. Package and registry metadata are not encoded
by the recursive escape itself. A portable artifact must eventually bind its
required package versions to the admitted registry/profile; the present
manifest is only symbolic admission and is not a portable artifact admission
contract. Executable implementations, operand contracts, verifier support,
capability grants and backend admission are independent gates. A manifest
cannot load arbitrary host code or turn a reserved byte into an instruction.
