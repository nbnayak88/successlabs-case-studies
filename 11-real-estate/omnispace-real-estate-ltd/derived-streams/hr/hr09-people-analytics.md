# OSP-HR09 — Workforce intelligence

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OSP-HR09

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR09) and adapted to Real Estate; people, records and amounts are fictional. **Enterprise sponsors:** OSP-P06, OSP-P07, OSP-P14. **Master anchors:** OSP-M03, OSP-M10, OSP-M11, OSP-M18. **Lead:** Nadia Fernandes.

**Teaching profile:** OmniSpace Real Estate Ltd · 19,000 employees (fictional) · 24 countries.

### A — Understand (master 01–04)
**Mission:** **Turn trusted workforce data into explainable decisions and measurable action, not employee surveillance.**
OmniEstate manages, develops and services property with 19,000 employees in 24 countries.

**Incident:** A portfolio dashboard shows fourteen for twelve people, adds contractor work orders as staff and lets a viewer filter to a two-person property team.

**Personas and proposed decision rights:**
- **OSP-HR09-P01 — Nadia Fernandes, Group Chief Human Resources Officer:** Portfolio views that respect small teams. Same name as enterprise persona OSP-P06. Proposed domain design owner; sponsor approves funding.
- **OSP-HR09-P02 — Maya Patel, Property Operations Director:** Capacity per portfolio without copied records. Same name as enterprise persona OSP-P03. Domain counterpart; validate authority during discovery.
- **OSP-HR09-P03 — Carlos Vega, Enterprise Data and ESG Lead:** Lineage across HR, property and vendor data. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OSP-HR09-P04 — Heidi Brandt, Employee Privacy Representative:** No opaque prediction, hidden scoring or surveillance. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OSP-HR09-P05 — Imran Siddiqui, Site Facilities Manager:** Actions for a small property team. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** A single number per site is easy to present and mixes facts that mean different things. Small property teams are easily identified.

**Discovery questions:** What is the unit for a property figure? Do work orders belong in workforce data? How are two-person sites reported? Which figures may a client see? What may an agent draft, and what must a person decide?

**Today:** Employments counted as people; Work orders treated as staff; Two-person sites visible; Property and HR hierarchies differ; Client packs built by hand; Sustainability figures lack lineage.

**Options:** keep local reporting under control; move to one enterprise metric model; or use a governed common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OSP-HR09-CAP01 capability group:** decision inventory; metric definition; data quality and lineage; reporting; access and cohort protection; planning scenarios; action review.

**OSP-HR09-VS01 value stream:** Decision need → define metric → govern data → analyze → decide → evaluate.

**Information objects:** metric definition; as-of date; population; lineage; forecast horizon; cohort; decision log. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central and domain applications own source facts; SAP SuccessFactors Story reports read live SuccessFactors data; People Intelligence and planning tools are separately licensed options; analytics never overwrites a source fact. Subscription and tool availability must be verified. This is a proposed design, not a configured tenant.

**OSP-HR09-ADR01 (proposed):** Separate employees, employments and contractor work, aggregate small properties and state what the figure cannot show.

### D — Transformation (master 13–16)
**OSP-HR09-DC-REQ01:** every published measure states its population, as-of date, definition version and lineage. **OSP-HR09-DC-REQ02:** a missing, conflicting or suppressed value stays visible as such to an accountable owner and is never averaged or inferred.

**OSP-HR09-DC-EXP01 — delivery experiment:** with synthetic data, answer one real decision for a small population, replay the decision scenes, reconcile totals to source records and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; data, privacy, security and employee representation owners accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Fourteen for Twelve:** A portfolio total counts concurrent employments as extra people.
- **The Two-Person Property:** A client pack drills into a site with two employees.
- **The Work Order Row:** Contractor work orders are added to employee capacity.

**OSP-HR09-DC-T01 test portfolio:** Fourteen for Twelve; The Two-Person Property; concurrent employments; stale load; small-cohort filter; reorganised hierarchy. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Rows affected | Expected handling |
|---|---|---|---|
| OSP-HR09-R01 | Fourteen for Twelve | 10 | Separate the units and show the date |
| OSP-HR09-R02 | The Two-Person Property | 4 | Named decision; no individual inference |
| OSP-HR09-R03 | The Work Order Row | 3 | Suppress or refuse, with the reason |
| OSP-HR09-R04 | One source feed arrives late | 12 | Show freshness and hold the total |
| OSP-HR09-R05 | Reconciled measure, comparison case | 8 | Publish with definition and lineage |

**Design areas to test:** portfolio decision, purpose, prohibited use; portfolio and client decision, owner, action; person, employment, property assignment, validity; measure, formula, portfolio, owner, version; headcount, FTE, work order, vacancy; as-of date, reporting period, property, valid from; property, portfolio, org unit, effective date; field, property, error, owner, due date; property system, time, vendor, mapping key; vendor, work order, hours, property; report, owner, audience, review date; query, join, filter, allocation; threshold, owner, action, due date; team size, filter, suppression, export; role, portfolio population, field, action; file, recipient, schedule, expiry; attribute, legal basis, aggregation; data product, entitlement, refresh; source count, loaded count, rejects, time; scenario, portfolio demand, supply, range; signal, features, error, review; question, definition, citation, log; report, usage, owner, target; release note, regression, certification; decision, evidence, action, result.

**Simulation:** act as Nadia Fernandes; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OSP-HR09-DC-KPI01:** Metric consistency = published metric instances that reconcile / instances tested; pair with open quality defects and failed cohort or access tests. Baseline and target are not set.

**Trace:** OSP-HR09-CAP01 → OSP-HR09-VS01 → OSP-HR09-DC-REQ01/02 → OSP-HR09-ADR01 → OSP-HR09-DC-EXP01 → OSP-HR09-DC-T01 → OSP-HR09-DC-KPI01. **OSP-HR09-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR09-AWI9-Architecting-Workforce-Intelligence/11-HR09-RE-real-estate/0-The-Origin-Story/sprint/real-estate-workforce-intelligence-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR09 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR09-AWI9-Architecting-Workforce-Intelligence/intelligence-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr09-people-analytics.md) · [matching Notion HR09 page](https://app.notion.com/p/3cdce6de608981fc83c0ee99bda905cf).
