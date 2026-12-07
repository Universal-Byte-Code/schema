# Mixed confidential callable composition v0 (experimental)

ConfidentialMixedModuleCompiler composes a flat, dependency-free module of
public clear and secret scalar top-level callables. Secret declarations
may be public, internal, private, protected or default internal. Additional
declaration modifiers, nested callables, module contexts, non-callable
declarations, requires and boundary directives are unsupported. At least
one clear and one protected callable are required, at most 4096 slots.
This is an in-memory authoring and verification API, not a distributable
package wire codec or executable admission.

## Coordinates and visibility

Slot order is the existing indexed lowering order: functions then actions,
each in declaration order. All declarations have the same exact module
owner. The compiler makes a transient in-memory projection for indexed
DirectOnly lowering; checks actual local CALL targets against original
visibility and the independently established common owner; verifies the
complete private image before partitioning. It does not emit this image or
serialize the source AST. It accepts no imports or exports.

Ordinary bodies are represented by canonical indexed instruction bytes in
their original shared module coordinates. Secret slots have no clear body.
Public entries associate a slot with the canonical callable interface
defined for UBCS. Names and semantic IDs of nonpublic declarations are not
published (nor retained as an independently addressable private declaration
catalog in this first profile). All internal direct calls are resolved in
the private image, including statement and expression lowering. Numeric
slots are not addresses or capabilities. Clear instruction bytes can expose
the existence and numeric target of a protected call; code size, slot
count, protection bitmap and public signatures are not confidential.

The boundary call plan lists (caller slot, instruction ordinal, target
slot) for clear-to-secret local CALL instructions. It is derived from
canonical clear code and protected slots, and rechecked on validation.
Secret-origin control flow is not published. This plan neither rewrites the
CALL wire encoding nor authorizes any invocation. Clear bodies must not
execute independently with guessed tables or targets.

## Public manifest and artifact identity

Manifest bytes are ASCII "UBYTEC-UBCG-MANIFEST-V0" followed by NUL,
slot count (u32le), then one record per slot: u8 protection flag (0 clear,
1 protected) followed only for clear slots by SHA256(exact clear code).
Next is public entry count (u32le), followed by each public entry in slot
order: slot (u32le) and framed canonical UBCS callable interface bytes.
A frame is u32le byte length followed by exact bytes.

Entity context input to ConfidentialProtectionContext:

    SHA256(ASCII "UBYTEC-UBCG-CONTEXT-V0" || NUL ||
           SHA256(manifest) || UBCO_link_digest)

The usual protection context also binds ordered recipients and profile.
The exact mixed artifact identity is:

    SHA256(ASCII "UBYTEC-UBCG-ARTIFACT-V0" || NUL ||
           SHA256(manifest) || SHA256(envelope))

Clear code is indirectly committed by its hash in the manifest. The host
must authenticate the expected artifact digest externally before opening;
a digest calculated from an untrusted package is not a publisher identity.

## Protected group

A single UBCE envelope contains UBCG: ASCII UBCG, version 0 (u32le),
seven length-prefixed indexed table frames in the UBCS order
(0x10..0x15 and 0x18), then a framed UBCO containing exactly the protected
function bodies in increasing original slot order, all fixed typed
instructions. No trailing bytes. Non-opcode indices remain in the original
shared module coordinate space. The tables (including private local
types, function lengths and offsets) are encrypted with the bodies.
No private plaintext digest is exposed.

One group has one dual-recipient policy in this initial profile. This is
not per-entity independent authorization or key rotation. The host may not
interpret successful group decryption as permission to invoke every slot.

Validate checks the externally pinned artifact digest and recomputes the
public manifest before opening the envelope. It reconstructs canonical
private UBCM with empty synthetic AST, interleaving clear bodies and
protected UBCO records in slot order. Independent raw DirectOnly
verification, typed decode, exact flat topology, zero imports/exports,
public signature matching and boundary-plan matching are required.
No executable or plaintext code is returned. Top-level plaintext buffers
are cleared best-effort; managed copies and the host are not confidential.

Pending: package serialization and import, protected declaration catalog
and identity mapping, separately protected per-entity/group table
contracts, authenticated publisher metadata, full general visibility
enforcement, mediated invocation capabilities, runtime admission,
protected execution environment and concrete TPM transport.

## UBCG payload revision 1

Revision 1 replaces the experimental revision 0 group payload. The
public manifest and artifact pin encodings remain unchanged. Immediately
after ASCII UBCG and version 1 (u32le), encode a u32le catalog count equal
to the complete slot count, then for every slot in order:

    modifiers:u32le || framed canonical callable interface

The existing seven table frames and protected UBCO frame follow.
The catalog includes private and public declaration UUIDs, names,
scalar signatures, original visibility and confidentiality. It is
encrypted with the tables and protected code. The public interface
encoding is reused as a canonical representation, not as a visibility
grant. Decode must reject noncanonical encodings, inconsistent module
origins, duplicate identities or names, invalid modifiers, mismatches
with the public manifest or protected slot bitmap, and signatures that
differ from the verified executable table. Public entries must correspond
exactly to public declarations. Recheck local call visibility against
the verified catalog and the common module owner. Revision 0 payloads
are rejected by the revised reference; no implicit fallback.

Private-origin calls targeting protected slots are derived from the
verified instructions and catalog, using caller UUID, instruction
ordinal and target UUID. This map is not published in the clear manifest.
A semantic declaration identifier is not an invocation capability or
a cryptographic recipient. The entire catalog and group still share
one recipient policy; independent per-entity keys, table separation and
selective decryption remain pending.
