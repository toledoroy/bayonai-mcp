# MCP-002 — Register the OAuth collection layout

Status: Completed
Task Type: Documentation
Severity: Low
Priority: P2
Difficulty: Easy
Impact: Consistent OAuth persistence across Bayon MCP integrations
Created: 2026-09-29
Last Updated: 2026-09-29

## Scope and decision

Register the two-collection layout as a shared integration profile bundled with
`@bayonai/mcp`: durable client registrations in `mcpOAuthClients`, and independent
typed credential documents in `mcpOAuthCredentials`. Applications own persistence,
indexes, retention, migration, and enforcement. No package runtime API, database,
schema, deployment, version bump, or publication is part of this documentation task.

Canonical contract: [OAuth persistence profile](../../packages/bayonai-mcp/docs/oauth-persistence.md).
Add discoverability through the package README and repository decision index;
extend the existing packed-consumer smoke check to require the bundled profile.

## Verification

Run package lint, unit tests, build, and packed-consumer smoke. The package test
proves distribution of the decision; host applications must test persistence
behavior at their actual storage/transaction boundary as described in the profile.

## Related plan

[Bounded TL-M069](/Users/snicklet/GitHub/bounded/docs/superpowers/plans/2026-09-29-TL-M069-mcp-oauth-storage-consolidation.md)
owns Bounded adoption and migration. Its working copy is being updated separately;
this task does not alter its implementation or status.

## Next action

Include the profile in the next authorized package release. Track each application's
adoption separately; recording the decision does not migrate existing databases.

## Completion evidence

Package lint, all 13 unit tests, dual-module build, and packed-consumer smoke
passed on 2026-09-29. The generated npm tarball contains
`docs/oauth-persistence.md`; both CJS and ESM consumer checks pass. Documentation
is included in the `1.0.15` package artifact. Registry publication remains a
separate release action.
