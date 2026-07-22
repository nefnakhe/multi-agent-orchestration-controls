# Control Mapping — Multi-Agent Orchestration

The orchestration controls mapped to NIST AI RMF, the EU AI Act, and ISO/IEC 42001. Framework references indicate where a control fits; they are not a formal conformity assessment.

---

## 1. Three-tier authority (authority decreases as blast radius increases)

| Framework | Where it maps |
|---|---|
| NIST AI RMF | GOVERN 1.2 (roles & authority), MANAGE 2.2 |
| EU AI Act | Art. 14 (human oversight design), Art. 26 (deployer duties) |
| ISO/IEC 42001 | Annex A.3 (roles & responsibilities), A.9 (access) |

## 2. Autonomy gate (read-autonomous, act-human-gated)

| Framework | Where it maps |
|---|---|
| NIST AI RMF | **MANAGE 2.3 (supersede/deactivate), GOVERN 1.4** |
| EU AI Act | **Art. 14 (human oversight)** — a human decides before production effect |
| ISO/IEC 42001 | Annex A.8 (human oversight) |

## 3. Tenant-boundary enforcement (orchestrator never crosses tenants)

| Framework | Where it maps |
|---|---|
| NIST AI RMF | MAP 4, MANAGE 2.1 (blast-radius containment) |
| EU AI Act | Art. 15 (robustness & cybersecurity) |
| ISO/IEC 42001 | Annex A.6 (lifecycle), A.10 (data/third-party) |

## 4. Least privilege per tier (declared integrations only)

| Framework | Where it maps |
|---|---|
| NIST AI RMF | MANAGE 2.2, GOVERN 1.2 |
| EU AI Act | Art. 15 (cybersecurity) |
| ISO/IEC 42001 | Annex A.9 (access to AI resources) |

## 5. Tiered incident response with SLAs

| Framework | Where it maps |
|---|---|
| NIST AI RMF | **MANAGE 4.1 (post-deployment monitoring & response)**, MEASURE 2 |
| EU AI Act | Art. 26 (deployer monitoring), Art. 72 (post-market monitoring intent) |
| ISO/IEC 42001 | Clause 9 (performance evaluation), Annex A.6 |

## 6. Verify-after-fix + eval-gated change control

| Framework | Where it maps |
|---|---|
| NIST AI RMF | MANAGE 2.2, MEASURE 2.x |
| EU AI Act | Art. 9 (risk management system), Art. 15 (testing) |
| ISO/IEC 42001 | Clause 8 (operational control), Clause 10 (improvement) |

## 7. Audited approvals + structured incident records

| Framework | Where it maps |
|---|---|
| NIST AI RMF | MEASURE 2, MANAGE 4.1 |
| EU AI Act | **Art. 12 (logging / record-keeping)** |
| ISO/IEC 42001 | Annex A.5 (documented information) |

## 8. Compounding fix-propagation loop

| Framework | Where it maps |
|---|---|
| NIST AI RMF | GOVERN 1.5 (continuous improvement), MANAGE 4 |
| EU AI Act | Art. 72 (post-market monitoring intent) |
| ISO/IEC 42001 | Clause 10 (improvement) |

---

Pick any row and ask me to walk shipped-control → framework obligation → the failure it prevents. See [AUTONOMY-GATE.md](./AUTONOMY-GATE.md), [INCIDENT-RESPONSE.md](./INCIDENT-RESPONSE.md), [THREAT-MODEL.md](./THREAT-MODEL.md).
