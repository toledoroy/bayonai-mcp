# MCP-003 Patch MCP workspace security dependencies and CI runtime

Task ID: MCP-003
Status: Done
Task Type: Maintenance
Severity: High
Priority: P1
Impact: BayonAI MCP package maintainers and consuming applications that rely on its build/test integrity.
Difficulty: Medium
Owner: Codex remediation agent
Created: 2026-10-23
Last Updated: 2026-10-23
Target Area: Root pnpm workspace, `packages/bayonai-mcp`, package publish workflow, dependency and security documentation.
Source Request: Authorized implementation of the BayonAI MCP entry in PR-M022.

## Goal

Resolve confirmed affected dependency paths in the current pnpm workspace and pin the GitHub Actions Node runtime to a verified patched patch release, while preserving MCP public schemas, auth behavior, protocol contracts, and package engine compatibility.

## Scope

- Revalidate current root and package manifests, lockfile, registry advisories, and exact dependency paths.
- Apply compatible updates for affected source-map-js, Vite/launch-editor, and Vitest packages where they occur in the active lockfile.
- Pin workflow Node to a patched 22.x runtime without changing shared Node installations or shell profiles.
- Record advisories, dependency paths, verification evidence, and rollout limitations.

## Non-Goals

- No Next.js introduction, public MCP/auth/protocol changes, schema changes, package publishing, deployment, key or secret handling, or changes outside this repository.
- No global/Homebrew Node changes; verification uses a process-local isolated patched runtime.

## Context

- Root uses `pnpm@10.33.2`; workspace package `@bayonai/mcp` declares Node `>=20`.
- Live pnpm audit on 2026-10-23 found 10 advisory entries across three development-tool paths: `source-map-js@1.2.1` via Vitest → Vite → PostCSS; Vite `8.2.2`; and Vitest / `@vitest/mocker` `4.1.7`. The graph is rooted in the workspace's dev-only Vitest dependency, not in `@bayonai/mcp` production dependencies.
- Confirmed publisher fixes: source-map-js `1.2.2` for GHSA-68fv-2mgg-jv7q; Vite `8.2.4+` on the 8.2 line (with Vite `8.3.5` currently released) for the affected Vite/launch-editor advisories; Vitest `4.1.11` for GHSA-82fw-gwwq-j7x9 and `4.1.12` for GHSA-qxg6-89mg-rqv8. The selected packages stay on existing majors.
- GitHub Actions publish workflow used Node major-only `22`; a patch pin is needed to make the patched process runtime explicit.
- Shared audit evidence: `/Users/snicklet/GitHub/BAI-main-website/DOCS/reviews/2026-10-23-security-triage.md` and `2026-10-23-project-security-inventory.json` (read-only).

## Metadata Notes

- Severity rationale: High because a reachable malicious source-map input can block an event loop; findings are currently in development/build dependencies, lowering practical exposure.
- Priority rationale: P1 because patching is compatible and lockfile scoped.
- Impact details: The remediation affects release workflow and local test/build tooling; published runtime package exports should remain unchanged.
- Difficulty rationale: Medium due to workspace lock resolution, advisory reevaluation, isolated Node provisioning, and independent verification.
- Folder placement: completed task records live in `docs/tasks/completed/`; `docs/tasks/index.md` tracks lifecycle.

## Related Codex Plans

- None found after targeted search of this repository and the Codex plan folders explicitly available in the task context.

## Plan

- [x] Inspect current branch worktree, manifests, lockfile, project inventory entry, and applicable workflows.
- [x] Confirm exact current patched releases and advisory ranges using primary sources and package metadata.
- [x] Update only affected dependency resolutions and publish workflow runtime pin; preserve public contracts.
- [x] Re-audit the resolved workspace dependency graph and run package tests, lint/typecheck, build, and package smoke checks under an isolated patched Node runtime.
- [x] Obtain independent report-only Luna verification in a fresh context; no introduced failures were found.
- [x] Update this task, lifecycle index, and security contract notes; commit the scoped changes and push after error-free verification.

## Decisions

- Keep the package's `node >=20` consumer compatibility range; it is a library compatibility declaration, not the CI process runtime pin.
- Use `pnpm-workspace.yaml` overrides (the configuration source read by this repository's pnpm 10.33.2) for transitive security floors and the root manifest's direct Vitest pin; avoid broad audit fix or major upgrades.
- Keep the security floors scoped to the development/test dependency graph; `@bayonai/mcp` has no production dependencies and its MCP/auth/protocol exports do not change.
- Live audit before remediation: GHSA-68fv-2mgg-jv7q (`source-map-js@1.2.1`); six Vite/launch-editor advisories affecting `vite@8.2.2` (GHSA-698v-4r3x-3vcv, GHSA-r825-w8mm-5pxw, GHSA-587h-7wmj-h5pm, GHSA-9jrq-w75r-8gcw, GHSA-rq7h-c2jc-7f22, GHSA-vfpm-58rq-9qcg); and Vitest mocker advisories GHSA-82fw-gwwq-j7x9 and GHSA-qxg6-89mg-rqv8 affecting 4.1.7.
- Resolved floors: `vitest`/`@vitest/mocker` 4.1.12, `vite` 8.3.5, `postcss` 8.5.31, and `source-map-js` 1.2.2. Registry audit returned zero advisories on 2026-10-23.
- CI process runtime is pinned to Node 22.23.4 (official Node index marks it a security release). Local verification uses the official Node 26.12.1 macOS arm64 archive in `/tmp/bayonai-mcp-node26.12.1`; SHA-256 was verified against the official `SHASUMS256.txt`. No shared runtime or shell profile was changed.
- Keep all MCP public schemas, auth semantics, and protocol contracts unchanged.

## Database / Schema Changes

None.

## Verification

- Independent Luna report-only check from a fresh context against final source identity, recorded in [MCP-004](MCP-004-independent-security-verification.md).
- `pnpm audit` returned zero advisories after updating; exact resolved paths confirmed via `pnpm list vitest vite source-map-js --depth 20`.
- `pnpm test` (4 files / 13 tests), package `lint`, `build`, `smoke:pack` (CJS and ESM consumer smoke; packed install audit zero advisories), and frozen-lockfile install all passed under Node 26.12.1 / pnpm 10.33.2.
- Confirm exact local Node and workflow Node versions; staged diff and whitespace review completed before commit.

## Risks and Questions

- Package advisory databases can lag upstream releases; live registry audit and GitHub publisher advisories were checked on 2026-10-23.
- Local checks do not establish which Node patch runs in a consuming application's deployed process; no package release or consumer deployment was part of this task.

## Follow-Up Tasks

- Package publishing and consumer runtime rollout remain separate release actions; create separate tasks when authorized.
