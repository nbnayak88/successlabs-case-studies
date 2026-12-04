# OVC-HR09 — Workforce intelligence

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OVC-HR09

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR09) and adapted to Consumer Discretionary; people, records and amounts are fictional. **Enterprise sponsors:** OVC-P04, OVC-P05, OVC-P08, OVC-P09, OVC-P10, OVC-P16. **Master anchors:** OVC-M03, OVC-M09, OVC-M10, OVC-M15, OVC-M18. **Lead:** Aditya Rao.

**Teaching profile:** OmniVibe Consumer Ltd · 72,000 employees (fictional) · 48 countries.

### A — Understand (master 01–04)
**Mission:** **Turn trusted workforce data into explainable decisions and measurable action, not employee surveillance.**
OmniConsumer Retail operates stores, fulfilment centres, brands and franchise partnerships with 72,000 employees in 48 countries.

**Incident:** A pilot dashboard shows trained stores selling more. It mixes franchise rows with employees, includes a team small enough to identify and presents the pattern as cause.

**Personas and proposed decision rights:**
- **OVC-HR09-P01 — Aditya Rao, Chief Human Resources Officer:** Evidence strong enough to fund a rollout. Name taken from the sprint or added for this synthetic case. Proposed domain design owner; sponsor approves funding.
- **OVC-HR09-P02 — Oliver Brooks, Store Operations President:** Capacity and capability views for peak trading. Same name as enterprise persona OVC-P06. Domain counterpart; validate authority during discovery.
- **OVC-HR09-P03 — Nikhil Das, HR Data Lead:** Clean populations across employees, seasonal and franchise rows. Same name as enterprise persona OVC-P16. Domain counterpart; validate authority during discovery.
- **OVC-HR09-P04 — Camille Laurent, Employee Privacy Representative:** No opaque prediction, hidden scoring or surveillance. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OVC-HR09-P05 — Nadia Rahman, Store Manager:** A few actions that help the team. Same name as enterprise persona OVC-P05. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** A confident causal story wins budget and may be wrong. A cautious answer risks losing the window.

**Discovery questions:** Who belongs in the pilot population? May franchise workers appear at all? What would show training caused the change? Which teams are too small to display? What may an agent draft, and what must a person decide?

**Today:** Franchise and employee rows mixed; Seasonal workers counted inconsistently; Sales and training joined by store name; Small teams visible in drill-downs; Pilot stores chosen by volunteers; Rankings shared in chat.

**Options:** keep local reporting under control; move to one enterprise metric model; or use a governed common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OVC-HR09-CAP01 capability group:** decision inventory; metric definition; data quality and lineage; reporting; access and cohort protection; planning scenarios; action review.

**OVC-HR09-VS01 value stream:** Decision need → define metric → govern data → analyze → decide → evaluate.

**Information objects:** metric definition; as-of date; population; lineage; forecast horizon; cohort; decision log. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central and domain applications own source facts; SAP SuccessFactors Story reports read live SuccessFactors data; People Intelligence and planning tools are separately licensed options; analytics never overwrites a source fact. Subscription and tool availability must be verified. This is a proposed design, not a configured tenant.

**OVC-HR09-ADR01 (proposed):** Define the population, remove or label franchise rows, suppress the tiny team and treat the sales link as a hypothesis to test.

### D — Transformation (master 13–16)
**OVC-HR09-DC-REQ01:** every published measure states its population, as-of date, definition version and lineage. **OVC-HR09-DC-REQ02:** a missing, conflicting or suppressed value stays visible as such to an accountable owner and is never averaged or inferred.

**OVC-HR09-DC-EXP01 — delivery experiment:** with synthetic data, answer one real decision for a small population, replay the decision scenes, reconcile totals to source records and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; data, privacy, security and employee representation owners accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **The Franchise Rows:** Franchise workers appear in an employee training and sales view.
- **The Tiny Team:** A store filter leaves two people and a manager wants the export.
- **The Causal Claim:** A deck states training raised sales although pilot stores volunteered and the season changed.

**OVC-HR09-DC-T01 test portfolio:** The Franchise Rows; The Tiny Team; concurrent employments; stale load; small-cohort filter; reorganised hierarchy. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Rows affected | Expected handling |
|---|---|---|---|
| OVC-HR09-R01 | The Franchise Rows | 10 | Separate the units and show the date |
| OVC-HR09-R02 | The Tiny Team | 4 | Named decision; no individual inference |
| OVC-HR09-R03 | The Causal Claim | 3 | Suppress or refuse, with the reason |
| OVC-HR09-R04 | One source feed arrives late | 12 | Show freshness and hold the total |
| OVC-HR09-R05 | Reconciled measure, comparison case | 8 | Publish with definition and lineage |

**Design areas to test:** trading decision, purpose, prohibited use; rollout decision, owner, evidence, action; person, employment, store, season, worker type; measure, formula, banner, owner, version; headcount, FTE, seasonal, vacancy, franchise; as-of date, trading week, store, valid from; store, region, banner, effective date; field, store, error, owner, due date; training, sales source, store key, period; franchise, vendor, role, period; report, owner, audience, review date; query, filter, matched group, calculation; threshold, owner, action, due date; team size, filter, suppression, export; role, store population, field, action; file, recipient, schedule, expiry; attribute, legal basis, aggregation; data product, entitlement, refresh; source count, loaded count, rejects, time; scenario, peak demand, hires, range; signal, features, error, review; question, definition, citation, log; report, usage, owner, target; release note, regression, certification; decision, evidence, action, result.

**Simulation:** act as Aditya Rao; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OVC-HR09-DC-KPI01:** Metric consistency = published metric instances that reconcile / instances tested; pair with open quality defects and failed cohort or access tests. Baseline and target are not set.

**Trace:** OVC-HR09-CAP01 → OVC-HR09-VS01 → OVC-HR09-DC-REQ01/02 → OVC-HR09-ADR01 → OVC-HR09-DC-EXP01 → OVC-HR09-DC-T01 → OVC-HR09-DC-KPI01. **OVC-HR09-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR09-AWI9-Architecting-Workforce-Intelligence/04-HR09-CD-consumer-discretionary/0-The-Origin-Story/sprint/consumer-discretionary-hr09-origin-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR09 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR09-AWI9-Architecting-Workforce-Intelligence/intelligence-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr09-people-analytics.md) · [matching Notion HR09 page](https://app.notion.com/p/3d0ce6de608981718731f2bc549062e0).
