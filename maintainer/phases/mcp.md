# MCP

A later owner surface built over `@tableback/contract`. It is not a v1 feature and not a
reason to widen the core.

**Goal.** An owner can let an agent perform the same owner actions as the PWA — redeem a
code, read customers and stats, send a broadcast — under scoped, revocable tokens, with the
same consent and no-review-gating rules.

**Scope.** Token scopes, transport, tool surface and audit. Owner auth and the typed
contract are prerequisites; no new product endpoints are invented here.

Entry: [`focus.md`](./focus.md). Build order: [`roadmap.md`](./roadmap.md). Product:
[`../agents/charter.md`](../agents/charter.md).

Prefix is `MCP-`. The whole phase is **[later]**.

### MCP-1  Scoped owner surface  · [later]

**Depends on:** A-1 (owner identity and sessions), a stable `@tableback/contract`.
**Unlocks:** nothing.
**Done when:** An owner can issue a revocable token with explicit scopes, an agent can call
only those owner actions through the shared contract, and every action is auditable. No
scope grants customer data beyond what the owner PWA already exposes. Consent and
no-review-gating rules hold in the tool surface too.

**Proposal. The next agent should sharpen this.**

Recommended: express the tool surface as thin functions over the existing typed API client,
not as a second API. Reuse A-1 sessions to mint short-lived scoped tokens; keep read and
write scopes separate; log actions with owner id, scope and timestamp, never customer PII.
Start with redeem, customer list and stats. Broadcast stays behind an explicit write scope.

**Open questions**

- Transport and discovery: local stdio, HTTP, or both.
- Token lifetime and revocation storage (D1 vs Durable Object).
- Whether third-party agents are allowed, or only first-party tools.
