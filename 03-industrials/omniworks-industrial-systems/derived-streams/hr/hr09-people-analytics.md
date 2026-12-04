# OW-HR09 — Workforce intelligence

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OW-HR09

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR09) and adapted to Industrials; people, records and amounts are fictional. **Lead:** Vikram Desai.

**Teaching profile:** OmniWorks Industrial Systems Ltd · 74,000 employees (fictional) · 36 countries.

### A — Understand (master 01–04)
**Mission:** **Turn trusted workforce data into explainable decisions and measurable action, not employee surveillance.**
OmniIndustrial Systems manufactures and services equipment with 74,000 employees in 36 countries. Technicians move between plants, depots and customer sites, and some hold two assignments.

**Incident:** A service capacity dashboard counts a technician with two assignments twice, adds a contractor and shows an attrition signal. A leader asks for the names of those flagged.

**Personas and proposed decision rights:**
- **OW-HR09-P01 — Vikram Desai, Chief Workforce Intelligence Officer:** Decision value, metric governance and privacy across plants and depots. Name taken from the sprint or added for this synthetic case. Proposed domain design owner; sponsor approves funding.
- **OW-HR09-P02 — Monika Bauer, Service Operations President:** Capacity and skill views for customer commitments. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OW-HR09-P03 — Idris Bello, Workforce Data Product Manager:** Reconciled people, assignments and hierarchies. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OW-HR09-P04 — Claire Dubois, Employee Privacy Representative:** No opaque prediction, hidden scoring or surveillance. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OW-HR09-P05 — Akira Mori, Service Depot Manager:** Actions a depot can actually take. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Naming individuals looks like decisive retention action and can brand people with an unexplained score. Ignoring the signal leaves a real capability risk.

**Discovery questions:** Is the unit a person, an assignment or an FTE? Do contractors count toward committed capacity? May a leader see names behind a signal? Which depots are too small to show? What may an agent draft, and what must a person decide?

**Today:** Assignments counted as people; Contractor files kept by depot; Qualifications tracked in local tools; Overtime used as a capacity proxy; Dashboards without owners; Retention concerns raised from anecdote.

**Options:** keep local reporting under control; move to one enterprise metric model; or use a governed common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OW-HR09-CAP01 capability group:** decision inventory; metric definition; data quality and lineage; reporting; access and cohort protection; planning scenarios; action review.

**OW-HR09-VS01 value stream:** Decision need → define metric → govern data → analyze → decide → evaluate.

**Information objects:** metric definition; as-of date; population; lineage; forecast horizon; cohort; decision log. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central and domain applications own source facts; SAP SuccessFactors Story reports read live SuccessFactors data; People Intelligence and planning tools are separately licensed options; analytics never overwrites a source fact. Subscription and tool availability must be verified. This is a proposed design, not a configured tenant.

**OW-HR09-ADR01 (proposed):** Reconcile people, assignments and contractors, answer the capacity question in aggregate with assumptions and keep individual scores out of use.

### D — Transformation (master 13–16)
**OW-HR09-DC-REQ01:** every published measure states its population, as-of date, definition version and lineage. **OW-HR09-DC-REQ02:** a missing, conflicting or suppressed value stays visible as such to an accountable owner and is never averaged or inferred.

**OW-HR09-DC-EXP01 — delivery experiment:** with synthetic data, answer one real decision for a small population, replay the decision scenes, reconcile totals to source records and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; data, privacy, security and employee representation owners accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **The Double Technician:** One technician with two assignments inflates depot capacity before a contract commitment.
- **The Name List:** A leader asks for the names an attrition signal has flagged in a service team.
- **The Contractor Assumption:** The staffing plan assumes contractor renewal that nobody has confirmed.

**OW-HR09-DC-T01 test portfolio:** The Double Technician; The Name List; concurrent employments; stale load; small-cohort filter; reorganised hierarchy. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Rows affected | Expected handling |
|---|---|---|---|
| OW-HR09-R01 | The Double Technician | 10 | Separate the units and show the date |
| OW-HR09-R02 | The Name List | 4 | Named decision; no individual inference |
| OW-HR09-R03 | The Contractor Assumption | 3 | Suppress or refuse, with the reason |
| OW-HR09-R04 | One source feed arrives late | 12 | Show freshness and hold the total |
| OW-HR09-R05 | Reconciled measure, comparison case | 8 | Publish with definition and lineage |

**Design areas to test:** service commitment, purpose, prohibited use; contract decision, owner, threshold, action; person, assignment, depot, role, validity; measure, formula, region, owner, version; headcount, FTE, assignment, contractor, vacancy; as-of date, quarter, depot, valid from; depot, region, parent, effective date; field, depot, error, owner, due date; qualification, time, project, person key; vendor, assignment, hours, qualification; report, owner, audience, review date; query, join, filter, qualification expiry; threshold, owner, action, due date; team size, filter, suppression, export; role, region population, field, action; file, recipient, schedule, expiry; attribute, legal basis, aggregation; data product, entitlement, refresh; source count, loaded count, rejects, time; scenario, contract demand, supply, range; signal, features, error, review; question, definition, citation, log; report, usage, owner, target; release note, regression, certification; decision, evidence, action, result.

**Simulation:** act as Vikram Desai; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OW-HR09-DC-KPI01:** Metric consistency = published metric instances that reconcile / instances tested; pair with open quality defects and failed cohort or access tests. Baseline and target are not set.

**Trace:** OW-HR09-CAP01 → OW-HR09-VS01 → OW-HR09-DC-REQ01/02 → OW-HR09-ADR01 → OW-HR09-DC-EXP01 → OW-HR09-DC-T01 → OW-HR09-DC-KPI01. **OW-HR09-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR09-AWI9-Architecting-Workforce-Intelligence/03-HR09-IND-industrials/0-The-Origin-Story/sprint/industrials-hr09-origin-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR09 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR09-AWI9-Architecting-Workforce-Intelligence/intelligence-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr09-people-analytics.md) · [matching Notion HR09 page](https://app.notion.com/p/6f507b5627f241ceb41db3733fd87889).
