# Incident Response — Tiered Alerts, SLAs, and the Compounding Loop

How failures in an autonomous multi-agent fleet get detected, routed, responded to on a clock, and turned into durable fixes. This is the operational side of governance — the part that proves the controls keep working after go-live, not just at review time.

---

## Three severity tiers

| Tier | Definition | Examples |
|---|---|---|
| **INFO** | Routine activity, no action needed | Sub-agent completed; nightly summary; retry succeeded after a transient blip |
| **WARNING** | Degraded or recoverable | Re-auth needed within 48h; a browser automation selector drifted (worked on retry); rate-limit hit and auto-fell-back |
| **CRITICAL** | Active tenant impact or unrecoverable | Sub-agent crashed and won't restart; orchestrator down; OAuth revoked upstream; data-integrity error |

## Routing per tier

| Tier | Team channel | Email | SMS (on-call) | Page the ops agent? |
|---|---|---|---|---|
| INFO | ✓ | — | — | No — batched into a nightly summary |
| WARNING | ✓ | ✓ | — | Yes — advisory diagnosis |
| CRITICAL | ✓ | ✓ | ✓ | Yes — full diagnose-and-propose loop |

## Response SLAs

| Tier | Acknowledge | Resolution target |
|---|---|---|
| INFO | none (weekly review) | n/a |
| WARNING | within **4 business hours** | within **48 hours** |
| CRITICAL | within **15 minutes** | within **2 hours** |

**Acknowledged means a human responded** — not "the ops agent saw it." Agents diagnose; humans own the SLA. This distinction is deliberate: it keeps a human accountable for every CRITICAL, which is what the oversight obligation actually requires.

## Structured alert record

Every alert carries a structured record — incident ID, tier, tenant, workspace, which sub-agent, its version (for rollback decisions), and detection timestamp. Structure is what makes the audit trail queryable after the fact and what lets the pattern library recognize a repeat.

---

## The compounding loop

The reason incident response is a *governance* asset and not just ops hygiene:

```
detect → diagnose → propose fix → human approves → apply → verify
   → record incident → if it's a recurring class, generalize the fix
   → every tenant inherits it on next redeploy
```

- **1st occurrence** of a failure → log it.
- **3rd+ occurrence** → propose a generalized fix (a sub-agent template improvement) for human review.

Each incident makes the whole fleet more robust, and the record of *what broke, why, how fast it was caught and fixed* is exactly the post-deployment monitoring evidence a framework expects.

## Mapping

- **NIST AI RMF:** MANAGE 4.1 (post-deployment monitoring & response), MEASURE 2 (tracked events), GOVERN 1.5 (continuous improvement).
- **EU AI Act:** Art. 12 (logging), Art. 26 (deployer monitoring), Art. 72 (post-market monitoring intent).
- **ISO/IEC 42001:** Clause 9 (performance evaluation), Clause 10 (improvement), Annex A.6.
