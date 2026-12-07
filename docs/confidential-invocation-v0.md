# Confidential invocation authority v0 (experimental)

The managed reference supervisor binds an independently authenticated
mixed artifact digest, exact extension link, profile, ordered recipients,
decapsulation providers and a trusted-host open authorization policy.
The supervisor is not exposed to guest authority. Its Issue operation
is privileged host code, not a guest operation or cryptographic proof
of host trust.

## Capability scope

An opaque in-process capability binds its issuing supervisor instance,
one public zero-argument entry slot, and an immutable set of exact
clear-to-protected call sites (caller slot, instruction ordinal, target
slot). A protected public entry requires explicit affirmative permission
in addition to the entry grant. Nonpublic roots are not accepted.
Every granted site must be in the mixed module's derived boundary plan.
Unknown and duplicate sites are rejected. A signature, numeric slot,
successful decryption or lexical visibility decision does not grant
invocation authority. No guest value can construct or copy the capability
via the scalar ISA. Host reflection or arbitrary host code is outside
this trust boundary.

Capabilities are consumed atomically once on invocation attempt,
including an attempt that subsequently fails authorization or verification.
An invocation on a foreign supervisor fails without consuming the token.
A granted static site may execute repeatedly within the same invocation,
including in loops and recursion. There is no per-activation grant,
transfer, wire serialization, mid-run revocation or per-call consumption.
This initial grant is scoped to the whole single-root execution.

## Execution

The supervisor opens and verifies the mixed module through the existing
artifact-pin and dual-recipient opening procedure. All bodies and tables
are reconstructed in memory for the trusted managed reference executor.
The verified private image is never returned by the supervisor.
At each prepared CALL, before constructing the callee activation or
transferring arguments, an immutable lookup checks the exact caller,
instruction ordinal and target. Clear targets are allowed. Protected
targets require an explicitly granted site; protected-origin calls to
protected targets are denied in this initial profile, because the
public boundary plan excludes hidden control flow. A denied site yields
the normal attempted-instruction trap and unwind. The gate is pure:
preparing a turn does not spend authority or perform external actions.
Ordinary nonconfidential execution retains its existing behavior.
The reference supervisor runs one root serially; existing event, stack
and depth bounds are supplied to the temporal reference. maxInstructions
bounds admitted instruction occurrences, not total dynamic execution.

The public result contains only Completed/Trapped and the optional
scalar result; it does not expose the internal trace, instruction digest,
callee activations, keys or the decrypted image. This reduces intentional
disclosure, but execution outputs, resource consumption, timing, exceptions
and managed memory can leak information. This API is intended for a
trusted host, not as an untrusted guest endpoint. A guest-facing transport,
exception normalization, per-entity decryption, independent group policy,
TEE protection, authenticated caller/activation identities, revocation
and physical TPM transport remain pending. The reference clears the
outer verified image and payload buffers; the executor and verifier
may create further managed copies. Opening a group loads all protected
bodies, including those whose invocation is not granted. This is not
execution confidentiality against the host.

## Private-origin grants (UBCG revision 1)

Issue additionally accepts an immutable set of
ConfidentialProtectedCallGrant(caller_declaration_uuid,
instruction_ordinal, target_declaration_uuid) records supplied by
trusted host policy. Duplicate or oversized grant sets are rejected.
The private grants need not expose the hidden graph to the guest.
After opening the pinned group and verifying the encrypted declaration
catalog, resolve each grant against an actual protected-to-protected
CALL site. Reject unknown grants before starting the temporal executor,
consuming the invocation capability as usual. Use the resulting immutable
slot/ordinal/slot set alongside the public boundary grants in the pure
call gate. No grant is inferred transitively: a permitted call into a
secret function does not authorize its calls to another secret function.
Calls without a corresponding grant trap before activation creation.
The public result remains status and optional scalar value.

This supersedes the earlier blanket denial of protected-origin calls
to protected targets. The grants are artifact- and invocation-scoped,
not per-activation tokens. No independent key selection, selective
opening, private graph publication or TEE guarantee is implied.
