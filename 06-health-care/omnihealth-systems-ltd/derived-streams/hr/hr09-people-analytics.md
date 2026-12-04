# OHS-HR09 — Workforce intelligence

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OHS-HR09

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR09) and adapted to Health Care; people, records and amounts are fictional. **Enterprise sponsors:** OHS-P03, OHS-P06, OHS-P07. **Master anchors:** OHS-M03, OHS-M11, OHS-M18, OHS-M19. **Lead:** Dr. Arjun Mehta.

**Teaching profile:** OmniHealth Systems Ltd · 126,000 employees (fictional) · 19 countries.

### A — Understand (master 01–04)
**Mission:** **Turn trusted workforce data into explainable decisions and measurable action, not employee surveillance.**
OmniHealth Systems runs hospitals, clinics, diagnostic centres, pharmacy, digital health and research with 126,000 employees in 19 countries.

**Incident:** A synthetic dashboard shows ten workforce records for a diagnostic service. A clinical leader asks whether ten people are available. The rows are nine people, one with two employments, and readiness is unknown.

**Personas and proposed decision rights:**
- **OHS-HR09-P01 — Dr. Arjun Mehta, Group Chief Human Resources Officer:** Workforce views that never overstate safe capacity. Same name as enterprise persona OHS-P04. Proposed domain design owner; sponsor approves funding.
- **OHS-HR09-P02 — Dr. Amina Okafor, Chief Clinical Operations Officer:** Whether people are actually ready for care coordination. Same name as enterprise persona OHS-P07. Domain counterpart; validate authority during discovery.
- **OHS-HR09-P03 — Samira Khan, Identity and Data Governance Lead:** Lineage and linkage across HR sources. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OHS-HR09-P04 — Hannelore Fuchs, Employee Privacy Representative:** No opaque prediction, hidden scoring or surveillance. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OHS-HR09-P05 — Rebecca Stein, Clinical Department Manager:** Actions that reduce burden. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Treating records as capacity can overstate safe cover. Discarding the dashboard leaves leaders with less information.

**Discovery questions:** Are these people, employments or FTE? Who supplies readiness and privilege evidence? Which clinical teams are too small to show? What must never enter a workforce view? What may an agent draft, and what must a person decide?

**Today:** Employment rows read as people; Rosters and privileges held separately; Credential dates kept by department; Small specialist teams in dashboards; Manual establishment returns; Burden data without action owners.

**Options:** keep local reporting under control; move to one enterprise metric model; or use a governed common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OHS-HR09-CAP01 capability group:** decision inventory; metric definition; data quality and lineage; reporting; access and cohort protection; planning scenarios; action review.

**OHS-HR09-VS01 value stream:** Decision need → define metric → govern data → analyze → decide → evaluate.

**Information objects:** metric definition; as-of date; population; lineage; forecast horizon; cohort; decision log. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central and domain applications own source facts; SAP SuccessFactors Story reports read live SuccessFactors data; People Intelligence and planning tools are separately licensed options; analytics never overwrites a source fact. Subscription and tool availability must be verified. This is a proposed design, not a configured tenant.

**OHS-HR09-ADR01 (proposed):** Publish people, employments and contracted FTE separately with dates and lineage, and withhold a staffing conclusion until readiness owners supply their evidence.

### D — Transformation (master 13–16)
**OHS-HR09-DC-REQ01:** every published measure states its population, as-of date, definition version and lineage. **OHS-HR09-DC-REQ02:** a missing, conflicting or suppressed value stays visible as such to an accountable owner and is never averaged or inferred.

**OHS-HR09-DC-EXP01 — delivery experiment:** with synthetic data, answer one real decision for a small population, replay the decision scenes, reconcile totals to source records and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; data, privacy, security and employee representation owners accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Ten Rows Nine People:** A dashboard of ten records is used to claim ten available staff.
- **The Rare Specialty:** A drill-down isolates a two-person specialist team with absence indicators.
- **Readiness Unknown:** A staffing request assumes privilege and credential status that no owner has confirmed.

**OHS-HR09-DC-T01 test portfolio:** Ten Rows Nine People; The Rare Specialty; concurrent employments; stale load; small-cohort filter; reorganised hierarchy. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Rows affected | Expected handling |
|---|---|---|---|
| OHS-HR09-R01 | Ten Rows Nine People | 10 | Separate the units and show the date |
| OHS-HR09-R02 | The Rare Specialty | 4 | Named decision; no individual inference |
| OHS-HR09-R03 | Readiness Unknown | 3 | Suppress or refuse, with the reason |
| OHS-HR09-R04 | One source feed arrives late | 12 | Show freshness and hold the total |
| OHS-HR09-R05 | Reconciled measure, comparison case | 8 | Publish with definition and lineage |

**Design areas to test:** care decision, purpose, prohibited use; care coordination decision, owner, action; person, employment, assignment, facility, validity; measure, formula, facility, owner, version; headcount, contracted FTE, post, vacancy; as-of date, roster period, facility, valid from; facility, department, service line, effective date; field, department, error, owner, due date; credential, privilege, roster, person key; agency, locum, assignment, period; report, owner, audience, review date; query, join, filter, effective date; threshold, owner, action, due date; team size, filter, suppression, export; role, facility population, field, action; file, recipient, schedule, expiry; attribute, legal basis, aggregation; data product, entitlement, refresh; source count, loaded count, rejects, time; scenario, demand, competence, range; signal, features, error, review; question, definition, citation, log; report, usage, owner, target; release note, regression, certification; decision, evidence, action, result.

**Simulation:** act as Dr. Arjun Mehta; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OHS-HR09-DC-KPI01:** Metric consistency = published metric instances that reconcile / instances tested; pair with open quality defects and failed cohort or access tests. Baseline and target are not set.

**Trace:** OHS-HR09-CAP01 → OHS-HR09-VS01 → OHS-HR09-DC-REQ01/02 → OHS-HR09-ADR01 → OHS-HR09-DC-EXP01 → OHS-HR09-DC-T01 → OHS-HR09-DC-KPI01. **OHS-HR09-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR09-AWI9-Architecting-Workforce-Intelligence/06-HR09-HC-health-care/0-The-Origin-Story/sprint/health-care-workforce-intelligence-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR09 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR09-AWI9-Architecting-Workforce-Intelligence/intelligence-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr09-people-analytics.md) · [matching Notion HR09 page](https://app.notion.com/p/3d0ce6de60898128a1bdd0d7684bc73e).
