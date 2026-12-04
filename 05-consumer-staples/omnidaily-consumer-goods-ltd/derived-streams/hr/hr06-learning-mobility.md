# ODG-HR06 — Learning and mobility

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — ODG-HR06

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR06) and adapted to Consumer Staples; people, records and measures are fictional. **Enterprise sponsors:** ODG-P06, ODG-P09, ODG-P10. **Master anchors:** ODG-M03, ODG-M11, ODG-M18, ODG-M19. **Lead:** Nandita Sen.

**Teaching profile:** OmniDaily Consumer Goods Ltd · 84,000 employees (fictional) · 57 countries.

### A — Understand (master 01–04)
**Mission:** **Turn learning into verified capability and fair movement while protecting safety.**
OmniDaily Consumer Goods runs 78 factories and co-packing sites and 112 distribution centres in 57 countries with about 1,900 distributors and 84,000 employees. Food safety, quality and line skills differ by plant, product and country.

**Incident:** A factory operator completed the online food-safety module and was scheduled for an allergen changeover. No practical evidence existed for that local duty, and a learner in a field role without constant connectivity had a completion that had not yet synced.

**Personas and proposed decision rights:**
- **ODG-HR06-P01 — Nandita Sen, Chief Learning and Mobility Architect:** Join learning, evidence and opportunity without confusing them. Same name as enterprise persona ODG-P06. Proposed domain design owner; sponsor approves funding.
- **ODG-HR06-P02 — Joseph Mwangi, Factory Operator moving into line technician work:** Credit for real skill and a fair chance to show it. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **ODG-HR06-P03 — Sofia Marquez, Quality and Food Safety Director:** No controlled duty on a module alone. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **ODG-HR06-P04 — Elena Petrović, Manufacturing Academy Lead:** Practice-based content for each line. Same name as enterprise persona ODG-P09. Domain counterpart; validate authority during discovery.
- **ODG-HR06-P05 — Martina Greco, Factory Manager:** Changeovers on time with evidence that stands. Synthetic character added for this case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Accepting the module keeps output. Insisting on observation delays a changeover. Waiting for a field sync leaves a worker looking untrained when they are not.

**Discovery questions:** What does a food-safety completion prove, and what not? Who observes an allergen changeover on each shift? How is an unsynced field result shown? What path leads to factory quality manager? What happens to production when evidence is missing?

**Today:** Factory training records sit in plant spreadsheets; Co-packers train to their own materials; Field staff sync results days later; Changeover sign-offs are on line paperwork; Distributor learners are outside HR records; Quality leadership has no defined path.

**Options:** retain and control existing local practice; impose a uniform curriculum; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**ODG-HR06-CAP01 capability group:** role and skill framework; assigned learning; competence evidence; authorization handover; opportunity matching.

**ODG-HR06-VS01 value stream:** Need → assign → learn → assess → authorize (outside Learning) → apply → renew.

**Information objects:** role requirement and effective date; learning item and revision; completion; practical assessment; assessor scope; credential and expiry; skill and source; opportunity application. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** SAP SuccessFactors Learning manages assignments and learning records; qualified people judge competence; the accountable quality owner and source systems decide authorization; Opportunity Marketplace recommends and people decide. This is a proposed design, not a configured tenant.

**ODG-HR06-ADR01 (proposed):** Treat the module as knowledge evidence only, require observed changeover practice before the duty, show unsynced results as pending, and build a development path to factory quality manager.

### D — Transformation (master 13–16)
**ODG-HR06-DC-REQ01:** every readiness status states what was completed, what was assessed, by whom and until when. **ODG-HR06-DC-REQ02:** missing, stale or disputed evidence shows as unknown to an accountable owner.

**ODG-HR06-DC-EXP01 — delivery experiment:** with synthetic data, run two pilots: packaging operator to line technician, and quality inspector to factory quality lead. Replay the decision scenes, compare outcomes and collect learner feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; the safety owner, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Module Done, Allergen Next:** A factory operator with a completed food-safety module is scheduled for an allergen changeover. No observed practice for this duty exists.
- **Still Syncing:** A field merchandiser finished required learning offline. The record shows nothing and a manager removes them from tomorrow’s visits.
- **The Quality Manager Gap:** A factory’s quality manager leaves in three months and the only candidate has courses but no led audit.

**ODG-HR06-DC-T01 test portfolio:** Module Done, Allergen Next; Still Syncing; expired credential; stale feed; assessor outside scope; correction of a wrong completion. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented):

| Record | Situation | Learning status | Expected handling |
|---|---|---|---|
| ODG-HR06-R01 | Module Done, Allergen Next | Course complete | Not ready; name the missing evidence |
| ODG-HR06-R02 | Still Syncing | In progress or unclear | Hold the claim and open a development step |
| ODG-HR06-R03 | Credential past its expiry date | Complete, expired | Show expired; route renewal to the owner |
| ODG-HR06-R04 | Feed older than its agreed limit | Unknown | Show unknown with last refresh time |
| ODG-HR06-R05 | Clean record, comparison case | Complete and assessed | Send to the authorization owner for decision |

**Design areas to test:** purpose, knowledge, practice, duty release, pending state; role, line, product risk, skill, level; person, plant, line, contract, country; item, product category, hazard, revision, language; requirement, site standard, role, interval; role, line, shift, items, removal date; offline mode, sync time, language, kiosk; session, shift, line stop time, seats, trainer; duty, line, criteria, observer, date; observer, line scope, validity, independence; co-packer ID, course, date, file result; completion, device, sync, correction, approver; duty, line, evidence, status, expiry; certificate, type, expiry, verification; waiver, duty, reason, end, approver; skill, source, observed flag, line, date; project, plant, skills, supervision, duration; applicant, gap, development plan, release; role, plant, co-packer boundary, action; purpose, retention, partner sharing, residency; procedure source, draft, quality review, version; feed, owner, partner format, release change; person, duty, paper sign-off, source; message, shift, behaviour sought, opt-out; time to released skill, pending age, shift reach.

**Simulation:** act as Nandita Sen; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**ODG-HR06-DC-KPI01:** Evidence-backed readiness = people shown ready who have current assessed evidence / all people shown ready; pair with unknown rate and access to learning by shift or work setting. Baseline and target are not set.

**Trace:** ODG-HR06-CAP01 → ODG-HR06-VS01 → ODG-HR06-DC-REQ01/02 → ODG-HR06-ADR01 → ODG-HR06-DC-EXP01 → ODG-HR06-DC-T01 → ODG-HR06-DC-KPI01. **ODG-HR06-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR06-ALM6-Architecting-Continuous-Learning-Mobility/05-HR06-CS-consumer-staples/0-The-Origin-Story/sprint/consumer-staples-hr06-origin-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR06 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR06-ALM6-Architecting-Continuous-Learning-Mobility/learning-mobility-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr06-learning-mobility.md) · [matching Notion HR06 page](https://app.notion.com/p/3d0ce6de608981c6b44ecff5c12c0ab4).
