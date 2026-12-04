# OCF-HR09 — Workforce intelligence

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OCF-HR09

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR09) and adapted to Financials; people, records and amounts are fictional. **Enterprise sponsors:** OCF-P05, OCF-P07. **Master anchors:** OCF-M03, OCF-M10, OCF-M11, OCF-M18. **Lead:** Nadia Fernandes.

**Teaching profile:** OmniCapital Financial Group Ltd · 32 countries (fictional) · Banking, insurance, wealth, payments and markets.

### A — Understand (master 01–04)
**Mission:** **Turn trusted workforce data into explainable decisions and measurable action, not employee surveillance.**
OmniCapital Financial Group provides banking, insurance, wealth, payments and markets services in 32 countries.

**Incident:** A workforce view reports twelve for a financial crime team. There are ten people with twelve employments, and some are not cleared for the investigation queue.

**Personas and proposed decision rights:**
- **OCF-HR09-P01 — Nadia Fernandes, Group Chief Human Resources Officer:** Accountable workforce views across legal entities. Same name as enterprise persona OCF-P07. Proposed domain design owner; sponsor approves funding.
- **OCF-HR09-P02 — Omar Haddad, Group Chief Financial Officer:** Workforce and cost figures that reconcile. Same name as enterprise persona OCF-P10. Domain counterpart; validate authority during discovery.
- **OCF-HR09-P03 — Priya Nair, Workforce Data Product Manager:** Lineage across HR, clearance and finance. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OCF-HR09-P04 — Elisa Romano, Employee Privacy Representative:** No opaque prediction, hidden scoring or surveillance. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OCF-HR09-P05 — Ravi Patel, Financial Crime Operations Director:** Cleared investigator capacity and actions. Same name as enterprise persona OCF-P14. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Reporting twelve flatters capacity and weakens the hiring case. Adding names and productivity scores invades privacy and invites bias.

**Discovery questions:** Is the figure people or employments? Who is cleared for the work? May individual productivity be shown? Which teams are too small to display? What may an agent draft, and what must a person decide?

**Today:** Employments reported as headcount; Clearance held in a separate system; Legal entities define roles differently; Productivity extracts shared by email; Finance and HR totals differ; Sensitive teams visible by filter.

**Options:** keep local reporting under control; move to one enterprise metric model; or use a governed common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OCF-HR09-CAP01 capability group:** decision inventory; metric definition; data quality and lineage; reporting; access and cohort protection; planning scenarios; action review.

**OCF-HR09-VS01 value stream:** Decision need → define metric → govern data → analyze → decide → evaluate.

**Information objects:** metric definition; as-of date; population; lineage; forecast horizon; cohort; decision log. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central and domain applications own source facts; SAP SuccessFactors Story reports read live SuccessFactors data; People Intelligence and planning tools are separately licensed options; analytics never overwrites a source fact. Subscription and tool availability must be verified. This is a proposed design, not a configured tenant.

**OCF-HR09-ADR01 (proposed):** Show people, employments and cleared capacity separately, keep individual scoring out and record the finance and operations decision.

### D — Transformation (master 13–16)
**OCF-HR09-DC-REQ01:** every published measure states its population, as-of date, definition version and lineage. **OCF-HR09-DC-REQ02:** a missing, conflicting or suppressed value stays visible as such to an accountable owner and is never averaged or inferred.

**OCF-HR09-DC-EXP01 — delivery experiment:** with synthetic data, answer one real decision for a small population, replay the decision scenes, reconcile totals to source records and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; data, privacy, security and employee representation owners accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Twelve or Ten:** A hiring case is built on twelve records that represent ten people.
- **The Productivity List:** A leader asks for investigators ranked by cases closed.
- **Across the Wall:** A report author can see a restricted team in another legal entity.

**OCF-HR09-DC-T01 test portfolio:** Twelve or Ten; The Productivity List; concurrent employments; stale load; small-cohort filter; reorganised hierarchy. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Rows affected | Expected handling |
|---|---|---|---|
| OCF-HR09-R01 | Twelve or Ten | 10 | Separate the units and show the date |
| OCF-HR09-R02 | The Productivity List | 4 | Named decision; no individual inference |
| OCF-HR09-R03 | Across the Wall | 3 | Suppress or refuse, with the reason |
| OCF-HR09-R04 | One source feed arrives late | 12 | Show freshness and hold the total |
| OCF-HR09-R05 | Reconciled measure, comparison case | 8 | Publish with definition and lineage |

**Design areas to test:** control decision, purpose, prohibited use; hiring and capacity decision, owner, action; person, employment, legal entity, validity; measure, formula, entity, owner, version; headcount, FTE, cleared capacity, vacancy; as-of date, period end, entity, valid from; entity, function, parent, effective date; field, entity, error, owner, due date; clearance, training, case queue, person key; contractor, vendor, access, period; report, owner, audience, review date; query, join, filter, entity; threshold, owner, action, due date; team size, filter, suppression, export; role, entity population, field, action; file, recipient, schedule, expiry; attribute, legal basis, aggregation; data product, entitlement, refresh; source count, loaded count, rejects, time; scenario, backlog, cleared supply, range; signal, features, error, review; question, definition, citation, log; report, usage, owner, target; release note, regression, certification; decision, evidence, action, result.

**Simulation:** act as Nadia Fernandes; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OCF-HR09-DC-KPI01:** Metric consistency = published metric instances that reconcile / instances tested; pair with open quality defects and failed cohort or access tests. Baseline and target are not set.

**Trace:** OCF-HR09-CAP01 → OCF-HR09-VS01 → OCF-HR09-DC-REQ01/02 → OCF-HR09-ADR01 → OCF-HR09-DC-EXP01 → OCF-HR09-DC-T01 → OCF-HR09-DC-KPI01. **OCF-HR09-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR09-AWI9-Architecting-Workforce-Intelligence/07-HR09-FIN-financials/0-The-Origin-Story/sprint/financials-workforce-intelligence-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR09 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR09-AWI9-Architecting-Workforce-Intelligence/intelligence-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr09-people-analytics.md) · [matching Notion HR09 page](https://app.notion.com/p/bde6f1e25a7448f4a217e397b4dbf790).
