# Entity visibility and confidentiality v0 (draft)

## Independent modifier axes

Visibility uses exactly one of public (0x10), private (0x20), protected
(0x40), internal (0x80), or none (default internal). Secret (0x100) is a
separate confidentiality bit, not part of visibility. It may be combined
with any one visibility modifier. It does not alter lexical resolution,
identity, mutability, storage, or dispatch.

Visibility decision rules for a previously selected declaration:

- public: no additional declaration-visibility restriction.
- internal/default: independently established same-module relationship.
- private: independently established owner relationship.
- protected: owner or a proven derivation relationship.

Unknown facts fail closed; protected does not infer inheritance from names.
A visibility success does not imply reachability, runtime rights, or key
possession. The reference decision function is implemented; full enforcement
in nominal resolution, callable lowering, export policy and binary metadata
remains pending. Frame bindings currently reject secret until their storage
protection is specified. No executable format change is implied.

## Confidential entity contract

Secret requires encrypted authenticated content rather than an extra
visibility restriction. A public secret function may disclose its identity
and calling interface, but not its implementation. Nonpublic metadata must
also respect its declaration visibility. Define the clear interface and
protected payload separately for each declaration kind. Do not expose source,
AST, constants, debug information or native code that reveals protected
implementation through parallel metadata or cached artifacts.

The current clear module producers, source compilation and managed
reference path reject secret declarations. Current UBCM readers reject
explicit secret flags in clear AST and indexed type rows. These are transition
guards, not cryptographic evidence. Syntax-only parsing is allowed in a
trusted authoring environment.

## Candidate protected envelope (not yet a wire standard)

Use an independently generated symmetric content-encryption key per entity.
An authenticated envelope binds its semantic identity, interface digest,
exact content format/version, suite, key policy and recipient key identifiers
using an unambiguous canonical encoding as associated data. Encrypt code and
associated confidential metadata with AES-256-GCM or a subsequently admitted
AEAD suite. Nonces must be unique per encryption key; never reuse a key/nonce
pair. Authentication and strict resource limits precede decoding.

A dual-recipient ML-KEM protection policy requires two independent
encapsulation secrets, one for a device-bound recipient and one for an
independent authorizing recipient. Use a reviewed domain-separated combiner
and KDF to wrap the content key so both decapsulations are necessary.
Do not concatenate ciphertexts and treat them as a key; do not create two
independent wraps each capable of recovering the same content key (that would
be OR rather than AND). Bind both recipient identities, roles, encapsulations,
suite, policy and entity identity to the authenticated key-wrapping transcript.
Exact encoding, combiner, algorithm parameters and test vectors require
review before admission. ML-KEM does not authenticate the publisher:
publisher signature or an independently authenticated expected envelope
identity remains necessary.

A hardware profile selects a TPM-backed key only if platform support and
policy can be established. Attestation must bind the platform state and the
session that obtains the authorization contribution; sealing is not a
substitute for a protected execution environment. A TPM protects keys, not
plaintext instructions exposed to an untrusted host after decryption.
Confidential execution against the host additionally requires a suitable
TEE, verified measurement and protected memory path; side channels and
information leaked by allowed invocation are separate risks. No software
fallback may silently weaken an explicitly required hardware policy.

Linking may resolve public interface references before decryption, but
cannot relocate opaque ciphertext. Authorized protected relocation requires
decryption/authentication, independent verifier admission and re-protection
of any emitted artifact. Do not serialize decrypted UBCO or UBCM to an
ordinary output path. Runtime invocation is a distinct capability from
access to plaintext or possession of a decapsulation key.

Semantic identity is independent of key rotation, recipient selection and
ciphertext randomness. Artifact/envelope identity must bind the exact
ciphertext and authenticated policy; a plaintext digest can itself reveal
low-entropy protected content and must not automatically be public.

## Pending

Canonical envelope and protected metadata encoding, authenticated publisher
binding, independent reference cryptographic tests, provider interfaces,
TPM policy/attestation, protected relocation, verifier and runtime admission,
debug/cache policy, secret data layouts and revocation/rotation semantics.
No protected profile is admitted yet.
