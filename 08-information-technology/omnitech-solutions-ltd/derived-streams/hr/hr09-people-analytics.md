# OTS-HR09 — Workforce intelligence

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OTS-HR09

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR09) and adapted to Information Technology; people, records and amounts are fictional. **Enterprise sponsors:** OTS-P06, OTS-P07, OTS-P13. **Master anchors:** OTS-M03, OTS-M09, OTS-M11, OTS-M18. **Lead:** Nadia Fernandes.

**Teaching profile:** OmniTech Solutions Ltd · 98,000 employees (fictional) · 41 countries.

### A — Understand (master 01–04)
**Mission:** **Turn trusted workforce data into explainable decisions and measurable action, not employee surveillance.**
OmniTech Solutions provides cloud, platform, software, cybersecurity, AI and managed services with 98,000 employees in 41 countries.

**Incident:** A capacity dashboard counts assignments rather than people, shows two for a person with two assignments and displays an attrition indicator for a tiny team.

**Personas and proposed decision rights:**
- **OTS-HR09-P01 — Nadia Fernandes, Group Chief Human Resources Officer:** Forecasts never treated as individual decisions. Same name as enterprise persona OTS-P07. Proposed domain design owner; sponsor approves funding.
- **OTS-HR09-P02 — Marcus Okoro, Group Chief Financial Officer:** Why employee count and project staffing differ. Same name as enterprise persona OTS-P08. Domain counterpart; validate authority during discovery.
- **OTS-HR09-P03 — Ananya Gupta, Data Governance and Knowledge Lead:** Definitions, lineage and access. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OTS-HR09-P04 — Katrin Schulz, Employee Privacy Representative:** No opaque prediction, hidden scoring or surveillance. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OTS-HR09-P05 — Ravi Patel, Delivery Manager:** Actions on capacity this quarter. Same name as enterprise persona OTS-P14. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Using the larger count looks reassuring. Averaging the totals hides the cause. A precise forecast can rest on stale skills.

**Discovery questions:** Which unit answers the staffing question? How fresh are the skills data? Which cohorts must be hidden? Is a prediction justified at all? What may an agent draft, and what must a person decide?

**Today:** Assignments counted as people; Skill profiles out of date; Project tools disagree with HR; Attrition indicators for tiny teams; Forecasts shown as single numbers; Analysts export to personal notebooks.

**Options:** keep local reporting under control; move to one enterprise metric model; or use a governed common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OTS-HR09-CAP01 capability group:** decision inventory; metric definition; data quality and lineage; reporting; access and cohort protection; planning scenarios; action review.

**OTS-HR09-VS01 value stream:** Decision need → define metric → govern data → analyze → decide → evaluate.

**Information objects:** metric definition; as-of date; population; lineage; forecast horizon; cohort; decision log. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central and domain applications own source facts; SAP SuccessFactors Story reports read live SuccessFactors data; People Intelligence and planning tools are separately licensed options; analytics never overwrites a source fact. Subscription and tool availability must be verified. This is a proposed design, not a configured tenant.

**OTS-HR09-ADR01 (proposed):** Separate person, employment, assignment and FTE, restrict the small-cohort view and present capacity as a range with the missing evidence visible.

### D — Transformation (master 13–16)
**OTS-HR09-DC-REQ01:** every published measure states its population, as-of date, definition version and lineage. **OTS-HR09-DC-REQ02:** a missing, conflicting or suppressed value stays visible as such to an accountable owner and is never averaged or inferred.

**OTS-HR09-DC-EXP01 — delivery experiment:** with synthetic data, answer one real decision for a small population, replay the decision scenes, reconcile totals to source records and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; data, privacy, security and employee representation owners accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Two Assignments One Person:** A staffing total doubles a person with two project assignments.
- **The Tiny Team:** An attrition indicator is shown for a team of four.
- **The Stale Skill:** A forecast fills a client need with skills last assessed long ago.

**OTS-HR09-DC-T01 test portfolio:** Two Assignments One Person; The Tiny Team; concurrent employments; stale load; small-cohort filter; reorganised hierarchy. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Rows affected | Expected handling |
|---|---|---|---|
| OTS-HR09-R01 | Two Assignments One Person | 10 | Separate the units and show the date |
| OTS-HR09-R02 | The Tiny Team | 4 | Named decision; no individual inference |
| OTS-HR09-R03 | The Stale Skill | 3 | Suppress or refuse, with the reason |
| OTS-HR09-R04 | One source feed arrives late | 12 | Show freshness and hold the total |
| OTS-HR09-R05 | Reconciled measure, comparison case | 8 | Publish with definition and lineage |

**Design areas to test:** delivery decision, purpose, prohibited use; hiring and staffing decision, owner, action; person, employment, assignment, project, validity; measure, formula, business unit, owner, version; headcount, FTE, allocation, bench, vacancy; as-of date, sprint or quarter, valid from; cost centre, tribe, parent, effective date; field, system, error, owner, due date; project, skill, allocation, person key; contractor, statement of work, role, period; report, owner, audience, review date; query, join, filter, calculation; threshold, owner, action, due date; team size, filter, suppression, export; role, population, field, action; file, recipient, schedule, expiry; attribute, legal basis, aggregation; data product, entitlement, refresh; source count, loaded count, rejects, time; scenario, pipeline demand, supply, range; signal, features, drift, review; question, definition, citation, log; report, usage, owner, target; release note, regression, certification; decision, evidence, action, result.

**Simulation:** act as Nadia Fernandes; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OTS-HR09-DC-KPI01:** Metric consistency = published metric instances that reconcile / instances tested; pair with open quality defects and failed cohort or access tests. Baseline and target are not set.

**Trace:** OTS-HR09-CAP01 → OTS-HR09-VS01 → OTS-HR09-DC-REQ01/02 → OTS-HR09-ADR01 → OTS-HR09-DC-EXP01 → OTS-HR09-DC-T01 → OTS-HR09-DC-KPI01. **OTS-HR09-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR09-AWI9-Architecting-Workforce-Intelligence/08-HR09-IT-information-technology/0-The-Origin-Story/sprint/information-technology-hr09-origin-story.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR09 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR09-AWI9-Architecting-Workforce-Intelligence/intelligence-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr09-people-analytics.md) · [matching Notion HR09 page](https://app.notion.com/p/3d0ce6de60898119a6a2d054522b58db).
