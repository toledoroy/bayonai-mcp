# Shared integration decisions

| Decision | Canonical contract | Ownership and verification |
| --- | --- | --- |
| Bayon OAuth persistence separates durable clients from independently typed expiring credentials in two collections. | [OAuth persistence profile](packages/bayonai-mcp/docs/oauth-persistence.md) | Host application storage adapters enforce behavior; [packed-consumer smoke](packages/bayonai-mcp/scripts/smoke-package.mjs) checks profile distribution. Host acceptance requirements are defined in the profile. |
| OAuth consent reuses the host application's session, login flow, and design system. | [Authorization consent profile](packages/bayonai-mcp/docs/authorization-consent.md) | Host applications enforce consent; [packed-consumer smoke](packages/bayonai-mcp/scripts/smoke-package.mjs) checks profile distribution. |
| Workspace security floors keep build/test tools on current patched versions without changing MCP package contracts. | Root `package.json` pins Vitest; `pnpm-workspace.yaml` pins transitive `source-map-js` and Vite; `.github/workflows/publish.yml` pins the CI Node patch. | Recheck with the workspace advisory audit and package build/test gates before release. These tools are not runtime dependencies of the published package. |
