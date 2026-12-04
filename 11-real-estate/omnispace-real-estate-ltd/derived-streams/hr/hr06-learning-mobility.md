# OSP-HR06 — Learning and mobility

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OSP-HR06

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR06) and adapted to Real Estate; people, records and measures are fictional. **Enterprise sponsors:** OSP-P06, OSP-P07, OSP-P14. **Master anchors:** OSP-M03, OSP-M10, OSP-M11, OSP-M18. **Lead:** Maya Patel.

**Teaching profile:** OmniSpace Real Estate Ltd · 19,000 employees (fictional) · 24 countries.

### A — Understand (master 01–04)
**Mission:** **Turn learning into verified capability and fair movement while protecting safety.**
OmniSpace Real Estate develops, manages and operates property in 24 countries with 19,000 employees. Buildings are becoming data-driven, while many facilities, security and cleaning colleagues work on site without a company device.

**Incident:** A facilities colleague asked to move into smart-building energy analysis and was shown as a strong match after an introductory course. A second colleague with equal interest had no personal device and had not been able to start.

**Personas and proposed decision rights:**
- **OSP-HR06-P01 — Maya Patel, Chief Learning and Mobility Architect:** Join learning, evidence and opportunity without confusing them. Same name as enterprise persona OSP-P03. Proposed domain design owner; sponsor approves funding.
- **OSP-HR06-P02 — Daniel Okoro, Facilities Colleague seeking smart-building analysis work:** A clear route from interest to capability. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OSP-HR06-P03 — Dr. Lena Hoffmann, Building Safety and Systems Director:** No system control from a course. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OSP-HR06-P04 — Nadia Fernandes, Property Academy Lead:** Learning that reaches site staff. Same name as enterprise persona OSP-P06. Domain counterpart; validate authority during discovery.
- **OSP-HR06-P05 — Kasper Madsen, Client Portfolio Manager:** Analysts who can defend their findings. Synthetic character added for this case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Acting on the match staffs the project. Building skill first delays client reporting. Providing devices and time costs money no budget line holds.

**Discovery questions:** What does a match mean after an introduction only? How does a colleague without a device learn? What evidence precedes analysis for a client? Who may change building-system settings? How is access to opportunity measured fairly?

**Today:** Site inductions vary by property and client; Vendor system training is held by contractors; Frontline staff share one office computer; Opportunities spread by word of mouth; Client sites add their own requirements; Smart-building roles are not yet defined.

**Options:** retain and control existing local practice; impose a uniform curriculum; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OSP-HR06-CAP01 capability group:** role and skill framework; assigned learning; competence evidence; authorization handover; opportunity matching.

**OSP-HR06-VS01 value stream:** Need → assign → learn → assess → authorize (outside Learning) → apply → renew.

**Information objects:** role requirement and effective date; learning item and revision; completion; practical assessment; assessor scope; credential and expiry; skill and source; opportunity application. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** SAP SuccessFactors Learning manages assignments and learning records; qualified people judge competence; the accountable facilities owner and source systems decide authorization; Opportunity Marketplace recommends and people decide. This is a proposed design, not a configured tenant.

**OSP-HR06-ADR01 (proposed):** Treat the introductory course as the first step, set out the evidence for analysis work, offer site-based access and paid learning time, and let Opportunity Marketplace recommend while managers and applicants decide.

### D — Transformation (master 13–16)
**OSP-HR06-DC-REQ01:** every readiness status states what was completed, what was assessed, by whom and until when. **OSP-HR06-DC-REQ02:** missing, stale or disputed evidence shows as unknown to an accountable owner.

**OSP-HR06-DC-EXP01 — delivery experiment:** with synthetic data, run two pilots: facilities operations to energy analysis, and site security to smart-building monitoring. Replay the decision scenes, compare outcomes and collect learner feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; the safety owner, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **A Match Too Early:** A facilities colleague with an introductory course is matched to a client’s smart-building energy analysis assignment.
- **No Device:** An equally interested colleague has no personal device and the site computer is in a locked office.
- **The Client’s System:** A trainee analyst is offered a login that can also change building plant settings.

**OSP-HR06-DC-T01 test portfolio:** A Match Too Early; No Device; expired credential; stale feed; assessor outside scope; correction of a wrong completion. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented):

| Record | Situation | Learning status | Expected handling |
|---|---|---|---|
| OSP-HR06-R01 | A Match Too Early | Course complete | Not ready; name the missing evidence |
| OSP-HR06-R02 | No Device | In progress or unclear | Hold the claim and open a development step |
| OSP-HR06-R03 | Credential past its expiry date | Complete, expired | Show expired; route renewal to the owner |
| OSP-HR06-R04 | Feed older than its agreed limit | Unknown | Show unknown with last refresh time |
| OSP-HR06-R05 | Clean record, comparison case | Complete and assessed | Send to the authorization owner for decision |

**Design areas to test:** purpose, interest, introduction, demonstrated skill, system rights; role, building type, system, skill, level; person, property, client, contract, shift; item, building system, vendor version, language; requirement, building, client, interval; role, property, items, start, removal; shared device, site room, paid time, language; session, site, shift, seats, mentor; task, building, criteria, observer, date; observer, system scope, independence; vendor, client site, course, date, batch; completion, site log, correction, approver; building, task, evidence, client approval, status; licence, trade, expiry, verification; waiver, building, reason, end, approver; skill, source, demonstrated flag, date; project, property, time, skills, support; applicant, learning plan, release, cover; role, property, client boundary, action; purpose, occupant data, sensor data, retention; manual source, draft, engineer review, version; feed, owner, client format, change, alert; person, property, paper certificate, source; message, site, behaviour sought, opt-out; match explanation, access by role, moves made.

**Simulation:** act as Maya Patel; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OSP-HR06-DC-KPI01:** Evidence-backed readiness = people shown ready who have current assessed evidence / all people shown ready; pair with unknown rate and access to learning by shift or work setting. Baseline and target are not set.

**Trace:** OSP-HR06-CAP01 → OSP-HR06-VS01 → OSP-HR06-DC-REQ01/02 → OSP-HR06-ADR01 → OSP-HR06-DC-EXP01 → OSP-HR06-DC-T01 → OSP-HR06-DC-KPI01. **OSP-HR06-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR06-ALM6-Architecting-Continuous-Learning-Mobility/11-HR06-RE-real-estate/0-The-Origin-Story/sprint/real-estate-learning-mobility-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR06 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR06-ALM6-Architecting-Continuous-Learning-Mobility/learning-mobility-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr06-learning-mobility.md) · [matching Notion HR06 page](https://app.notion.com/p/3cdce6de6089819baa92df23538c9993).
