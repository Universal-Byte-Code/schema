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
