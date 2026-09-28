# Shared integration decisions

| Decision | Canonical contract | Ownership and verification |
| --- | --- | --- |
| Bayon OAuth persistence separates durable clients from independently typed expiring credentials in two collections. | [OAuth persistence profile](packages/bayonai-mcp/docs/oauth-persistence.md) | Host application storage adapters enforce behavior; [packed-consumer smoke](packages/bayonai-mcp/scripts/smoke-package.mjs) checks profile distribution. Host acceptance requirements are defined in the profile. |
| OAuth consent reuses the host application's session, login flow, and design system. | [Authorization consent profile](packages/bayonai-mcp/docs/authorization-consent.md) | Host applications enforce consent; [packed-consumer smoke](packages/bayonai-mcp/scripts/smoke-package.mjs) checks profile distribution. |
