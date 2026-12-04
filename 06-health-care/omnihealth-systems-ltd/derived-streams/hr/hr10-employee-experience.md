# OHS-HR10 — Digital employee experience

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OHS-HR10

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR10) and adapted to Health Care; people, records and amounts are fictional. **Enterprise sponsors:** OHS-P03, OHS-P06, OHS-P07. **Master anchors:** OHS-M03, OHS-M11, OHS-M18, OHS-M19. **Lead:** Nina Fernandes.

**Teaching profile:** OmniHealth Systems Ltd · 126,000 employees (fictional) · 19 countries.

### A — Understand (master 01–04)
**Mission:** **Help every worker find the right service, know their request arrived and reach a person, without surveillance.**
OmniHealth has 126,000 staff in 19 countries, with 86 hospitals, 440 clinics and 670 diagnostic centres, plus pharmacy, digital health, research and corporate functions.

**Incident:** A night-shift worker’s payroll question froze on a shared workstation. A ticket may exist, the suggested article was superseded and a generic HR queue could not stand in for urgent clinical escalation.

**Personas and proposed decision rights:**
- **OHS-HR10-P01 — Nina Fernandes, Group CHRO:** Less administrative burden without losing the human route. Same name as enterprise persona OHS-P06. Proposed domain design owner; sponsor approves funding.
- **OHS-HR10-P02 — Samira Khan, Night-Shift Nurse:** A private answer without leaving the ward for long. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OHS-HR10-P03 — Dr. Amina Okafor, Community Care Worker:** Mobile help between home visits. Same name as enterprise persona OHS-P07. Domain counterpart; validate authority during discovery.
- **OHS-HR10-P04 — Elena Brooks, Internal Communications Lead:** Messages that reach the right people without noise. Same name as enterprise persona OHS-P08. Domain counterpart; validate authority during discovery.
- **OHS-HR10-P05 — Rebecca Stein, HR Service Delivery Owner:** Cases with a reference, an owner and night cover. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Repeat submission and assumed resolution are fast. Verifiable status and a private human route take people.

**Discovery questions:** Which staff journeys reduce burden first? What proves a question arrived? How are clinical escalation and HR help kept apart? What may a ward workstation retain? Which topics may an assistant never answer?

**Today:** Staff search several intranets and ask colleagues; Ward workstations are shared and time-pressed; Policy articles outlive their versions; Night staff find HR desks closed; Clinical and HR messages share channels; Handoffs repeat the same story.

**Options:** keep local portals with clear ownership; move to one front door for everything; or use a common front door with a few justified journeys and local content. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OHS-HR10-CAP01 capability group:** journey orchestration; content and knowledge; notifications; identity and access; accessible services; assisted routes; employee listening.

**OHS-HR10-VS01 value stream:** Need → discover service → authenticate → act → track → resolve → feedback.

**Information objects:** service case; journey; language; accessibility need; notification priority; feedback. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central and service applications own facts and transactions; SAP SuccessFactors Work Zone presents and orchestrates; Joule and Qualtrics are capabilities whose licensing must be checked; a portal card never overwrites a source record. This is a proposed design, not a configured tenant.

**OHS-HR10-ADR01 (proposed):** Show verifiable status, keep a private accountable human route and keep clinical escalation in clinical channels.

### D — Transformation (master 13–16)
**OHS-HR10-DX-REQ01:** a request is shown as received only when the owning service confirms it with a reference. **OHS-HR10-DX-REQ02:** a failed or unknown outcome stays visible as such, can be retried without duplication and has a human route.

**OHS-HR10-DX-EXP01 — delivery experiment:** with synthetic data, run one journey for a small group, replay the scenes on real devices and signal, check receipts against the owning system and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; privacy, security, accessibility and employee representation owners accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Journey scenes:**
- **The Frozen Payroll Question:** The form freezes at night and a second submission is proposed.
- **The Superseded Article:** Search returns an old policy while the worker also has an urgent clinical query.
- **The Sensitive Concern:** A worker raises a concern just before the next person signs in to the workstation.

**OHS-HR10-DX-T01 test portfolio:** The Frozen Payroll Question; The Superseded Article; lost response and retry; shared-device sign-out; keyboard-only task; out-of-region content. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; values are teaching figures):

| Record | Situation | Requests affected | Expected handling |
|---|---|---|---|
| OHS-HR10-R01 | The Frozen Payroll Question | 10 | Retrieve the state before any resend |
| OHS-HR10-R02 | The Superseded Article | 4 | One current owned answer |
| OHS-HR10-R03 | The Sensitive Concern | 3 | Private route to a person |
| OHS-HR10-R04 | One service connection is down | 12 | Say unavailable and offer the fallback |
| OHS-HR10-R05 | Confirmed request, comparison case | 8 | Show reference, owner and state |

**Design areas to test:** purpose, burden measure, human route, review; role, shift, ward device, home visit, language; worker ID, clinical account, status, fallback; site, department, staff group, multiple posts; role page, staff group, sensitivity rule; menu, task words, order; card, source, as-of time, masking; joiner or rotation step, owner, date; policy, staff group, version, review date; query, clinical synonym, result type; type, priority, shift window, sender; clinical escalation, paging system, pointer; ticket reference, state, time, owner; topic, urgency, restricted case, night cover; ward signal, home visit, retry; task, screen reader, one-handed use, language; auto-lock, session end, cache; activity, purpose, viewer, retention, health detail; payroll, rostering, learning, case connection; staff space, moderator, patient-data rule; question, approved source, refusal list, handoff; survey, anonymous route, threshold, action; intranet, owner, usage, redirect; release note, ward device regression, window; task, attempts, confirmed, resolved, assisted.

**Simulation:** act as Nina Fernandes; open with the first journey scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OHS-HR10-DX-KPI01:** Receipt coverage = submissions confirmed by the owning service / submissions sampled; pair with task success by worker group and open accessibility defects. Baseline and target are not set.

**Trace:** OHS-HR10-CAP01 → OHS-HR10-VS01 → OHS-HR10-DX-REQ01/02 → OHS-HR10-ADR01 → OHS-HR10-DX-EXP01 → OHS-HR10-DX-T01 → OHS-HR10-DX-KPI01. **OHS-HR10-DX-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR10-ADX0-Architecting-Digital-Employee-Experience/06-HR10-HC-health-care/0-The-Origin-Story/sprint/health-care-digital-employee-experience-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DX- prefix) · [HR10 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR10-ADX0-Architecting-Digital-Employee-Experience/experience-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr10-employee-experience.md) · [matching Notion HR10 page](https://app.notion.com/p/3d0ce6de608981eab482cf4d3f04eca6).
