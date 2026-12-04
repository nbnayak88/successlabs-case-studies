# OMF-HR09 — Workforce intelligence

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OMF-HR09

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR09) and adapted to Materials; people, records and amounts are fictional. **Enterprise sponsors:** OMF-P05, OMF-P16. **Master anchors:** OMF-M03, OMF-M11, OMF-M18, OMF-M19. **Lead:** Arjun Mehta.

**Teaching profile:** OmniForge Materials Ltd · 46,000 employees plus contractors (fictional) · 31 countries.

### A — Understand (master 01–04)
**Mission:** **Turn trusted workforce data into explainable decisions and measurable action, not employee surveillance.**
OmniForge Materials runs cement plants, quarries and production sites with 46,000 employees plus contractors. Workforce facts sit in HR, rosters, training records, contractor files and local spreadsheets.

**Incident:** A group report shows the workforce count rising while a cement plant director reports an uncovered kiln-control shift. The count includes contractor rows and people whose task authorisation is unknown.

**Personas and proposed decision rights:**
- **OMF-HR09-P01 — Arjun Mehta, Group CHRO:** Workforce decisions that stand up across plants and quarries. Same name as enterprise persona OMF-P05. Proposed domain design owner; sponsor approves funding.
- **OMF-HR09-P02 — Nikhil Sen, Cement Plant Director:** A staffing view that shows who is really available for process posts. Same name as enterprise persona OMF-P16. Domain counterpart; validate authority during discovery.
- **OMF-HR09-P03 — Ramesh Pillai, Head of Data Governance and AI:** Reconciled sources, definitions and agent limits. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OMF-HR09-P04 — Ingrid Larsen, Employee Privacy Representative:** No opaque prediction, hidden scoring or surveillance. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OMF-HR09-P05 — Luis Ortega, Quarry Shift Manager:** A few measures that lead to action. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Presenting the higher count suggests capacity that may not exist. Waiting for perfect data leaves the shift risk unaddressed.

**Discovery questions:** Which count answers the capacity question? Do contractors belong in this measure? What makes an operator authorised for a kiln post? Which small crews must be suppressed? What may an agent draft, and what must a person decide?

**Today:** Site spreadsheets define headcount differently; Contractor rows arrive separately; Training and authorisation sit outside HR; Plant hierarchies change without dates; Reports show growth without capacity; Small quarry crews appear in drill-downs.

**Options:** keep local reporting under control; move to one enterprise metric model; or use a governed common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OMF-HR09-CAP01 capability group:** decision inventory; metric definition; data quality and lineage; reporting; access and cohort protection; planning scenarios; action review.

**OMF-HR09-VS01 value stream:** Decision need → define metric → govern data → analyze → decide → evaluate.

**Information objects:** metric definition; as-of date; population; lineage; forecast horizon; cohort; decision log. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central and domain applications own source facts; SAP SuccessFactors Story reports read live SuccessFactors data; People Intelligence and planning tools are separately licensed options; analytics never overwrites a source fact. Subscription and tool availability must be verified. This is a proposed design, not a configured tenant.

**OMF-HR09-ADR01 (proposed):** Separate people, employments, contractors and authorised capacity, show what is unknown and give the staffing decision to a named operations owner.

### D — Transformation (master 13–16)
**OMF-HR09-DC-REQ01:** every published measure states its population, as-of date, definition version and lineage. **OMF-HR09-DC-REQ02:** a missing, conflicting or suppressed value stays visible as such to an accountable owner and is never averaged or inferred.

**OMF-HR09-DC-EXP01 — delivery experiment:** with synthetic data, answer one real decision for a small population, replay the decision scenes, reconcile totals to source records and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; data, privacy, security and employee representation owners accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **The Growing Count:** Group headcount is up but the next kiln shift has no confirmed authorised operator.
- **The Contractor Line:** A capacity report mixes contractor work orders with employees and a hiring decision is due.
- **The Three-Person Crew:** A filter on a remote quarry shows engagement results for three people and an export is requested.

**OMF-HR09-DC-T01 test portfolio:** The Growing Count; The Contractor Line; concurrent employments; stale load; small-cohort filter; reorganised hierarchy. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; amounts are teaching currency units):

| Record | Situation | Rows affected | Expected handling |
|---|---|---|---|
| OMF-HR09-R01 | The Growing Count | 10 | Separate the units and show the date |
| OMF-HR09-R02 | The Contractor Line | 4 | Named decision; no individual inference |
| OMF-HR09-R03 | The Three-Person Crew | 3 | Suppress or refuse, with the reason |
| OMF-HR09-R04 | One source feed arrives late | 12 | Show freshness and hold the total |
| OMF-HR09-R05 | Reconciled measure, comparison case | 8 | Publish with definition and lineage |

**Design areas to test:** capacity, safety, purpose, prohibited use; decision, site, owner, threshold, action; person, employment, assignment, worker type, site; measure, formula, site variant, owner, version; headcount, FTE, crew post, vacancy, contractor; as-of date, shift period, site, valid from; plant, cost centre, parent, effective date; field, site, error, owner, due date; roster, training, authorisation, person key, date; vendor, work order, hours, role, period; report, owner, site audience, last review; query, join, filter, shift calendar; threshold, owner, action, due date; crew size, filter, suppression, export; role, site population, field, action; file, recipient, schedule, expiry; attribute, legal basis, aggregation; data product, entitlement, refresh; source count, loaded count, rejects, time; scenario, kiln demand, supply, assumption, range; features, error, bias check, permitted use; question, definition, citation, log; report, usage, site owner, target; release note, regression, certification; decision, evidence, action, date, result.

**Simulation:** act as Arjun Mehta; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OMF-HR09-DC-KPI01:** Metric consistency = published metric instances that reconcile / instances tested; pair with open quality defects and failed cohort or access tests. Baseline and target are not set.

**Trace:** OMF-HR09-CAP01 → OMF-HR09-VS01 → OMF-HR09-DC-REQ01/02 → OMF-HR09-ADR01 → OMF-HR09-DC-EXP01 → OMF-HR09-DC-T01 → OMF-HR09-DC-KPI01. **OMF-HR09-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR09-AWI9-Architecting-Workforce-Intelligence/02-HR09-MAT-materials/0-The-Origin-Story/sprint/materials-workforce-intelligence-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR09 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR09-AWI9-Architecting-Workforce-Intelligence/intelligence-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr09-people-analytics.md) · [matching Notion HR09 page](https://app.notion.com/p/a32eed170b91497cbd50b38fa576628d).
