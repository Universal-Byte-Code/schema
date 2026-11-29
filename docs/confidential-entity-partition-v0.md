# Independent confidential entity partitioning v0 (experimental)

ConfidentialEntityPartitioner is a trusted offline transformation of an
authenticated UBCG revision 1 group. It opens and verifies the entire
source group once. The caller explicitly selects a directory policy and
a recipient policy for each protected declaration, based on its verified
semantic interface. Distinct authority key identities are required for
all protected entities and the directory. Device keys may be shared;
the sets of authority and device keys must be disjoint. This check does
not prove independently administered custody. This is an authoring
operation, not a guest capability or implicit permission to repackage.

## Directory and entity bodies

The in-memory partitioned package retains the exact source artifact pin,
public manifest, encrypted directory and a sorted map of protected
slot to encrypted body. It does not retain the original group envelope.
The directory UBCE contains UBCD: ASCII UBCD, version 0 (u32le),
catalog count (u32le), the same modifier/interface records as UBCG
revision 1, and a framed canonical DirectOnly UBCM verifier template.
Frames use a u32le length followed by exact bytes. The template retains
ordinary code, shared indexed tables and function signatures, but every
protected body is replaced by exactly one operand-free TRAP. The typed
codec recomputes function offsets and lengths. Private frame layouts and
types remain in the common encrypted directory; separate local table
spaces are not yet implemented.

Each protected body is independently encoded as a one-function UBCO
with fixed typed instructions in the original shared coordinates, then
sealed in a separate UBCE. No plaintext body digest is published.
The directory reveals private catalog information only to its authorized
holder. The outer package reveals protected slot numbers and envelope
sizes. Clear code is retained inside the directory template; this
initial in-memory partition package is not a distribution wire format.

## Context and artifact identity

All hashes are SHA-256. The entity-context digest passed to the existing
ConfidentialProtectionContext is the hash of the following concatenation:

    ASCII "UBYTEC-PARTITIONED-CONTEXT-V0" || NUL ||
    source_artifact_pin[32] || SHA256(public_manifest)[32] ||
    UBCO_link_digest[32] || kind:u8 ||
    (for kind 1 only: slot:u32le || SHA256(directory_envelope)[32])

Kind 0 is the directory; kind 1 is a body. The existing protection
context additionally binds profile and ordered recipient keys.
A body cannot be moved to another slot or directory without resealing.
Changing directory ciphertext requires resealing associated bodies.

The exact artifact identity is the hash of:

    ASCII "UBYTEC-PARTITIONED-ARTIFACT-V0" || NUL ||
    source_artifact_pin[32] || SHA256(public_manifest)[32] ||
    SHA256(directory_envelope)[32] || body_count:u32le ||
    repeated (slot:u32le || SHA256(body_envelope)[32])

Body entries are in increasing slot order. Independently authenticate
this artifact pin before opening either envelope.

## Selective verification

ValidateEntity takes the expected artifact digest, selected slot,
expected semantic declaration UUID, trusted extension link, and the
directory and selected entity's two-provider opening policies. It opens
only the directory, validates catalog framing, unique declaration IDs,
protected slot map, selected declaration ID, template DirectOnly
verification, flat topology, and TRAP-only protected slots. The
selected function signature must match the catalog. Then open only
the selected body, decode exactly one fixed typed UBCO function,
replace its stub and re-encode the private template. Require raw
DirectOnly verification of the reconstructed image. Other protected
bodies remain unopened; references to their slots have preserved
signatures but cannot execute their actual implementations.

This verifies one body in a pinned partition context, not the full
original module's runtime behavior. The source catalog and source
visibility were independently checked during repartitioning; this
profile relies on an authenticated output from that trusted authoring
operation. No executable image or plaintext is returned. No selective
runtime dispatch, activation-bound key lifetime, dynamic revocation,
direct partitioned source lowering, package wire codec, private
per-entity table isolation, or TEE guarantee is supplied. Managed
decoders and streams may retain plaintext copies despite best-effort
clearing of principal buffers.

## Invocation-scoped selective admission

The trusted host ConfidentialPartitionSupervisor pins the partitioned
artifact, extension link, directory opening policy and a resolver for
individual entity opening policies. Issue produces an opaque one-shot
capability bound to that supervisor instance, one semantic entry UUID,
and a bounded immutable set of exact (caller UUID, instruction ordinal,
target UUID) grants. Entry must resolve to a public zero-argument
declaration. A protected entry requires separate explicit permission.

After authenticating and opening the directory, verify the complete
catalog identities, original visibility flags, slot bitmap, all signatures
and the trap-only protected placeholders. Before body opening, resolve
all grant identities to catalog slots. Every grant target must be
protected; a protected grant caller must also be selected. Select only
the protected entry (if any) and the distinct protected grant targets.
The trusted host resolves their opening policies. Open selected bodies
in slot order and verify the resulting temporary DirectOnly image.
Unselected protected bodies stay encrypted. No policy resolution or
decapsulation is requested for them.

Before execution, validate each grant against an actual local CALL
instruction in the reconstructed image. Invalid grants fail closed.
A grant may select a body that is never reached dynamically; this is
explicit invocation-scoped pre-admission, not reachability-minimal or
activation-lazy decryption. An invalid instruction ordinal can be
detected after the selected body has opened; opening authority remains
separate and mandatory. No grant follows transitively from another.

The existing temporal reference executes one root serially. Its pure
call gate allows ordinary targets and requires both selected-body
membership and an exact site grant for protected targets. Denial traps
before the callee activation is created. Unselected stubs are never
authorized targets. The capability is atomically consumed on attempt;
foreign issuers do not consume it. The supervisor returns only status
and optional scalar result, not the reconstructed image or trace.
The outer plaintext directory, decoded body byte buffers and temporary
image are cleared best effort. Decoded managed objects and internal
runtime copies are not guaranteed erased. No hardware isolation,
activation-bound loading or release, or mid-run revocation is claimed.
The prior ValidateEntity operation uses the same selected-image
verification path with a single selection and no execution.

## Activation-lazy residence (managed reference)

InvokeLazy is a separate one-shot invocation mode. The existing eager
selected-image Invoke remains available. Verify and open the directory
first with no selected bodies. Resolve grant UUIDs to exact slot pairs,
and retain the immutable instruction ordinal permissions. An unused
grant need not identify a real instruction: it has no effect unless
the exact admitted instruction is actually encountered. Unknown
declaration identities and nonprotected grant targets are rejected.
No protected body is opened simply because a grant exists.

The serial temporal reference initially builds directory plans, including
TRAP placeholders for protected slots. A protected public root requires
explicit entry authorization and opens at root admission. For a CALL,
preparation checks the exact caller, ordinal and target against the
immutable grant set and uses only the directory signature for the
pending continuation. It performs no provider calls. Commit-time frame
creation acquires a residence for the target. If absent, authenticate
and decrypt just that body, reconstruct a private one-body verifier
image with other protected bodies still replaced by TRAP, verify it,
build the real execution plan and register a distinct loaded-instance
identity. Require the plan signature and binding types to match the
directory. Clear the temporary image after registration. A provider
or verification failure fails the session; no successful outcome or
fabricated unwind is published.

Each activation holds the identity of its actual resident instance,
not the directory placeholder. Overlapping activations of the same
slot share the resident plan and increment its reference count.
Normal return or abort closes the activation before decrementing
the count. At zero, unload the inactive identity and remove the
plan from the residence map. A later activation reopens the entity
with a fresh loaded-instance identity. No implicit key caching or
reuse across invocations. On exceptional session failure, drop
resident plans without claiming normal lifecycle completion.
The managed reference zeroes principal image buffers and resident
PUSH immediate arrays on release where available; other managed
copies, traces, decoder objects and host memory are not guaranteed
erased. This is not a hardware-enforced confidential execution
environment. No parallel lazy admission or mid-run revocation is
supported. A resident entity does not reauthorize every recursive
activation; a subsequent residence must obtain opening authorization
again. Only status and optional scalar result leave the supervisor.

## Logical-round revocation (serial lazy mode)

Trusted host InvokeLazy optionally receives a bounded snapshot of at most
4096 ConfidentialRevocation records (declaration UUID, effective round,
kind flags). Resolve each UUID against the authenticated directory;
only protected declarations are accepted. Unknown/zero flags fail closed.
The snapshot is immutable during execution. For each entity and flag,
the earliest effective round wins. Revocations are monotonic within this
invocation and are active at rounds greater than or equal to the specified
round. Round zero is root admission; round one is the first coordinator
frontier. The policy is scoped to the pinned invocation and not a durable
global revocation list.

* NewActivations (1): deny new entry/call even if the body is resident.
  Existing activations may complete.
* NewResidences (2): deny acquisition when no residence exists. Existing
  residents can still be entered under otherwise valid invocation grants.
  After the last retirement, reopening is prohibited.
* AbortActive (4): deny new activations and revoke existing activations.
  At the next applicable coordinator frontier, if any live frame in the
  context belongs to the revoked declaration, abort the entire context,
  including suspended callers and descendants. This conservative unwind
  does not deliver a partial return value. Already admitted but not yet
  entered frames first publish their Enter boundary, then abort before
  executing any guest instruction.

A root denied at round zero returns Revoked without opening its body.
A denied CALL produces the normal ConfidentialInvocationDenied trap,
before opening a body or creating a callee. Commit rechecks admission
against the same logical round. Active revocation publishes a distinct
ConfidentialRevocation coordinator effect (value: revoked function slot)
rather than inventing an instruction occurrence or charging fuel. The
normal abort path closes scopes and retires activations/residences in
LIFO order. If more than one live frame is revoked at the same frontier,
the innermost matching frame identifies the effect. The supervisor
returns Revoked for this outcome, with no scalar result or trace.

The schedule is evaluated at logical turn boundaries, not at arbitrary
points within an instruction quantum. No external mid-run mutation,
physical clock deadline, parallel lazy admission or asynchronous key
provider interruption is implied. The host must supply the same schedule
and quantum for replay. Live revocation input through a trusted coordinator
journal and cross-session persistent revocation remain pending.

## External revocation admission

The optional trusted host externalRevocations callback is polled by the
serial session owner between committed rounds, with the next logical
round as its argument. It returns an ordered batch of semantic declaration
UUID and revocation flags. This is a synchronous boundary-input surface,
not a thread-safe asynchronous callback into a running turn. A host may
drain its own authenticated request queue at this boundary, establishing
the order explicitly. Only protected catalog identities and valid nonzero
flags are accepted; at most 4096 external requests per invocation.
No callback receives plaintext, private execution traces or providers.

Resolve the entire batch against the authenticated directory before
queuing it. Each request becomes a PortableJournalEntry of kind
RevokeConfidential, with the next consecutive journal ordinal and next
logical round. Value is the slot in bits 0–31 and revocation flags in
bits 32–39, with all higher bits zero. This coordinate is meaningful only
in the pinned invocation domain. A coordinator without a configured
confidential domain, or with an unknown protected slot, rejects the
admission. The usual journal order and resource limits apply.

Before preparing the frontier, the coordinator admits these entries in
journal order, publishes ConfidentialRevokeAdmission on the supervisor
context (Value = packed request, Auxiliary = journal ordinal), then
updates its monotonic revocation policy. The existing scheduled policy
and newly admitted flags compose by earliest effective round. No
worker changes policy, polls the host, or opens a key speculatively.
Active abort uses the existing ConfidentialRevocation context effect
and orderly unwind; admission denials keep the normal trap behavior.

The coordinator snapshot retains the admitted journal and effects.
Reproducing the same ordered inputs at the same boundaries with the same
artifact and initial policy is required for deterministic replay. This
does not yet expose a confidential supervisor replay/export API or
provide durable cross-session revocation state. A request arriving
during a round is not effective until a subsequent admitted boundary;
a synchronous provider call is not interrupted. External input does
not precede round-zero root admission, which remains controlled by the
initial schedule and explicit entry authorization.

## In-process confidential authority replay

RecordLazy uses the same lazy executor and admission path as InvokeLazy,
but returns a trusted-host-only ConfidentialReplayReceipt alongside the
ordinary result. ReplayLazy requires a newly issued, unspent capability
from the receiving supervisor. The receipt is not an invocation grant,
credential, key cache, or durable authenticated interchange format.

The receipt commits to the exact partitioned artifact pin, extension
link digest, root declaration, protected-root permission, invocation
grant set (sorted by caller UUID, instruction ordinal and target UUID),
initial revocation records (sorted by declaration UUID, round and flags),
quantum and all reference resource limits. The configuration digest is
SHA-256 of the reference implementation's UTF-8 JSON representation
with domain UBYTEC-CONFIDENTIAL-LAZY-REPLAY-V0. This is a version-local
encoding, not a portable canonical ABI. Configuration mismatches reject
before directory/body opening. Replay still consumes the fresh
capability on an actual invocation attempt.

The receipt retains the admitted coordinator journal, not unadmitted
future host input. During replay, no live external authority callback
is used. Entries are supplied at their recorded logical rounds and in
consecutive ordinal order, validating the kind and protected slot.
The coordinator admits them through its ordinary journal mechanism.
Unconsumed or different journal entries fail closed. Initial round-zero
entry denial has a null runtime snapshot and an empty journal.

Replay reexecutes the real selected bodies under the current directory
and entity authorization policies. Successful historical decryption
does not waive a present-day provider or authorization failure. The
receipt's outcome commitment is SHA-256 of UTF-8 JSON of the normalized
coordinator snapshot and scalar invocation result. Replay must match the
entire committed journal and this outcome commitment, not just the
returned value. The coordinator snapshot uses session-local ordinals
rather than the random session UUID. Receipt internals are not exposed
by the ordinary guest result API. This does not provide side-channel
protection or guaranteed erasure of managed copies; receipt commitments
and journal information must be treated as sensitive trusted-host data.

No persistent receipt codec, signature/MAC, rollback protection,
cross-version compatibility, durable revocation service, or replay of
external cryptographic provider effects is implied. This API is an
in-process semantic replay reference; a future durable format requires
an authenticated confidential transcript and explicit authority policy.

## Cross-session authority checkpoints (UBCA v0)

The host may configure an IConfidentialAuthorityStore on the partition
supervisor. The store must return the latest authenticated checkpoint
for the exact artifact, or fail closed. It is a trusted external
authority, not a guest argument. Each invocation reads the store anew;
already issued but unused capabilities do not bypass current policy.
If no store is configured, authority remains invocation-local as before.
A deployment requiring persistent revocation must mandate this store
for all entry paths and deny bypass by alternate supervisors/providers.

The canonical checkpoint is a bounded binary representation:

    magic "UBCA" (4 bytes)
    version u32le = 0
    partition artifact digest (32 bytes)
    revision u64le
    predecessor checkpoint SHA-256 (32 bytes)
    entry count u32le (at most 4096)
    entries in increasing UUID order:
      declaration UUID (16 bytes, RFC/network byte order)
      revocation flags u8 (nonzero subset of 1|2|4)

No trailing bytes. Genesis has revision zero, no entries and an all-zero
predecessor. Non-genesis has a nonzero predecessor, nonempty entries
and revision at least entry count. Declaration IDs must be nonempty
and unique. Import verifies an independently authenticated expected
current digest and artifact pin, structural constraints and canonical
re-encoding. The checkpoint digest is SHA-256 of the full encoding;
it is not a signature or a confidentiality mechanism.

Revoke constructs a successor with the OR of the previous and requested
flags for one declaration, revision incremented by one and predecessor
equal to the previous checkpoint digest. An already effective request
returns the same checkpoint. No removal or restoration operation is
defined. Trusted host policy must validate the target against the
artifact and atomically publish its new current checkpoint. Concurrent
writers require compare-and-swap or equivalent serialization. The
latest trusted digest must be anchored independently of the checkpoint
bytes; a stale file and stale pin together can otherwise be replayed.
Neither the chain link nor the revision alone proves freshness or
validity of all historical transitions.

A lazy session merges the latest checkpoint's restrictions at round
zero with its invocation-local schedule. Eager admission validates the
checkpoint and rejects any blocked selected body before requesting
body providers. Replay configuration domain changes to
UBYTEC-CONFIDENTIAL-LAZY-REPLAY-V1 and includes the exact checkpoint
digest (or null if unconfigured). A receipt recorded under a different
checkpoint is rejected before opening the directory. Replay still
requires fresh capability and cryptographic authorizations.

The checkpoint is scoped to one exact partition artifact, not to all
versions or independently repackaged artifacts sharing declaration
UUIDs. Store updates during a session are not automatically observed;
the existing external journal mechanism remains the in-session input
surface. Durable store/CAS implementation, independently trusted
anti-rollback anchoring, secure checkpoint storage, cross-artifact
policy migration and mandatory deployment-wide enforcement are pending.
Private declaration UUIDs are sensitive metadata; the UBCA encoding
must remain within the trusted authority boundary.

## Transactional authority store and current-digest anchor

The hosted reference ConfidentialFileAuthorityStore stores immutable
canonical UBCA checkpoints in a trusted directory named by uppercase
hexadecimal SHA-256 with suffix .ubca. It implements the supervisor's
IConfidentialAuthorityStore read interface. IConfidentialAuthorityAnchor
is a separate trusted current-digest register, scoped by artifact pin.
Read, explicit TryInitialize and TryCompareExchange must be linearizable
with respect to each other. An anchor is not an independent source of
declaration membership or invocation authority.

ProvisionGenesis explicitly stages the genesis blob then attempts to
initialize the register only if absent. Never initialize implicitly on
read, failure, or missing checkpoint. Provisioning is privileged and
must not be used to recover a deleted or rolled-back anchor.

TryRevoke accepts an expected digest, declaration UUID and revocation
flags. A stale expected digest returns false. Otherwise read and verify
the exact anchored checkpoint, construct its monotonic successor using
Revoke, and stage the canonical bytes before publishing the new digest
with CAS. The store never accepts an arbitrary proposed successor.
The caller must authenticate the request and validate declaration
membership against the pinned artifact. An already effective request
is a no-op CAS, not a new revision. Concurrent losers must reread
and retry against the new current state; no implicit last-writer-wins
or unconditional replacement. Losing staged candidates remain on disk.
No garbage collection of historical or orphan blobs is provided.

Each file is written to a unique same-directory temporary file, flushed
with Flush(true), then moved into its destination. Immutable checkpoint
publication never overwrites an existing blob; existing content must
be verified. The current digest is published only after the selected
blob is staged and verified. Reads are bounded and fail closed on
missing, malformed or corrupted anchored content. No fallback to a
prior revision or unanchored candidate is permitted.

ConfidentialLocalFileAuthorityAnchor is a cooperative local-filesystem
reference implementation: one 32-byte .current file per artifact
and a stable .current.lock file held with exclusive file sharing,
plus process-local serialization. Contention across processes may
fail with an I/O error; callers can retry after rereading authority.
Lock files must never be removed during operation. Register replacement
uses a flushed temporary file and same-directory move under the lease.
The reference assumes trusted paths, OS permissions, cooperating
processes and local filesystem semantics. It does not protect against
hostile writers, symlink/path replacement, directory rollback, or
restoration of both blobs and register. No directory fsync/power-loss
atomicity or multi-process crash-recovery guarantee has been established.
If publication fails ambiguously, reread the current register; do not
assume that an exception proves the old state remains current.
A separately protected monotonic anchor is required for strong
anti-rollback, and checkpoint storage itself contains sensitive UUIDs
in plaintext. The filesystem backend is not a TEE or encrypted store.

## Optional TPM NV EXTEND authority anchor

TpmExtendAuthorityAnchor implements IConfidentialAuthorityAnchor using
one independently enrolled initialized SHA-256 NV EXTEND index per exact
artifact. It deliberately avoids a counter-plus-digest two-write protocol.
Enrollment pins the artifact digest, initialized NV Name (including
WRITTEN), nonzero authorization policy digest and nonzero initial root.
The transport must authenticate the physical TPM and provisioning epoch,
verify SHA-256 EXTEND semantics, non-orderly persistence, policy-only
writes and deployment protection against deletion, clear, replacement
and redefinition. ResetProtected is a transport assurance, not an NV
attribute or proof in itself. Enrollment must not be regenerated from
untrusted disk or reset state. TPM clear or privileged reprovisioning
outside that threat model requires independent recovery policy.

Acquire returns an exclusive trusted transport lease covering READ and
EXTEND across all writers, including separate processes. Every command
must verify the enrolled object/session and response integrity. TPM
NV_Extend is not a compare-and-swap instruction: the lease and exclusive
write authorization are essential. No hardware command transport is
supplied by this adapter.

For old root R and successor UBCA digest C define the 64-byte record
M = R || C and the 32-byte input:

    D = SHA256(ASCII "UBYTEC-TPM-AUTHORITY-EXTEND-V0" || NUL
               || artifact_digest || M)
    Rnext = SHA256(R || D)

Stage and reread M under filename uppercase_hex(Rnext).nvmap before
extending with exactly D; the existing UBCA store already stages the
checkpoint. Read the authenticated TPM root after successful extension
and require Rnext. The first publication from the enrolled baseline
accepts only the canonical genesis digest. No implicit initialization.
An already initialized root must resolve successfully; no reset or
fallback on missing mapping. A no-op CAS does not extend. A stale
expected digest returns false. The low-level anchor is privileged;
monotonic checkpoint transitions are enforced by the existing
ConfidentialFileAuthorityStore, not arbitrary raw anchor callers.

Resolve only the mapping named by the current TPM root, require exactly
64 bytes and recompute the extension equation. The resulting checkpoint
digest still undergoes the normal UBCA import verification. Historical
maps and staged candidates cannot replace that root. Missing or corrupt
files cause failure, not reversion. A lost command response must be
resolved by rereading the TPM and mapping; never blindly retry an
extend. The local mapping store flushes a temporary file before
same-directory non-overwriting move and verifies existing contents.
Directory persistence, backup/recovery and power-loss behavior remain
deployment obligations. A lost current mapping may deny availability.

Tests use a simulated transport, including failure before extension,
lost response after extension and substitution of a historical mapping.
This is not physical TPM validation, attestation, a hardware-backed
lease implementation, or evidence that a particular TPM supports the
required deployment policy. Strong anti-rollback is conditional on the
trusted physical transport, immutable enrollment and reset protection.

## Canonical partition package transport (UBCP v0)

UBCP is a non-executable distribution container, not a UBCM image.
The bounded reference codec encodes a partition with the following
little-endian framing:

    magic "UBCP" (4 bytes)
    version u32le = 0
    source mixed artifact pin (32 bytes)
    manifest length u32le; manifest bytes
    directory envelope length u32le; UBCE directory bytes
    protected body count u32le
    repeated, strictly increasing protected slot:
      slot u32le
      body envelope length u32le; UBCE body bytes

No trailing bytes, padding, optional fields or alternate encodings.
Maximum package size 64 MiB; maximum manifest size 16 MiB.
Each UBCE frame is bounded by the existing UBCE header and tag overhead
plus its 16 MiB payload limit. Frames must be nonempty. The manifest
retains UBYTEC-UBCG-MANIFEST-V0 framing: 2 through 4096 slots, a flag of
0 and 32-byte clear body digest or flag of 1 for protected, followed by
the public entries in strictly increasing slot order. There must be
both clear and protected slots. Each clear slot must have a public
entry. Canonical public interfaces (bounded to 32 KiB per frame) have
unique UUIDs and names and common authority/module/version.
The body list must cover exactly the manifest's protected slots.

Every UBCE frame is checked for version zero, suite one, exact
length framing, distinct device/authority IDs and distinct KEM
ciphertexts. Authority IDs must be unique across directory and all
bodies, and disjoint from the set of device IDs. These are structural
checks only, not authenticated key provenance or proof of decryption.

Decode owns a copy of the bounded input and requires an independently
trusted 32-byte partition artifact digest. The existing
UBYTEC-PARTITIONED-ARTIFACT-V0 commitment is unchanged; it covers
the source pin, manifest and directory hashes, and sorted protected
slot/envelope hashes. The canonical transport bytes are not themselves
the artifact identity. Decode checks the commitment before returning
a package and never calls a provider. Re-encoding a valid decoded
package yields the exact canonical bytes.

Authorized directory admission also compares the authenticated
catalog to the public manifest: count, protected slot flags, exact
public interface bytes, and the SHA-256 of each clear function's
canonical instruction encoding in the verified directory template.
This check applies to in-memory and decoded packages and precedes
body opening. Import alone does not verify private metadata, AEAD,
extension linkage or executable semantics, grant authority, or prove
publisher authenticity. Those remain separate steps using the existing
directory/body verification and invocation supervisor. The caller must
authenticate the expected digest out of band.

This is a bounded in-memory codec. Streaming/range I/O, independent
per-entity table contexts, direct partitioned source compilation,
signature distribution and compressed package transport are not added.

## Direct partitioned source compilation

ConfidentialEntityPartitioner.Compile accepts source, semantic authority,
extension link, directory policy, per-entity policy selector and
encapsulator. It shares the verified source lowering and original
visibility checks with the mixed module compiler. It does not produce
a UBCG envelope, require an intermediate recipient or call any
decapsulation provider. The trusted source projection remains ephemeral.

For this route the 32-byte source pin is a randomized authoring-origin
identifier, not an independently reconstructible source hash or
evidence of a previous mixed artifact:

    SHA256("UBYTEC-DIRECT-PARTITION-ORIGIN-V0" || NUL
           || random_32_bytes || SHA256(manifest) || link_digest)

The random bytes are freshly generated and not published separately.
This avoids a public unsalted hash of secret source or bytecode.
The repartitioning route instead retains the exact previous UBCG pin.
Both routes share directory/body sealing, check public manifest against
the verified projection, require distinct authority recipients, and
enforce the UBCP aggregate size limit. The existing artifact identity
and wire representation remain unchanged. Fresh builds have fresh
artifact identities; stable semantic declaration UUIDs do not make
authorization checkpoints transferable between builds.

The grouped decoder also checks that each reconstructed function's
canonical instruction extent matches the corresponding original clear
or hidden body extent, preventing reassignment of body boundaries by
inconsistent private function table ranges.

Direct compilation still builds a full verified transient module image
in the trusted compiler. It does not yet provide separate per-entity
private table contexts, physical memory erasure or native isolation.

## Isolated scalar binding layouts (UBCD revision 1, UBCI revision 0)

New partition authoring, including repartitioning a verified UBCG,
uses UBCD version 1. Its directory framing is otherwise unchanged.
Each protected stub has an empty local type-index list and exactly
one TRAP. The template has empty string and constant tables, no
imports/exports, callable slots or extension bindings, and the fixed
scalar type universe below. No secret-specific table membership or
binding count is represented in the directory.

The type universe consists of the supported portable cell primitives
Bool, Char8, Char16, Byte, SByte, UInt16, Int16, UInt32, Int32,
UInt64, Int64, each with None, Const, ReadOnly, and Const|ReadOnly
modifiers, plus the unmodified Void entry. Each has extent one,
absent name and zero reserved bytes. Sort by the canonical indexed
type entry bytes (primitive, little-endian modifiers, remaining fields).
The authoring path remaps every function return/argument/local type
index and explicit RETURN and BLOCK type operand to this universe.
Non-scalar or otherwise unsupported table profiles fail closed.
Immediate constants are part of the encrypted instruction stream;
the current source profile does not emit a separate constant pool.

The public manifest clear body commitments are recomputed from the
normalized clear instruction streams. Repartitioning retains the
source UBCG artifact pin, not its old clear-code coordinate system.
Direct authoring uses the fresh origin commitment over the normalized
manifest. Both paths verify the normalized full image before sealing.

Each protected envelope plaintext is now:

    magic "UBCI" (4 bytes)
    version u32le = 0
    local type index count u32le
    local type indices u32le[count] (binding order)
    UBCO length u32le
    one-function fixed-instruction UBCO bytes

All fields are little-endian; no trailing bytes. Each local index
must identify a non-Void type in the fixed universe. Lengths are
bounded by UBCE payload framing. The selected body restores only
its own local layout and instructions into the verified template.
The full rebuilt image is independently verified before admission.
A lazy resident plan must match the directory's callable argument
types and result, not its private local list; frame and binding
identities are derived from the selected verified resident instance.
Unselected stubs remain empty. The authenticated UBCD version
selects the body decoder, not an unauthenticated magic heuristic:
revision zero retains the legacy UBCO body and original directory
local layout; revision one requires UBCI, including for zero locals.
The outer UBCP wire format and artifact digest construction remain
unchanged. New packages receive new artifact identities.

This is isolation of scalar local layout and instruction payload,
not a general private table format for arbitrary nominal types,
strings, aggregates, or constant pools. Directory opening still
reveals the catalog and signatures. Envelope sizes remain visible;
no padding or side-channel guarantees are claimed. Managed copies
are not guaranteed to be physically erased.

## File-backed UBCP source

ConfidentialPartitionCodec.OpenFile(path, expectedDigest) opens a
caller-owned disposable ConfidentialFilePartitionSource. The wire
format and artifact identity are unchanged. Opening requires a
seekable local file of bounded length and independently trusted
artifact digest. It scans every ciphertext envelope once using
bounded scratch space (64 KiB chunks), validates public framing and
recipient separation using its header, and computes the existing
artifact commitment from the frame hashes. No provider or
decapsulation is invoked. Retain the manifest, source pin, verified
artifact digest, and each directory/body frame's offset, length and
SHA-256 digest; do not retain ciphertext bodies from the initial scan.

The closed ConfidentialPartitionSource hierarchy permits the existing
immutable memory package and verified file source to share supervisor
and codec operations. No arbitrary guest-provided digest or source
implementation is accepted. Subsequent frame reads are serialized on
the retained file handle, bounded to the previously verified length
and offset, and checked against the authenticated frame hash before
the bytes can reach the envelope opener. Changes to file length or
selected frame content fail closed. The file is opened read-only
with read sharing; this is not a guarantee against noncooperating
filesystem writers. The verification of each owned frame is required
even on platforms with stronger file sharing restrictions. Cached
metadata and hashes represent the authenticated snapshot, not a new
claim about all current on-disk bytes. Disposal invalidates reads.

The supervisor opens the directory once per invocation and passes
its authenticated digest to the resident-body admission path. Lazy
execution reads a body only at an authorized residence admission,
and reopens it after the last activation retires; no directory
ciphertext reread is needed per body. Eager selection may still read
multiple selected bodies. The reference decoder retains complete
selected envelopes during opening; the cryptographic layer does not
provide incremental AEAD plaintext release. OS page-cache residency
and managed ciphertext copies are not controlled by this API.

Initial opening is a complete sequential verification scan, not
constant-time random-access authentication. Remote range access
without a full scan requires a separately authenticated frame index
or commitment tree. Streaming encoding and physical memory isolation
remain separate work.

## Multi-context confidential lazy admission

InvokeBatchLazy admits 1 through 128 independently issued, unspent root
capabilities from the same supervisor into one coordinator session.
Admission order determines context creation and result order.
Duplicate token objects, foreign issuers, invalid identities and more
than one million aggregate call grants reject the batch. Each token
is consumed once. If consumption fails partway through, previously
consumed tokens remain spent and no root is admitted. The authenticated
catalog, persistent authority checkpoint and local revocation schedule
are common to the session. Each root must independently satisfy public
zero-argument entry and explicit protected-root permission requirements.
A round-zero revocation of any root rejects a multi-root batch before
opening any body; single-root behavior remains unchanged.

Each context has its own immutable set of exact call-site grants,
inherited by that context's nested invocations. Never union grants
across contexts, even when they have the same root declaration. Plans
and residency may be shared within the batch. A body is opened by the
owner at initial root admission or ordered call commit, not by a
worker. Its verified loaded-instance identity persists until the
last overlapping activation retires. Separate invocations do not
share this cache. All contexts remain inside a common trusted
supervisor/provider authority domain, not mutually distrusting tenants.

The coordinator admits journal entries before frontier preparation.
Workers prepare independent context turns against the current committed
residence state. No commits overlap preparation. Commits follow the
existing deterministic frontier order. A preceding commit may retire
the last activation between a later context's preparation and commit.
If the proposed call then loses NewResidences admission, reprepare
that context's unchanged private state with the current gate and require
a normal denial trap, before touching state or requesting a body key.
NewActivations and AbortActive also remain enforced. A context's
revocation abort unwinds that context; other contexts are unaffected
unless their own activation stacks or call admissions are covered.

Results are individually Completed, Trapped or Revoked. A trusted
provider, verifier, or coordinator failure fails the entire batch
rather than inventing successful results for partially committed
execution. Parallel preparation can be disabled for comparison; both
modes use the same ordered commit path and admission semantics.
Existing single-root RecordLazy/ReplayLazy receipts remain supported.
Multi-root receipt binding, transcript replay, physical isolation,
parallel cryptographic opening and multi-tenant authority separation
are not provided by this reference.

## Ordered multi-context replay

RecordBatchLazy and ReplayBatchLazy reuse the same multi-context
admission engine, with distinct trusted-host ConfidentialBatchReplayReceipt
objects. The configuration commitment is SHA-256 of the ASCII domain
UBYTEC-CONFIDENTIAL-BATCH-REPLAY-V0 followed by NUL, the root count
(u32le), and each root's existing 32-byte single-invocation configuration
commitment in admission order. Each root commitment binds its own
grants, root permission, artifact, extension link, persistent checkpoint,
initial revocations and execution limits. Root order is significant;
grant enumeration order within a root is not. Never union grants.

The preparation mode is intentionally excluded. The receipt binds the
admitted journal and SHA-256 of the version-local JSON representation
of the normalized coordinator snapshot and ordered results, under the
domain UBYTEC-CONFIDENTIAL-BATCH-OUTCOME-V0. Replay requires freshly
issued independent capabilities and current provider authorization,
rejects configuration mismatches before directory admission, and
requires identical journal and normalized semantic outcome. The same
one-shot token and fail-closed batch rules apply. Single-root receipts
remain unchanged. No portable or durable receipt authentication format
is specified.

Regression coverage compares serial and parallel outcome commitments,
journals, provider request order, and cross-mode replay. The
same-round final-residence test uses an already admitted protected root
and a delayed clear root, with NewResidences effective before their
contending turns. Retirement-first denies a later prepared call before
reopening; call-first reuses the live residence. Admission order is
semantically significant, independent of worker arrival order.

## Guarded plaintext staging (host memory policy)

ConfidentialEntityOpenPolicy.PlaintextMemory selects the required
partition directory/body plaintext staging destination. Managed (default)
retains the existing owned managed buffer behavior. Guarded requires
native page mappings on Windows or Linux, with inaccessible guard pages
on both sides of a page-rounded non-executable read/write payload.
GuardedLocked additionally requires VirtualLock or mlock, and on Linux
MADV_DONTDUMP. These requirements are checked before any key provider
callback; unsupported platform, allocation or lock failure fails closed,
with no implicit downgrade. This is a local host policy, not a UBCE
wire/profile change or an attestation assertion.

The envelope primitive authenticates the pinned framing and recipient
context, allocates the selected destination, obtains both authorized
contributions and decrypts with AES-GCM directly into that destination.
Only successfully authenticated plaintext is returned to the trusted
parser. The private owned buffer exposes a synchronous borrowed span
and must not escape its lifetime or race with disposal. Directory raw
plaintext is disposed after parsing the catalog and copying the template,
before executing selected bodies; body raw plaintext is disposed after
restoring the decoded instructions and binding layout. Disposal erases
the complete accessible native page range before unlocking and releasing
it; safe-handle finalization is a fallback, not a replacement for explicit
disposal. Provider contribution arrays, derived stack keys and owned
runtime identity input snapshots are explicitly cleared on all exits.

This is protected staging, NOT physical isolation of resident
execution. The verifier, reconstruction, instruction records, scalar
values, provider and crypto implementations still may contain managed
or native copies. Guard pages do not detect intra-page overruns and
do not prevent arbitrary same-process memory reads; locking does not
protect against privileged observers, hibernation, all dump mechanisms
or hardware access. Windows dump exclusion is not implemented. The
legacy public byte-array Open API remains managed. No guarantee of
whole-process erasure, TEE isolation or constant-time execution is
made. Future residency isolation must move the execution representation
and activation storage into an enforced memory domain, or use an
isolated execution process/hardware backend. Tests cover guarded
authenticated decryption, rejection of altered tags, invalid policy
before provider use, disposal, and eager/lazy partition execution.

## Guarded resident instruction storage

For lazy partition execution, the same per-entity PlaintextMemory policy
now also governs resident instruction storage. Managed preserves the
managed plan representation. Guarded and GuardedLocked allocate a separate
owned page mapping for the exact canonical instruction extent of the
verified selected function. The independent verifier supplies the
instruction boundaries. The adapter borrows the extent from the
verified image and copies it into the required native mapping without
reserializing the code or creating another serialized managed buffer.
Any allocation failure aborts admission; no fallback to managed plans.

The guarded resident plan does not retain decoded instruction payload
objects or case literal values. It retains admitted core operation,
lexical scope, binding and block-contract metadata, instruction
occurrences, and branch targets. PUSH immediates, local initializers
and BRANCH selector literals are read directly from the native pages
as needed; other instructions requiring typed interpretation are
decoded transiently. Selection preserves first-match order and fallback.
Managed and guarded modes do not change the logical trace or the
version-local replay configuration. The caller must enforce the desired
memory policy afresh during replay; a receipt is not a memory-policy
attestation.

The residence owns one mapping per loaded slot. Overlapping activations
share it; a later disjoint residence obtains a new mapping. Preparation
workers only read admitted storage and join before commit; only the
coordinator can dispose it on last-activation retirement or session
failure. Temporary selected decoded PUSH buffers and the rebuilt
verifier image are explicitly cleared on the admission path. Native
mapping disposal clears accessible pages before unlocking and releasing.

This is not a wholly native or isolated execution plan. Lowered
control/type metadata, transient verifier/decoder copies, execution
operands, binding values and trace/results remain managed, and secret
values can be present on the machine stack and in registers. The
mapping is non-executable and logically read-only during use, not
OS-enforced read-only. Eager partition execution still only supports
guarded decryption staging. Physical separation from same-process
host code, full zeroization, guard-page fault subprocess validation
and hardware-backed execution remain separate work.
