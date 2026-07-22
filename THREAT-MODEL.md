# Threat Model — Multi-Agent Orchestration

The failure modes specific to running *many* autonomous agents across *multiple* tenant environments, and the control at each tier that contains them. Where the platform-level threat model (see the [regulated-vertical repo](https://github.com/nefnakhe/ai-agent-governance-regulated-vertical/blob/main/THREAT-MODEL.md)) covers a single agent, this one covers what orchestration adds: cross-tenant reach and autonomous change.

---

## T1 — The powerful tier changes production unsupervised

**Attack / failure.** The cross-tenant ops agent — which can read every tenant environment — writes, deploys, restarts, or messes with tenant data on its own (whether from a bug, a bad diagnosis, or a manipulated input).

**Control.** The **autonomy gate**: the ops agent's write/deploy/restart/modify/OAuth/message capabilities are hard-gated behind an explicit human approval, every approval audited. Reading is autonomous; acting is not. See [AUTONOMY-GATE.md](./AUTONOMY-GATE.md).

## T2 — Cross-tenant contamination via the orchestration layer

**Attack / failure.** Because the ops agent spans tenants, a fault or injection in one tenant's context propagates a change into another's.

**Control.** Two boundaries. The **per-tenant orchestrator never crosses a tenant boundary** — it has no authority outside its own tenant. The ops agent spans tenants only to *read and propose*; it cannot *apply* anything without a per-action human approval, so contamination cannot execute autonomously.

## T3 — Privilege creep through the tiers

**Attack / failure.** A sub-agent reaches an integration it shouldn't, or pages up the chain to borrow authority it doesn't have.

**Control.** **Least privilege per tier:** sub-agents get only their declared integrations; they report to their orchestrator and cannot page the ops agent directly. Authority decreases as blast radius increases, by design.

## T4 — Silent drift after an autonomous fix

**Attack / failure.** An approved fix changes behavior in a way that quietly breaks a control elsewhere, and no one notices.

**Control.** **Verify-after-fix + eval-gated change:** every fix is verified against the failing operation, recorded with root cause, and no prompt/behavior change reaches production without re-running its eval suite. See [INCIDENT-RESPONSE.md](./INCIDENT-RESPONSE.md).

## T5 — Alert fatigue hides a real incident

**Attack / failure.** Everything pages everyone; the one CRITICAL that matters is lost in noise.

**Control.** **Tiered routing + SLAs.** INFO batches nightly; only WARNING/CRITICAL page, with defined channels and acknowledge/resolve clocks — and "acknowledged" means a *human* responded. Bounded alert volume is itself a reliability control.

---

## The through-line

Orchestration multiplies both usefulness and blast radius. The containment strategy is a single repeated pattern: **autonomy for reading and proposing; a hard, audited human gate for anything that changes production or crosses a tenant.** Maps to NIST AI RMF MANAGE 2.2/2.3 & GOVERN 1.4, EU AI Act Art. 14 & 15, ISO/IEC 42001 Annex A.8/A.9.
