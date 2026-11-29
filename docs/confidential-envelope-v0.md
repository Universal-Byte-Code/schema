# UBCE confidential object envelope v0 (experimental)

UBCE is a non-executable envelope carrying opaque confidential object bytes.
The reference implementation is a symmetric envelope primitive fed by
external KEM contributions; it is not an ML-KEM implementation, TPM
attestation, a publisher signature or an execution admission boundary.
Suite 1 is experimental, pending cryptographic review and independent vectors.

## Wire format

Integers are unsigned little endian. Byte arrays have the exact lengths
shown; no optional fields or trailing bytes. The header is 2312 bytes.

| Offset | Bytes | Field |
|---:|---:|---|
| 0 | 4 | ASCII UBCE |
| 4 | 4 | version 0 |
| 8 | 4 | suite 1 |
| 12 | 32 | expected context digest |
| 44 | 32 | device recipient key ID |
| 76 | 32 | authorizing recipient key ID |
| 108 | 1088 | device ML-KEM-768 encapsulation |
| 1196 | 1088 | authorizing ML-KEM-768 encapsulation |
| 2284 | 12 | key wrap nonce |
| 2296 | 12 | content nonce |
| 2308 | 4 | plaintext/ciphertext length L (1..16777216) |
| 2312 | 32 | encrypted content key |
| 2344 | 16 | key wrap GCM tag |
| 2360 | L | content ciphertext |
| 2360+L | 16 | content GCM tag |

Context digest is supplied by an independently trusted context. The
eventual canonical context must bind complete entity identity, interface,
content format/version and required protection policy. That encoding is
not defined here. Key IDs are externally pinned 32-byte identities and must
differ. The future provider contract must define their derivation from
authenticated public key identity and role. No identity is inferred from a
display name. Equal encapsulations and equal contributions are rejected;
these checks alone do not prove independent key ownership or hardware.

## Symmetric construction

Let H be the exact header bytes. The sender obtains two independent
32-byte ML-KEM-768 shared secrets, S_device and S_authority. The reference
API accepts these bytes from the caller; caller owns and erases them.

    wrap_key = HKDF-SHA256(
        IKM  = S_device || S_authority,
        salt = SHA256(H),
        info = ASCII "UBYTEC-UBCE-DUAL-WRAP-V0",
        L    = 32)

Generate a fresh random 32-byte content key and two random 12-byte nonces
using a CSPRNG for each seal operation. AES-256-GCM with a 16-byte tag
encrypts the content key under wrap_key with the wrap nonce and H as AAD.
AES-256-GCM under the content key encrypts the payload with the content
nonce and H as AAD. These are separate keys and purposes. Re-encrypting
the same semantic object does not produce deterministic ciphertext.
The exact artifact digest is SHA256(all envelope bytes), not the semantic
identity. There is no publicly embedded plaintext digest.

This fixed-order HKDF construction is a candidate dual-contribution
combiner, not a formally validated robust multi-KEM construction. The
caller must provide independent, correctly generated KEM outputs. No
adversarial-provider or chosen-key security claim is made.

## Open

Before invoking any decapsulation provider, snapshot the bounded input,
compare its full SHA-256 against an independently authenticated expected
digest, and validate header/version/suite, exact lengths, expected context
and ordered key IDs. An envelope must not authenticate its own digest.
Only then request the two contributions for their exact encapsulations.
Authenticate the key wrap before decrypting and authenticating the content.
Never return plaintext on tag failure. Temporary secret buffers are cleared
on normal and exceptional paths on a best-effort basis. The returned
plaintext is owned by the trusted caller, which must erase it after use.
Managed memory and OS copies are not guaranteed confidential.

No callback proves a TPM policy, attestation or independent authorization.
Do not use synthetic secrets outside tests. A future provider layer must
establish these properties independently and reject unsupported hardware
without fallback. The envelope is opaque to ordinary UBCM readers.
Do not treat successful decryption as proof of bytecode validity or
authorization to execute. UBCE currently accepts opaque bytes, not a
validated UBCO object; protected decode, relocation, verification,
reencryption and lifetime policy remain separate work.

## Provider facade and policy binding

The reference provider facade uses exact 1184-byte raw ML-KEM-768 public
keys. An authenticated key is selected by the host; the length check is
not full ML-KEM public key validation. Its key identity is

    SHA256(ASCII "UBYTEC-UBCE-MLKEM768-KEY-V0" || 00 || raw_public_key)

The role is not part of this key identity, so the same key cannot be
presented as two independent recipients simply by changing its role.
Ordered roles are bound separately. The facade derives the UBCE context
digest as

    SHA256(ASCII "UBYTEC-UBCE-POLICY-V0" || 00 ||
           entity_context_digest[32] || profile:u32le ||
           device_key_id[32] || authority_key_id[32])

The entity context digest remains an independently supplied pin; its
canonical encoding is pending. Profile values are 1 SoftwareDual,
2 TpmDual, 3 AttestedTpmDual. Unknown profiles are rejected. The reference
facade does not prove TPM backing or verify attestation.

The sender interface provides public-key encapsulation only. The receiver
interface performs decapsulation with a request identifying role, profile,
recipient key, policy digest, and exact expected envelope digest. The
trusted host authorization callback receives that request and the selected
provider instance. Both operations must be authorized before either
decapsulation is called, after the primitive validates the artifact pin
and exact context. False or exceptional authorization fails closed.
No alternative provider or lower policy is selected on failure. The host
must establish independent key custody, hardware and attestation facts,
session binding and key usage rights; accepting a provider's own claim
is insufficient. The authorization callback is a trust boundary, not
evidence by itself. Actual provider enforcement and revocation are pending.

Encapsulation outputs and decapsulation secrets transfer ownership of new
buffers to the facade. It clears shared secret arrays on success and
failure, including failure of the second encapsulation. Public key and
digest accessors return copies. The host is responsible for protecting
other provider/OS copies and the returned plaintext. Test doubles exercise
these contracts but are not real ML-KEM implementations.

## Optional software reference adapter

The .NET 9 reference implementation has a separate optional
Ubytec.Crypto.Software project referencing BouncyCastle.Cryptography
2.7.0. The core does not reference this project or the crypto package.
The adapter uses the library's FIPS 203 ML-KEM-768 implementation for
raw public-key import, encapsulation and decapsulation. Ephemeral key
generation uses a fresh 64-byte random seed; the adapter clears its
temporary seed and transferred secret buffers on failure. Disposing
the software key prevents subsequent use, but does not guarantee
erasure of private-key copies in managed/library memory.

The software device provider rejects TpmDual and AttestedTpmDual even
if the external authorizer allows the request. A software authority
recipient can participate in those profiles with a separately admitted
hardware device provider. Software key possession is not proof of
independent custody, trusted hardware, or attestation. External
authorization and artifact pinning remain mandatory. The tests include
real two-key round trips, wrong keys, hardware downgrade rejection and
disposed key rejection. These are interoperability smoke tests, not
independent FIPS 203 known-answer validation or cryptographic audit.
No protected execution is admitted by this adapter.

## TPM device adapter (experimental)

The optional Ubytec.Crypto.Tpm project contains a device-role ML-KEM-768
adapter and a trusted platform transport interface. It does not include
a TPM command driver or assert that a device is genuine. TPM 2.0 Library
v185 includes KEM commands; availability is a capability question, not
a consequence of the TPM 2.0 label.

An independently authenticated enrollment pins the exact raw public key,
SHA-256 TPM Name and Qualified Name (34 bytes each, including the big-endian
algorithm selector 000b), and a nonzero 32-byte authorization-policy
digest. A transient or persistent handle is not an identity. The transport
must obtain and authenticate the actual public area, validate the Name
against it, establish its qualified identity and check key attributes.
The adapter requires fixedTPM, fixedParent, sensitiveDataOrigin,
decapsulation suitability and a policy-only authorization configuration.
These checks do not replace independent enrollment, genuine hardware
verification, or trust in the transport.

The adapter discovers support for ML-KEM-768, decapsulation and a protected
response path both at construction and before each operation. It matches
the enrolled public area before forwarding an exact request. The
DecapsulatePinned transport operation must bind selection of the enrolled
object to execution of the authorized TPM command, including command
authorization, session integrity and response confidentiality. A preceding
ReadPublic is not sufficient to prevent handle substitution. No downgrade,
software fallback or acceptance of an unprotected response is permitted.
The transport returns a fresh owned 32-byte shared secret; the envelope
facade clears it after use.

The adapter accepts only the Device role and TpmDual profile; it explicitly
rejects AttestedTpmDual until a verifier binds fresh evidence, expected
measurements, enrolled identity and the authorization session. A caller
assertion or boolean claiming attestation is not sufficient. The separate
authority contribution remains mandatory. A platform transport, physical
TPM integration tests, attestation verification and protection of plaintext
during execution are still pending. Transport test doubles establish
control-flow and failure behavior only, not hardware guarantees.

## Attested device profile: quote verification v0

The separate TpmAttestedMlKem768Device adapter accepts only the Device role
and AttestedTpmDual. The ordinary device adapter still rejects that profile.
An independent enrollment must associate the trusted AK, the enrolled KEM
object and the same physical platform. A quote does not establish that
association by itself.

The reference quote policy is deliberately narrow: a pinned ECDSA P-256 AK
SPKI, exact SHA-256 qualified signer Name, one SHA-256 PCR bank with a
nonempty three-byte selection mask, and an independently pinned 32-byte
digest of selected PCR values in TPM quote order. The verifier reads raw
TPMS_ATTEST (without an outer TPM2B), requires TPM_GENERATED_VALUE and
TPM_ST_ATTEST_QUOTE, exact qualifying data, safe clock flag, exact PCR
selection and digest, and no trailing bytes. It verifies TPMT_SIGNATURE
ECDSA/SHA-256 over the exact TPMS_ATTEST bytes using the enrolled AK.
Scalar encodings are bounded to 1..32 bytes. This policy does not validate
an event log, certificate chain, firmware version or monotonic clock state.

For each open, start a new trusted transport session and obtain its
32-byte session binding. Generate a fresh random 32-byte nonce. The
quote qualifying data is SHA-256 over the following exact concatenation:

    ASCII "UBYTEC-UBCE-TPM-QUOTE-V0" || 00 ||
    nonce[32] || session_binding[32] ||
    policy_context_digest[32] || envelope_digest[32] ||
    KEM_recipient_key_id[32] || KEM_Name[34] ||
    KEM_Qualified_Name[34] || KEM_authPolicy[32] ||
    SHA256(KEM_ciphertext)[32]

The adapter verifies the quote against this exact challenge and rechecks
the session binding before requesting decapsulation on the same session.
A replayed quote, changed binding, wrong PCR policy or bad signature
must not reach decapsulation. Dispose the session on every path.

The transport must derive its binding from an actual authenticated
single-use session, prevent object substitution, enforce authorization
and measured-state policy at command execution (including PCR changes),
and protect the response. It must not rely solely on the earlier quote.
The reference does not implement those platform-specific commands.
No guest-selected transport, unverifiable self-report or software
fallback constitutes physical attestation. The test transport uses
software-generated signed quote fixtures to exercise verification and
replay rejection; it is not evidence of genuine TPM or TEE execution.
