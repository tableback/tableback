# Resources

Pluggable external resources with safe defaults. Mail is the first resource; SMS and
WhatsApp follow the same pattern when those channels land. A resource is optional: the
product works on email alone, and the console provider sends nothing.

**Goal.** An operator can pick from several compatible providers, set a priority order,
and swap them without a code fork. Failure moves to the next available provider only when
it is safe to do so. Usage stays visible to the owner.

**Scope.** The shared registry and adapter interfaces, defaults, priority/failover,
idempotency, and recording the provider used per message. Owner-facing management UI is
later. No provider becomes a required paid service.

Entry: [`focus.md`](./focus.md). Build order: [`roadmap.md`](./roadmap.md). Product:
[`../agents/charter.md`](../agents/charter.md). Consent rules: [`../../docs/privacy.md`](../../docs/privacy.md).

Prefix is `RES-`.

### RES-1  Provider registry  · [v1]

**Depends on:** CH-1 (mailer wiring), the core context seam in `packages/runtime`.
**Unlocks:** CH-2 deliverability DNS, later channel adapters.
**Done when:** Providers are selected from configuration with a default that sends nothing
in development; priority order is explicit; a provider failure falls through safely; the
provider used is recorded on the message; basic sent/failed counts are available to the
owner. No API key is in the repo, logs or client bundle.

**Proposal. The next agent should sharpen this.**

Recommended: one generic registry in the shared layer with `select()` by resource and
priority, plus a `send()` that carries an idempotency key. Concrete mail adapters: console
(default in dev), Resend, Zepto Mail (HTTP API, low cost), and Amazon SES later (SigV4 via
`aws4fetch`). A generic HTTP adapter is possible only with a fixed allowlist of endpoints —
never a tenant-supplied URL. Fail over only on a definitive failure; on a timeout the first
provider may already have sent, so retry with the same idempotency key rather than sending
again. Apply the same registry shape to `TextSender` when SMS/WhatsApp adapters exist.
Do not build every adapter in this slice.

### RES-2  Owner management UI  · [later]

**Depends on:** RES-1, A-1, WEB-4.
**Unlocks:** nothing.
**Done when:** An owner can see configured providers, change priority, and read per-provider
usage without editing env files or code. Secrets stay write-only.

**Open questions**

- Whether priority is global per resource or per message kind.
- How provider usage is surfaced alongside W-5 stats.
- Whether provider keys can be rotated without redeploying.
