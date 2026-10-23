# MCP-005 Review and update maintained workspace dependencies

Task ID: MCP-005
Status: Done
Task Type: Maintenance
Severity: Medium
Priority: P1
Impact: BayonAI MCP build/test reliability and maintained type/compiler/test dependencies.
Difficulty: Medium
Owner: Codex remediation agent
Created: 2026-10-23
Last Updated: 2026-10-23
Target Area: Root pnpm workspace, package dev dependencies, workspace lockfile, and lifecycle documentation.
Source Request: Parent-authorized expansion to update other packages that need updating.

## Goal

Review every active workspace manifest and lock resolution for supported-version, reliability, and security updates; apply only compatible changes supported by current primary-source release and migration evidence.

## Scope

- Inventory root and package manifests, runtime declarations, workspace locks, and current dependency paths.
- Check advisories and available releases against current official package/release/migration documentation.
- Upgrade justified direct/transitive dependencies within supported majors; evaluate any major update against actual scripts, tests, published package contracts, and maintained migration guidance.
- Repair regressions and complete independent report-only Luna verification.

## Non-Goals

- No Docker/Podman/container engines or container tooling; no package publication, deployment, hosted CI rerun, schema/key/billing/resource changes, or changes outside this repository.
- No broad lock churn or forced major updates without compatibility evidence.

## Context

- Repository uses pnpm 10.33.2 and has two workspace projects: root release/test tooling and `packages/bayonai-mcp`.
- The prior MCP-003 remediation set Vitest 4.1.12, Vite 8.3.5, source-map-js 1.2.2 and Node CI 22.23.4; independent verification reported all gates passing and zero advisories.
- `@bayonai/mcp` exports OAuth/protocol helpers; package engine contract remains Node `>=20`.

## Metadata Notes

- Severity rationale: Medium because the remaining request is preventive maintenance after reported zero advisories; incompatible upgrades could affect release integrity.
- Priority rationale: P1 because the user explicitly requested a complete freshness review and authorized fixes.
- Impact details: The affected surfaces are repository build/test and generated package quality; no production dependency is currently declared.
- Difficulty rationale: Medium due to upstream support/migration review and full release-gate verification.
- Folder placement: Active task is in `docs/tasks/`; move to `docs/tasks/completed/` after verified closure.

## Related Codex Plans

- None found after targeted search.

## Plan

- [x] Re-inventory active manifests, lockfile, scripts, current dependency path and live advisory audit.
- [x] Verify outstanding updates using registry and primary-source release/migration guidance; decide whether any major update is justified.
- [x] Apply only selected updates and preserve MCP public package contracts.
- [x] Re-audit and run existing tests, lint/typecheck, build, and package smoke under the isolated patched Node runtime.
- [x] Obtain fresh report-only Luna verification and close this task in the lifecycle index; commit the scoped changes after all checks pass.

## Decisions

- Keep package runtime compatibility (`node >=20`) distinct from exact CI/test host runtime pins.
- Treat runtime dependencies, workspace dev tools, and lock-only transitive packages separately; presence in the lock alone does not imply production exposure.
- Upgrade the root dev-only test runner to Vitest 5.0.5: the workspace CI process is pinned to Node 22.23.4, which meets Vitest 5's `>=22.12` requirement, and the project uses only basic `describe`/`it`/`expect` APIs with no affected mock or deprecated test APIs. Vite 8.3.5 satisfies Vitest 5's peer range. This affects test tooling only; retain `@bayonai/mcp`'s public Node `>=20` runtime contract.
- Upgrade package-local TypeScript to the current stable 7.0.2. The official TypeScript 7 announcement says the release is production ready and is installed as the `tsc` CLI; its new programmatic API is not included until 7.1. This repo uses only the CLI and has no TypeScript API consumers, so that limitation does not apply.
- Split module resolution by output format for TypeScript 6/7 readiness: CJS uses `module`/`moduleResolution: Node16`, while the explicit ES2022 ESM output uses `moduleResolution: Bundler`. This preserves the existing dual-output package design and removes deprecated `node10` resolution.
- Keep `@types/node` on the Node 20 major because it is the package's declared minimum supported runtime line; registry metadata showed 20.19.43 is the newest release within the declared `^20` range. Do not silently move public package support to a newer Node major.
- Do not use containers, publish, deploy, or mutate external accounts/services.

## Database / Schema Changes

None.

## Verification

- Final `pnpm audit --json`: zero advisories across 85 dependencies.
- Independent fresh Luna verification on Node 26.12.1 / pnpm 10.33.2: frozen install, `pnpm test` (4 files / 13 tests), package lint, build, `smoke:pack` (CJS and ESM), audit, and `git diff --check` all passed.
- Resolved and locked versions: Vitest 5.0.5, TypeScript 7.0.2, `@types/node` 20.19.43, Vite 8.3.5, `source-map-js` 1.2.2. Package remains `@bayonai/mcp@1.0.15`, engine `node >=20`; CI Node remains 22.23.4.
- TypeScript 6 initially flagged deprecated `moduleResolution: node10`; configs now use Node16 resolution for CJS and Bundler resolution for ESM, and TypeScript 7.0.2 lint/build pass.
- Final independent hash identity: root `package.json` `599d2a28ec882cc1b20c7aac1b4c3cb10ab8df1f8f8138b6ddaad99ed4a79fea`; package manifest `39ed2ce80697b2d115528f256cf13245e7b470c3cbaef35285f8d01f0b2e0048`; lockfile `1aa9ec4cca43afd3845cad6c8a9051070248ea05107dcc85b1303e74d3135d64`; workflow unchanged at `45948f662ed1e66aac288e2c4d4bea23486ce469f3d7b83e8a6454b534186b2c`.
- Staged diff, task tracker/link consistency, and whitespace check completed; scoped changes committed after successful verification.

## Upstream Migration References

- [Vitest 5 migration guide](https://vitest.dev/guide/migration/) — Node/Vite requirements and changed defaults/API behavior.
- [TypeScript 6.0 release notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-6-0.html) — transition changes and preparation guidance for TypeScript 7.
- [TypeScript 7.0 announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/) — production release, `tsc` CLI, and the TypeScript API availability limitation reviewed for this project.

## Risks and Questions

- Registry availability briefly reset metadata and audit requests; the final independent audit succeeded with zero findings, so no unresolved freshness check remains.
- Major upgrades may not be required if they create compatibility or maintenance risk without a relevant fix.

## Follow-Up Tasks

- Package publishing and consumer runtime rollout remain separate authorized release work.
