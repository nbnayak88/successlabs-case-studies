# OGU-HR09 — Workforce intelligence

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OGU-HR09

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR09) and adapted to Utilities; people, records and amounts are fictional. **Enterprise sponsors:** OGU-P04, OGU-P07, OGU-P08. **Master anchors:** OGU-M03, OGU-M09, OGU-M11, OGU-M18. **Lead:** Arjun Mehta.

**Teaching profile:** OmniGrid Utilities Ltd · 38,000 employees (fictional) · 17 countries.

### A — Understand (master 01–04)
**Mission:** **Turn trusted workforce data into explainable decisions and measurable action, not employee surveillance.**
OmniGrid Utilities runs networks, plants, field services and control centres with 38,000 employees in 17 countries.

**Incident:** Before storm season a report shows ample headcount for a region. The outage director finds that crew qualifications, rest status and contractor availability are unknown or held elsewhere.

**Personas and proposed decision rights:**
- **OGU-HR09-P01 — Arjun Mehta, Chief Workforce Intelligence Officer:** Readiness views that do not overstate. Same name as enterprise persona OGU-P04. Proposed domain design owner; sponsor approves funding.
- **OGU-HR09-P02 — Marcus Okoro, Outage and Field Services Director:** Qualified crews that can actually be sent. Same name as enterprise persona OGU-P08. Domain counterpart; validate authority during discovery.
- **OGU-HR09-P03 — Deepa Krishnan, Asset and Grid Data Lead:** Lineage across HR, authorisation and dispatch. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OGU-HR09-P04 — Annika Sjoberg, Employee Privacy Representative:** No opaque prediction, hidden scoring or surveillance. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OGU-HR09-P05 — Rafael Santos, Depot Manager:** Actions before storm season. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** A headcount-based figure reassures the board and can fail during an outage. Individual availability tracking feels precise and intrudes on people.

**Discovery questions:** What makes a crew qualified and available? Which facts come from dispatch rather than HR? What must stay confidential for security? Which small depots must be suppressed? What may an agent draft, and what must a person decide?

**Today:** Headcount reported as readiness; Authorisations tracked by operations; Contractor crews listed by phone; Regional hierarchies differ; Resilience figures built by hand; Sensitive asset roles visible in reports.

**Options:** keep local reporting under control; move to one enterprise metric model; or use a governed common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OGU-HR09-CAP01 capability group:** decision inventory; metric definition; data quality and lineage; reporting; access and cohort protection; planning scenarios; action review.

**OGU-HR09-VS01 value stream:** Decision need → define metric → govern data → analyze → decide → evaluate.

**Information objects:** metric definition; as-of date; population; lineage; forecast horizon; cohort; decision log. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central and domain applications own source facts; SAP SuccessFactors Story reports read live SuccessFactors data; People Intelligence and planning tools are separately licensed options; analytics never overwrites a source fact. Subscription and tool availability must be verified. This is a proposed design, not a configured tenant.

**OGU-HR09-ADR01 (proposed):** Report headcount, qualified people and confirmed crew availability separately, show unknowns and leave dispatch authority with operations.

### D — Transformation (master 13–16)
**OGU-HR09-DC-REQ01:** every published measure states its population, as-of date, definition version and lineage. **OGU-HR09-DC-REQ02:** a missing, conflicting or suppressed value stays visible as such to an accountable owner and is never averaged or inferred.

**OGU-HR09-DC-EXP01 — delivery experiment:** with synthetic data, answer one real decision for a small population, replay the decision scenes, reconcile totals to source records and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; data, privacy, security and employee representation owners accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **The Healthy Total:** Headcount looks sufficient but qualified crew numbers cannot be confirmed.
- **The Critical Role List:** A board pack proposes naming holders of critical control-room roles.
- **The Contractor Promise:** Resilience figures include contractor crews with no confirmed commitment.

**OGU-HR09-DC-T01 test portfolio:** The Healthy Total; The Critical Role List; concurrent employments; stale load; small-cohort filter; reorganised hierarchy. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Rows affected | Expected handling |
|---|---|---|---|
| OGU-HR09-R01 | The Healthy Total | 10 | Separate the units and show the date |
| OGU-HR09-R02 | The Critical Role List | 4 | Named decision; no individual inference |
| OGU-HR09-R03 | The Contractor Promise | 3 | Suppress or refuse, with the reason |
| OGU-HR09-R04 | One source feed arrives late | 12 | Show freshness and hold the total |
| OGU-HR09-R05 | Reconciled measure, comparison case | 8 | Publish with definition and lineage |

**Design areas to test:** resilience decision, purpose, prohibited use; resilience and hiring decision, owner, action; person, employment, depot, role, validity; measure, formula, region, owner, version; headcount, qualified, available, crew, vacancy; as-of date, season, region, valid from; region, depot, network area, effective date; field, depot, error, owner, due date; authorisation, roster, dispatch, person key; contractor, framework, crew, confirmation; report, owner, audience, review date; query, join, filter, qualification expiry; threshold, owner, action, due date; team size, filter, suppression, export; role, region population, field, action; file, recipient, schedule, expiry; attribute, legal basis, aggregation; data product, entitlement, refresh; source count, loaded count, rejects, time; scenario, storm demand, crew supply, range; signal, features, error, review; question, definition, citation, log; report, usage, owner, target; release note, regression, certification; decision, evidence, action, result.

**Simulation:** act as Arjun Mehta; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OGU-HR09-DC-KPI01:** Metric consistency = published metric instances that reconcile / instances tested; pair with open quality defects and failed cohort or access tests. Baseline and target are not set.

**Trace:** OGU-HR09-CAP01 → OGU-HR09-VS01 → OGU-HR09-DC-REQ01/02 → OGU-HR09-ADR01 → OGU-HR09-DC-EXP01 → OGU-HR09-DC-T01 → OGU-HR09-DC-KPI01. **OGU-HR09-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR09-AWI9-Architecting-Workforce-Intelligence/10-HR09-UT-utilities/0-The-Origin-Story/sprint/utilities-hr09-origin-story.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR09 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR09-AWI9-Architecting-Workforce-Intelligence/intelligence-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr09-people-analytics.md) · [matching Notion HR09 page](https://app.notion.com/p/3d0ce6de608981db8eaec5271a0beeac).
