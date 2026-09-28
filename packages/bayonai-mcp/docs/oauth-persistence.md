# OAuth persistence integration profile

Decision recorded: 2026-09-29.

Bayon MCP integrations using document-based OAuth persistence should converge on
two collections: durable clients and expiring credentials. This is a Bayon
integration convention, not an MCP protocol requirement. `@bayonai/mcp` owns this
shared contract; each application owns its database adapter and adoption rollout.

## Collection layout

| Collection | Document ID | Purpose |
| --- | --- | --- |
| `mcpOAuthClients` | Registered client ID | Client metadata and exact registered redirect URIs |
| `mcpOAuthCredentials` | `code_<hash>` | Short-lived, single-use authorization code |
| `mcpOAuthCredentials` | `access_<hash>` | Revocable access token |
| `mcpOAuthCredentials` | `refresh_<hash>` | Rotating refresh token |

Use these names for new compatible integrations. An existing application's
approved mapping or staged migration may retain legacy paths temporarily;
document that mapping rather than breaking active clients to rename collections.
SQL or other storage adapters should preserve the logical separation without
being required to emulate Firestore collection names.

Each credential is an independent document. Set `kind` to `code`, `access`, or
`refresh`, matching its ID namespace. Compute `<hash>` from the complete opaque
credential with `hashMcpSecret`; never persist the raw credential. Verify both
the expected namespace and kind when reading a credential.

Keep the existing application record contracts: owner, client, resource, scopes,
expiry, creation timestamp, and applicable consumption or revocation markers.
Code records also bind the registered redirect URI and PKCE challenge/method.
For Bounded-compatible records, `expiresAt` is numeric Unix time in seconds,
`uid` identifies the owner, and creation/consumption/revocation markers are
database timestamps. Token lifetimes, scopes, identity types, and retention
periods remain application decisions; this profile does not standardize them.

## Security and lifecycle

- Client metadata is durable and must not be swept by credential-expiry cleanup.
- Credential persistence is server-owned. Deny direct client SDK reads and
  writes, including for signed-in users; enforce authorization in the server.
- Check expiry, revocation, resource, and scope on access-token use. Validate
  client, exact redirect URI, resource, PKCE, expiry, and prior consumption
  before exchanging an authorization code.
- Consume codes and rotate refresh tokens atomically with replacement issuance.
  Validate refresh-token client/resource binding and reject revoked or expired
  tokens. Concurrent redemption must not produce two successful exchanges.
- Never consolidate all tokens into one document or weaken revocation through
  cross-request acceptance caches. Shared rate limits remain in the host's
  existing abuse-control store, outside these two OAuth collections.
- Preserve the application's approved retention policy and guarded cleanup.
  This decision does not authorize new scheduled jobs, TTL policies, or costs.

## Efficiency contract

Address credentials directly by hash and namespace: steady-state verification
should require one document lookup, without a collection query. Reuse validated
client metadata within one authorization request rather than reading it twice;
validate again on each separate request, including consent GET and issuance POST.
Do not expose a caller-controlled validation bypass.

Consolidating collections alone does not reduce document read/write charges.
Reduce unused indexes only after auditing consumers; keep the indexes required
for expiry/revocation cleanup and administrative queries. In Firestore, prefer
explicit index exemptions for fields never queried. The host owns the exact
index configuration and must measure savings rather than infer them from the
collection count. See [Firestore billing](https://firebase.google.com/docs/firestore/pricing)
and [index guidance](https://firebase.google.com/docs/firestore/best-practices).

## Existing integrations and migration

Deploy compatibility readers before switching writers. Use an unambiguous
credential-format version marker for new credentials when it permits direct
routing; preserve the externally supported bearer prefix. Existing opaque
credentials must remain valid under their original binding and lifetime rules.

Never copy a live one-time credential into two independently redeemable records.
Consume legacy credentials transactionally at their original location and issue
replacements in the new layout. Retire old stores only after all old writers
stop, active credentials expire or are consumed, and approved retention elapses.
Rollback readers must understand every format still in circulation. Applications
own the rollout gate, cleanup dry run, and migration verification.

## Ownership and verification

The package documents the layout without importing Firebase, owning live
collections, exporting app-specific schemas, or provisioning indexes. Its
packed-consumer smoke check verifies this profile ships with the package.

Adopting applications must test their storage adapter and endpoint behavior:
kind confusion, client/resource/scope binding, PKCE, expiration, revocation,
replay, concurrent redemption, transaction rollback, direct-client denial,
retention, legacy/new credential compatibility, and lookup counts. Registering
this profile does not mean any application's migration is complete.
