# Application installation (experimental 0.1)

An application ID is an HTTPS resource URI issued by its application authority. A community and its installation IDs are HTTPS resource URIs issued by the community authority. The installation is local to that community, not the application host.

An authenticated community administrator chooses scopes from the verified application manifest. Initial scope names: messages.read, messages.write, commands.receive, voice.connect. Unknown scopes MUST be rejected. The installation record stores ID, community, application, scope set, revocation epoch and revoked status. Grant epochs begin at 1. Revocation increments the epoch and permanently disables that installation; reinstall uses a new ID.

Every action MUST authenticate the application, bind the intended community and installation, check the current epoch, and enforce both installation scope and resource-specific permissions. A grant issued for community A MUST NOT authorize actions in community B. The application host MUST NOT grant itself community privileges.

Events are delivered at least once, identified by (origin, id), bound to audience. The community authority owns the durable outbox. The application host acknowledges only after durable acceptance. Retry does not imply exactly-once side effects; action requests require idempotency keys.

The initial local store implements only scope/epoch checks. Administrator authentication, manifest signatures, token issuance and persistent storage are prerequisites for public endpoints. No interoperable HTTP install endpoint is defined by this draft.
