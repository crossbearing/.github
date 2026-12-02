<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/crossbearing/.github/main/profile/assets/mark-dark.svg">
  <img alt="Crossbearing — three bearing lines crossing around a fix" src="https://raw.githubusercontent.com/crossbearing/.github/main/profile/assets/mark.svg" width="112" height="112">
</picture>

### What your AI agents did&nbsp;&nbsp;·&nbsp;&nbsp;vs. what they said

**A read-only evidence engine that runs in your own cloud account.**

[crossbearing.dev](https://crossbearing.dev) &nbsp;·&nbsp; [the engine](https://github.com/crossbearing/crossbearing) &nbsp;·&nbsp; [the offline verifier](https://github.com/crossbearing/verify)

</div>

---

Crossbearing corroborates what your AI agents **claim** they did against the
records your infrastructure already keeps — CloudTrail, GCP and Azure audit
logs, Kubernetes audit, GitHub audit — and surfaces the divergence as
auditor-ready, signed evidence. Nothing installs in the agent path; one
read-only role connects it.

> A *cross bearing* fixes a navigator's true position from independent
> reference lines. Three bearings never meet at a single point — the truth
> lives inside the small triangle they enclose, the **cocked hat**. One claim
> is a story; corroborated against records the agent doesn't control, it
> becomes a position fix.

### What it produces

- **The divergence report** — every agent action joined claim-side to
  record-side and labelled: corroborated, mismatched, claimed-but-unrecorded,
  or recorded-but-unattributed. The headline finding is usually the last one:
  real accounts are anonymous by default.
- **The Agent Evidence Package** (`aep/1`) — findings hash-chained from a
  genesis anchored to the report window and match policy, signed with **your**
  KMS key, mapped to SOC 2 CC and ISO 42001 Annex A controls. Edit, reorder, or
  drop one finding and every downstream hash changes and the signature stops
  verifying.
- Every finding carries **provenance** — a re-fetchable locator and a digest.
  Nothing is asserted; everything re-derives. Explainable to an auditor beats
  clever.

### Why it's trustworthy

- **Read-only by architecture.** The engine can only read (CloudTrail, IAM
  trust policies, audit-log exports you provide) and sign with a key you name.
  It cannot create, modify, or delete anything in your account.
- **Your data never leaves your account.** No backend, no sub-processors, no
  stored copy of your data — everything happens inside your trust boundary.
- **Independently verifiable.** Evidence is only evidence if a counterparty can
  check it *without* trusting — or even contacting — whoever emitted it.
  [`crossbearing/verify`](https://github.com/crossbearing/verify) is an
  MIT-licensed, **zero-dependency** offline verifier that never imports the
  engine. Re-derive any package's hash chain and signature on your own machine.
- **A lean supply chain is a product property.** The engine's dependency tree
  is a single upstream vendor (AWS SDK + smithy), all Apache-2.0 — short enough
  that a reviewer can actually read the SBOM.

### Where to look

- 🌐 **[crossbearing.dev](https://crossbearing.dev)** — the product, and a
  recorded run of the divergence report.
- ⚙️ **[crossbearing/crossbearing](https://github.com/crossbearing/crossbearing)** —
  the engine (source-available, FSL). `./demo/run.sh` shows the divergence
  report offline in about five seconds.
- 🧭 **[crossbearing/scenarios](https://github.com/crossbearing/scenarios)** —
  named agent misbehaviors, each a complete arc: the evidence, the finding,
  the fix that closes it, and the proof re-run (MIT).
- 🔎 **[crossbearing/verify](https://github.com/crossbearing/verify)** — the
  public, zero-dependency Agent Evidence Package verifier (MIT). Start here if
  you've been handed a package and want to check it.

### Who built this

Crossbearing was built in 2026 by Brandon Stokes ([@stxkxs](https://github.com/stxkxs)), a
platform engineer with SRE and consulting experience at Sony Interactive Entertainment,
Thoughtworks and Pivotal Labs. Questions about the engine or the evidence format: open an issue
on [crossbearing/crossbearing](https://github.com/crossbearing/crossbearing/issues). Contact:
[stxkxs.dev](https://stxkxs.dev).

<sub>Security: see the [security policy](https://github.com/crossbearing/.github/blob/main/SECURITY.md). Found something? Report it privately to <a href="mailto:hello@crossbearing.dev?subject=Security%20%C2%B7%20crossbearing">hello@crossbearing.dev</a>.</sub>
