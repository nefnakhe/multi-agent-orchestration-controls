# Multi-Agent Orchestration — Control Architecture

The control architecture and operating doctrine for running autonomous AI agents in production **without letting them touch production unsupervised**. A governance case study in supervised autonomy, blast-radius containment, and eval-gated change control.

I'm a third-party risk / GRC professional. This is the operating doctrine I designed for a multi-tenant AI agent platform — the answer to *"how do you let agents diagnose and fix problems across client environments, and still guarantee a human authorizes anything that changes production?"*

---

## The three tiers

Autonomy is layered so that authority decreases as blast radius increases. Confusing the tiers is how outages and breaches happen, so each has one job.

```
┌──────────────────────────────────────────────────────────────┐
│  OPS AGENT  (cross-tenant — the remote hands)               │
│  Trigger:  alerts from ANY tenant workspace                 │
│  Power:    read/diagnose across all tenant workspaces       │
│  Acts:     diagnoses autonomously, PROPOSES a fix,          │
│            waits for a HUMAN gate before touching prod       │
└──────────────────────────────────────────────────────────────┘
                    ▲ alerts on failure  │ proposes, never applies unsupervised
┌──────────────────────────────────────────────────────────────┐
│  ORCHESTRATOR  (per-tenant)                                 │
│  Trigger:  inbound events for ONE tenant                    │
│  Power:    routes between sub-agents within that tenant     │
│  Acts:     production runtime; NEVER crosses tenant boundary │
└──────────────────────────────────────────────────────────────┘
                    ▲ dispatches
┌──────────────────────────────────────────────────────────────┐
│  SUB-AGENTS  (per-workflow, within one tenant)              │
│  Power:    only the integrations they declare               │
│  Acts:     the actual customer-facing work                  │
└──────────────────────────────────────────────────────────────┘
```

**Architectural rule:** sub-agents never page the ops agent directly. They report to their tenant orchestrator; the orchestrator decides whether a failure warrants paging up. This keeps authority and alert volume bounded at each tier.

## The load-bearing control: the autonomy gate

The cross-tenant ops agent is the most powerful component — it can *read* every tenant's environment. What it **cannot** do without an explicit human approval is the entire point. See **[AUTONOMY-GATE.md](./AUTONOMY-GATE.md)** for the full can/can't-without-approval list. In one line:

> The ops agent diagnoses autonomously and proposes a fix. It cannot write, deploy, restart, modify data, bind OAuth, or message a customer without a human approving first. Every approval is audited.

## What's in this repo

- **[AUTONOMY-GATE.md](./AUTONOMY-GATE.md)** — exactly what each tier may do autonomously vs. what requires a human gate.
- **[INCIDENT-RESPONSE.md](./INCIDENT-RESPONSE.md)** — the tiered alert system (INFO / WARNING / CRITICAL), routing, response SLAs, and the compounding incident-learning loop.
- **[THREAT-MODEL.md](./THREAT-MODEL.md)** — blast radius, tenant-boundary, and privilege threats, with the control that contains each.
- **[CONTROL-MAPPING.md](./CONTROL-MAPPING.md)** — mapped to NIST AI RMF, EU AI Act, ISO/IEC 42001.

## Related

- [ai-agent-governance-regulated-vertical](https://github.com/nefnakhe/ai-agent-governance-regulated-vertical) — the compliance and access controls this orchestration runs under.
- [ai-agent-access-control](https://github.com/nefnakhe/ai-agent-access-control) — the runnable human-in-the-loop gate and audit log.

*Sanitized operating doctrine. Framing is engineering-for-risk-expertise, not commercial.*
