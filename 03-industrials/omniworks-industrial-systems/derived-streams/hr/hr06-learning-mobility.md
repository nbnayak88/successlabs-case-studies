# OW-HR06 — Learning and mobility

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OW-HR06

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR06) and adapted to Industrials; people, records and measures are fictional. **Lead:** Dr. Kabir Bose.

**Teaching profile:** OmniWorks Industrial Systems Ltd · 74,000 employees (fictional) · 36 countries.

### A — Understand (master 01–04)
**Mission:** **Turn learning into verified capability and fair movement while protecting safety.**
OmniWorks Industrial Systems runs 61 manufacturing, engineering and assembly facilities and 320 service depots in 36 countries with 74,000 employees. Learning sits in many places, and technicians, engineers and field crews need proven capability on specific equipment.

**Incident:** A certification feed marked a maintenance technician eligible for restricted work on an automated line. The technician had a course certificate but no recorded practical assessment on that equipment, and the depot had already scheduled the job.

**Personas and proposed decision rights:**
- **OW-HR06-P01 — Dr. Kabir Bose, Chief Learning and Mobility Architect:** Join learning, evidence and opportunity without confusing them. Synthetic character added for this case. Proposed domain design owner; sponsor approves funding.
- **OW-HR06-P02 — Hannah Schneider, Maintenance Technician moving into automation work:** A fair way to prove the new skill on real equipment. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OW-HR06-P03 — Marek Kowalski, Operational Safety and Authorization Director:** No restricted work on feed data alone. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OW-HR06-P04 — Aisha Bello, Technical Academy Lead:** Assessors and content per equipment family. Synthetic character added for this case. Domain counterpart; validate authority during discovery.
- **OW-HR06-P05 — Mei Tanaka, Plant Manager:** Line serviced on evidence that holds. Synthetic character added for this case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Trusting the feed keeps the schedule. Blocking everyone fed by it stops legitimate work. Verifying each record takes assessors away from planned training.

**Discovery questions:** Which system may change restricted-work eligibility? What counts as practical evidence for one equipment family? What happens to jobs already scheduled on weak evidence? How do depot technicians get assessed near home? What may Opportunity Marketplace recommend to a field engineer?

**Today:** Learning records sit in several plant and depot systems; Certification bodies send files in different formats; Practical sign-offs live in job cards; Field technicians learn on shared tablets; Equipment families are named differently by site; Automation roles lack agreed skill levels.

**Options:** retain and control existing local practice; impose a uniform curriculum; or use a common core with justified local variants. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OW-HR06-CAP01 capability group:** role and skill framework; assigned learning; competence evidence; authorization handover; opportunity matching.

**OW-HR06-VS01 value stream:** Need → assign → learn → assess → authorize (outside Learning) → apply → renew.

**Information objects:** role requirement and effective date; learning item and revision; completion; practical assessment; assessor scope; credential and expiry; skill and source; opportunity application. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** SAP SuccessFactors Learning manages assignments and learning records; qualified people judge competence; the accountable safety owner and source systems decide authorization; Opportunity Marketplace recommends and people decide. This is a proposed design, not a configured tenant.

**OW-HR06-ADR01 (proposed):** Make the feed supply evidence only, require an observed assessment and a named authorizer for restricted work, and let a supervised technician develop on the job, with SAP SuccessFactors Learning holding records and people deciding eligibility.

### D — Transformation (master 13–16)
**OW-HR06-DC-REQ01:** every readiness status states what was completed, what was assessed, by whom and until when. **OW-HR06-DC-REQ02:** missing, stale or disputed evidence shows as unknown to an accountable owner.

**OW-HR06-DC-EXP01 — delivery experiment:** with synthetic data, run two pilots: mechanical maintenance to automation, and depot service to field diagnostics. Replay the decision scenes, compare outcomes and collect learner feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; the safety owner, privacy and security accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **The Feed Said Eligible:** A certification feed marks a maintenance technician eligible for restricted work on an automated line. No practical assessment is recorded and the job is scheduled tonight.
- **Assessor 400 Kilometres Away:** A depot technician cannot reach the only qualified assessor for six weeks and customers are waiting.
- **Same Name, Different Machine:** A certificate title matches the job but refers to an earlier equipment generation.

**OW-HR06-DC-T01 test portfolio:** The Feed Said Eligible; Assessor 400 Kilometres Away; expired credential; stale feed; assessor outside scope; correction of a wrong completion. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented):

| Record | Situation | Learning status | Expected handling |
|---|---|---|---|
| OW-HR06-R01 | The Feed Said Eligible | Course complete | Not ready; name the missing evidence |
| OW-HR06-R02 | Assessor 400 Kilometres Away | In progress or unclear | Hold the claim and open a development step |
| OW-HR06-R03 | Credential past its expiry date | Complete, expired | Show expired; route renewal to the owner |
| OW-HR06-R04 | Feed older than its agreed limit | Unknown | Show unknown with last refresh time |
| OW-HR06-R05 | Clean record, comparison case | Complete and assessed | Send to the authorization owner for decision |

**Design areas to test:** purpose, certificate, skill, eligibility, authorizer; role, equipment family, skill, level, validity; person, facility, depot, role, manager; item, equipment family, revision, language, vendor; requirement, basis, equipment, interval; role, equipment, depot, items, removal date; tablet access, offline, language, job-site time; session, depot region, rig, seats, travel; equipment, task, criteria, assessor, date; assessor, equipment scope, validity, independence; body, certificate, equipment code, date, batch result; completion, job card, correction, approver; work order, equipment, evidence, status, expiry; licence, scope, issuer, expiry, verification; waiver, equipment, reason, end, approver; skill, source, assessed flag, equipment, date; assignment, depot, skills, supervision, duration; applicant, gap, development plan, backfill; role, depot, equipment, action; purpose, retention, location data, customer site rules; OEM manual, draft, reviewer, version; feed, owner, mapping, certificate change, alert; person, equipment, legacy sign-off, source; message, depot, behaviour sought, opt-out; time to assessed skill, depot reach, unknown rate.

**Simulation:** act as Dr. Kabir Bose; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OW-HR06-DC-KPI01:** Evidence-backed readiness = people shown ready who have current assessed evidence / all people shown ready; pair with unknown rate and access to learning by shift or work setting. Baseline and target are not set.

**Trace:** OW-HR06-CAP01 → OW-HR06-VS01 → OW-HR06-DC-REQ01/02 → OW-HR06-ADR01 → OW-HR06-DC-EXP01 → OW-HR06-DC-T01 → OW-HR06-DC-KPI01. **OW-HR06-DC-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR06-ALM6-Architecting-Continuous-Learning-Mobility/03-HR06-IND-industrials/0-The-Origin-Story/sprint/industrials-hr06-origin-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DC- prefix) · [HR06 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR06-ALM6-Architecting-Continuous-Learning-Mobility/learning-mobility-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr06-learning-mobility.md) · [matching Notion HR06 page](https://app.notion.com/p/f7af57ec4e5d44e1b7f2cf4c3a735134).
