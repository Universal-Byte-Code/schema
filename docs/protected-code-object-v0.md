# Protected UBCO v0 (experimental)

UBCE may carry a complete UBCO v0 code object. Ordinary executable admission
must not interpret UBCE as UBCM. The protected object facade accepts externally
authenticated identity and contract pins, not untrusted metadata from the
envelope.

## Context encoding

All hash operations here use SHA-256. The identity digest is the hash of:

    ASCII "UBYTEC-UBCO-SECRET-IDENTITY-V0" || 00 ||
    framed_authority || framed_module || framed_version ||
    declaration_uuid_ascii[32] ||
    interface_digest[32] || table_context_digest[32]

Each framed string is its UTF-8 byte length (u32le) followed by its exact
UTF-8 bytes. Strings must be nonblank, already NFC, no more than 1024
UTF-16 code units or 4096 UTF-8 bytes. The normalized declaration UUID
must be RFC-variant UUIDv8, encoded as 32 lowercase ASCII hex characters
without separators. The external interface and table contract digests
are exact 32-byte pins; their underlying canonical contracts and semantic
verification are not defined here. The table pin includes the contract
for all non-opcode coordinates, which must not change on rebinding.

The entity context input to ConfidentialProtectionContext is:

    SHA256(ASCII "UBYTEC-UBCO-SECRET-CONTEXT-V0" || 00 ||
           identity_digest[32] || UBCO_source_link_digest[32])

The link digest is the existing UBCO ContextDigest, derived from the
exact extension binding section using its existing domain separator.
ConfidentialProtectionContext additionally binds the profile and ordered
recipient keys. Identity is independent of the link allocation, recipient
key and randomized encryption. No plaintext hash is exposed as the
artifact identity.

## Operations

Seal encodes a structured UBCO in the selected source context and encrypts
that complete encoding. Validate authenticates the externally pinned UBCE
and validates UBCO framing, typed fixed instruction canonical encoding,
source context and extension references. It returns no plaintext. This
does not verify executable operand semantics, table compatibility or
authority to execute.

Rebind requires separate trusted-host authorization of the exact source
artifact digest and both protection context digests, in addition to the
two decapsulation authorizations. The output retains the same semantic
identity, table and interface pins, recipient identities and profile.
No downgrade or implicit key rotation is performed.

Decode and re-encode the UBCO in the target link, rejecting a changed
registry snapshot or any changed manifest identity of a referenced
package. Local instruction identities remain local; their package index
is recomputed. Effective addresses resolve through the source package and
local identity to the target effective address. Absolute references cannot
change effective address. Non-opcode table coordinates and operands remain
unchanged. Preserve the UBCO per-function coordinate rules. This operation
does not generate a linked executable image or instruction layout map.

Re-encrypt the resulting UBCO immediately under the target context using
fresh KEM contributions and content key. The result is a new artifact;
its exact digest must be independently authenticated before use. The
facade clears the top-level plaintext byte buffers on every exit. The
managed object decoder, serializer and other platform buffers may retain
plaintext copies; this is not a confidential execution environment or a
secure-erasure guarantee. Trusted host/authoring code may still access the
lower-level envelope API. No filesystem writes are performed by this facade.

Pending: canonical entity/interface/table contract construction and
verification; extraction of secret source declarations; confidential data
and debug metadata; protected UBCM composition, full executable verification
and runtime admission; trusted hardware transport, TEE and lifetime policy.
