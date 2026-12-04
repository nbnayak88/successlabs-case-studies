# OMF-HR06 — Learning and mobility

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OMF-HR06

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR06) and adapted to Materials; people, records and measures are fictional. **Enterprise sponsors:** OMF-P05, OMF-P16. **Master anchors:** OMF-M03, OMF-M11, OMF-M18, OMF-M19. **Lead:** Dr. Anil Rao.

**Teaching profile:** OmniForge Materials Ltd · 46,000 employees (fictional) · 31 countries.

### A — Understand (master 01–04)
**Mission:** **Turn learning into verified capability and fair movement while protecting safety.**
OmniForge Materials spans steel, cement, chemicals, mining and advanced materials, with 46,000 employees in 31 countries. Quarry crews, kiln operators, laboratory staff and engineers need current, verified capability before they take on plant tasks.

**Incident:** A quarry-maintenance technician completed an online introduction, and a matching assistant recommended an assignment with a cement plant’s recovered-materials team and marked the worker ready. No observed practical assessment existed. The worker was on night shift, had no personal smartphone and could not attend the only daytime assessment, and a delayed feed still showed an old credential status.

**Personas and proposed decision rights:**
- **OMF-HR06-P01 — Dr. Anil Rao, Chief Learning and Mobility Architect:** Join learning, evidence and opportunity without confusing them. Synthetic character added for this case. Proposed domain design owner; sponsor approves funding.
- **OMF-HR06-P02 — Nikhil Sen, Quarry Maintenance Technician seeking a plant assignment:** A fair route that works on night shift. Same name as enterprise persona OMF-P16. Domain counterpart; validate authority during discovery.
- **OMF-HR06-P03 — Rohan Kulkarni, Process Safety and Authorization Director:** No plant task without verified current evidence. Same name as enterprise persona OMF-P08. Domain counterpart; validate authority during discovery.
- **OMF-HR06-P04 — Ines Moreira, Materials Skills Academy Lead:** Assessors and content for new plant processes. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OMF-HR06-P05 — Elena Petrova, Cement Plant Director:** Evidence behind any claim of readiness. Same name as enterprise persona OMF-P07. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Accepting the course is quick. Rejecting the worker closes a fair route into new work. Supervised practice and a night-shift assessment take assessor time nobody planned.

**Discovery questions:** What evidence turns “recommended” into “ready” for a plant assignment? Who may assess a night-shift worker, and when? What does a delayed credential feed show a supervisor? How does a worker without a smartphone learn and apply? What may a matching assistant say, and what must people decide?

**Today:** Plant inductions and practical sign-offs sit on paper at each site; Quarry crews share terminals and often lack personal devices; Contractor course results arrive by file days late; Credential expiry is tracked per plant; Cross-plant assignments are arranged by phone; Recovered-materials roles have no agreed skill levels.

**Options:** retain and control existing local practice; impose a uniform curriculum; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OMF-HR06-CAP01 capability group:** role and skill framework; assigned learning; competence evidence; authorization handover; opportunity matching.

**OMF-HR06-VS01 value stream:** Need → assign → learn → assess → authorize (outside Learning) → apply → renew.

**Information objects:** role requirement and effective date; learning item and revision; completion; practical assessment; assessor scope; credential and expiry; skill and source; opportunity application. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** SAP SuccessFactors Learning manages assignments and learning records; qualified people judge competence; the accountable safety owner and source systems decide authorization; Opportunity Marketplace recommends and people decide. This is a proposed design, not a configured tenant.

**OMF-HR06-ADR01 (proposed):** Keep the opportunity open, name the missing evidence and offer a supervised development route, with SAP SuccessFactors Learning holding records, qualified assessors judging competence, plant safety deciding authorization and Opportunity Marketplace only recommending.

### D — Transformation (master 13–16)
**OMF-HR06-DC-REQ01:** every readiness status states what was completed, what was assessed, by whom and until when. **OMF-HR06-DC-REQ02:** missing, stale or disputed evidence shows as unknown to an accountable owner.

**OMF-HR06-DC-EXP01 — delivery experiment:** with synthetic data, run two pilots: quarry maintenance to recovered materials, and kiln operations to process control. Replay the decision scenes, compare outcomes and collect learner feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; the safety owner, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **Matched but Not Assessed:** A matching assistant marks a quarry technician ready for a recovered-materials assignment. Only an online introduction is recorded and the team expects them on Monday.
- **No Slot on Nights:** The only practical assessment runs in daytime. The worker is on nights, has no smartphone and the next daytime slot is eight weeks away.
- **The Stale Credential:** The receiving plant sees an old credential status from a delayed feed and the supervisor must staff a conveyor repair tonight.

**OMF-HR06-DC-T01 test portfolio:** Matched but Not Assessed; No Slot on Nights; expired credential; stale feed; assessor outside scope; correction of a wrong completion. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented):

| Record | Situation | Learning status | Expected handling |
|---|---|---|---|
| OMF-HR06-R01 | Matched but Not Assessed | Course complete | Not ready; name the missing evidence |
| OMF-HR06-R02 | No Slot on Nights | In progress or unclear | Hold the claim and open a development step |
| OMF-HR06-R03 | Credential past its expiry date | Complete, expired | Show expired; route renewal to the owner |
| OMF-HR06-R04 | Feed older than its agreed limit | Unknown | Show unknown with last refresh time |
| OMF-HR06-R05 | Clean record, comparison case | Complete and assessed | Send to the authorization owner for decision |

**Design areas to test:** purpose, completion, competence, authorization, access on shift; role, plant process, skill, level, validity; person, plant, crew, shift pattern, supervisor; item, plant standard, revision, language, delivery mode; requirement, plant area, basis date, interval; plant, area, role, items, removal date; kiosk access, language, download, supervisor view; session, shift slot, assessor, seats, transport; task, equipment, criteria, assessor, observation date; assessor, process, scope, validity, line relation; contractor ID, course code, date, result, file batch; completion, source plant, correction, approver; task, area, evidence, status, expiry, shift; licence type, issuer, number, expiry, check date; waiver, area, reason, end time, approver; skill, source, assessed flag, plant, date; assignment, plant, shift, skills, support offered; applicant, evidence gap, development plan, release; role, plant, population, action; purpose, retention, device log, residency; source procedure, draft, reviewer, version; feed, owner, credential, release note, date; person, plant, task, paper sign-off, date; message, shift, behaviour sought, opt-out; time to assessed skill, shift reach, stale feeds.

**Simulation:** act as Dr. Anil Rao; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OMF-HR06-DC-KPI01:** Evidence-backed readiness = people shown ready who have current assessed evidence / all people shown ready; pair with unknown rate and access to learning by shift or work setting. Baseline and target are not set.

**Trace:** OMF-HR06-CAP01 → OMF-HR06-VS01 → OMF-HR06-DC-REQ01/02 → OMF-HR06-ADR01 → OMF-HR06-DC-EXP01 → OMF-HR06-DC-T01 → OMF-HR06-DC-KPI01. **OMF-HR06-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR06-ALM6-Architecting-Continuous-Learning-Mobility/02-HR06-MAT-materials/0-The-Origin-Story/sprint/materials-learning-mobility-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR06 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR06-ALM6-Architecting-Continuous-Learning-Mobility/learning-mobility-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr06-learning-mobility.md) · [matching Notion HR06 page](https://app.notion.com/p/1c6e3212cabb4f119085e8b6c256066f).
