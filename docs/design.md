# Define wire format and conformance

Status: draft / 0.1.0

The community authority owns membership, roles, installations and message ordering. Every origin is a normalized HTTPS DNS origin. Resource IDs are immutable HTTPS URIs at the issuing authority; aliases are mutable. Federation discovery GET /.well-known/rinsync returns version, origin and key IDs. Signed requests use Ed25519 HTTP Message Signatures (RFC 9421) and Content-Digest (RFC 9530), covering method, target URI, digest, creation and expiry. Reject unknown keys, expired signatures, replayed nonce, wrong audience and oversized bodies. Delivery is at least once; persist event ID plus origin before acknowledging. Remote application manifests are signed by the application authority. Installation creates a local ID, granted scopes and revocation epoch; only the community authority authorizes actions. No shared network-wide bot token. Initial version 0.1 is experimental. E2EE, key rotation, migration and quorum replication require separate specifications.

## Acceptance criteria

- Component follows the versioned protocol and fails closed on unsupported versions.
- Unit and integration tests cover invalid inputs and authorization failures.
- Cross-instance behavior is verified with independent authorities before claiming compatibility.
- No secrets in Git; document known limitations and deployment requirements.
