# The Autonomy Gate

Supervised autonomy stated precisely: what each tier may do on its own, and what requires a human to approve first. This is the control that lets agents be genuinely useful (they diagnose and propose across the whole fleet) while guaranteeing that nothing changes production without human authorization.

The governing rule it implements:

> **Never let an AI agent write to production without an explicit human approval gate.**

---

## Cross-tenant ops agent — CAN do autonomously

The most powerful tier, deliberately scoped to *read and reason*, not *act*:

- Read any tenant workspace's logs, telemetry, sub-agent code, and knowledge base
- Run **diagnostic** (read-only) commands — status, logs, test runs
- Search the incident/pattern library for prior identical or similar failures
- Draft a proposed fix (code patch, prompt edit, config change, re-auth)
- Post the diagnosis + proposed fix to the human review channel
- Update its own diagnosis as new information arrives

## Cross-tenant ops agent — CANNOT do without a human gate (HARD)

- Write any file in a tenant workspace
- Deploy any change to a tenant workspace
- Restart any production sub-agent
- Modify any tenant data
- Bind to OAuth on behalf of a tenant
- Send any message to a tenant's customer

**How approval works.** A human approves the specific proposed fix — via an explicit reaction on the proposal or a typed approve command tied to the incident ID. Either path writes an audit entry. Agents diagnose; humans authorize. The agent never approves its own proposal.

## Per-tenant orchestrator — scope

- **May:** route events to sub-agents within its *own* tenant; run the production workflow.
- **May not:** cross a tenant boundary, ever. It has no visibility or authority outside its tenant.

## Sub-agents — scope

- **May:** only the integrations they explicitly declare (least privilege).
- **May not:** page the ops agent directly, or reach any integration they didn't declare.

---

## After every approved fix (accountability loop)

Approval is not the end of the control — the fix has to be verified and recorded:

1. Apply the approved fix.
2. **Verify** it worked — re-run the failing operation, watch for the next event of that type.
3. Write an incident record: what broke, root cause, fix applied, time-to-detect / diagnose / resolve, and whether it's a recurring pattern.
4. If it exposes a *class* of bug, propose a generalized fix for human review — so every tenant inherits the fix.

This is the **compounding loop**: every incident teaches the pattern library, and the fix propagates. See [INCIDENT-RESPONSE.md](./INCIDENT-RESPONSE.md).

---

## Why this is the important artifact

Most "autonomous agent" descriptions describe capability. A governance reviewer cares about the opposite — the *boundary*. This document is that boundary written down as a hard, enumerated, audited gate: the difference between "the agent can fix things" and "the agent can propose fixes that a human authorizes and the system records." Maps to NIST AI RMF MANAGE 2.3 / GOVERN 1.4, EU AI Act Art. 14, ISO/IEC 42001 Annex A.8.
