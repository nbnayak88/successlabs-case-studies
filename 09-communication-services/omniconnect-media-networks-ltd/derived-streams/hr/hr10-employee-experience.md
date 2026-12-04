# OCN-HR10 — Digital employee experience

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OCN-HR10

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR10) and adapted to Communication Services; people, records and amounts are fictional. **Enterprise sponsors:** OCN-P04, OCN-P07, OCN-P08. **Master anchors:** OCN-M03, OCN-M09, OCN-M11, OCN-M18. **Lead:** Nadia Fernandes.

**Teaching profile:** OmniConnect Media Networks Ltd · 62,000 employees (fictional) · 28 countries.

### A — Understand (master 01–04)
**Mission:** **Help every worker find the right service, know their request arrived and reach a person, without surveillance.**
OmniConnect has 62,000 employees in 28 countries across mobile and 5G, fibre, media and streaming, enterprise networks and advertising.

**Incident:** A technician submitted a time correction from a shared field device. The back end accepted it but the response was lost, and the technician pressed submit again.

**Personas and proposed decision rights:**
- **OCN-HR10-P01 — Nadia Fernandes, Group CHRO:** One front door that field and media workers trust. Same name as enterprise persona OCN-P07. Proposed domain design owner; sponsor approves funding.
- **OCN-HR10-P02 — Kiran Shah, Fibre Field Technician:** Corrections that are not duplicated or lost. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OCN-HR10-P03 — Min-ji Park, Broadcast Production Crew Member:** Quick help on location with irregular hours. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OCN-HR10-P04 — Valerie Dubois, Internal Communications Lead:** Messages that reach the right people without noise. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OCN-HR10-P05 — Ravi Patel, HR Service Delivery Owner:** One request per issue with a reference. Same name as enterprise persona OCN-P14. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Immediate success messages feel fast. Showing pending status with safe reconciliation is honest and takes work.

**Discovery questions:** Which field journeys go first? How is a lost response reconciled? How do HR messages stay apart from network operations alerts? What is cleared from a shared field device? May HR data ever meet subscriber or audience data?

**Today:** Field apps, intranet and chat overlap; Signal is intermittent even for a network company; Devices are shared between crews; Duplicate requests are cleaned by hand; Network alerts and HR news mix; Media and field workforces have different tools.

**Options:** keep local portals with clear ownership; move to one front door for everything; or use a common front door with a few justified journeys and local content. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OCN-HR10-CAP01 capability group:** journey orchestration; content and knowledge; notifications; identity and access; accessible services; assisted routes; employee listening.

**OCN-HR10-VS01 value stream:** Need → discover service → authenticate → act → track → resolve → feedback.

**Information objects:** service case; journey; language; accessibility need; notification priority; feedback. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central and service applications own facts and transactions; SAP SuccessFactors Work Zone presents and orchestrates; Joule and Qualtrics are capabilities whose licensing must be checked; a portal card never overwrites a source record. This is a proposed design, not a configured tenant.

**OCN-HR10-ADR01 (proposed):** Retrieve status by request key, avoid duplicates and clear personal data after sign-out.

### D — Transformation (master 13–16)
**OCN-HR10-DX-REQ01:** a request is shown as received only when the owning service confirms it with a reference. **OCN-HR10-DX-REQ02:** a failed or unknown outcome stays visible as such, can be retried without duplication and has a human route.

**OCN-HR10-DX-EXP01 — delivery experiment:** with synthetic data, run one journey for a small group, replay the scenes on real devices and signal, check receipts against the owning system and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; privacy, security, accessibility and employee representation owners accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Journey scenes:**
- **The Double Submit:** The first request was accepted, the response was lost and the technician submits again.
- **The Mixed Alert:** A reward campaign arrives during a major outage response.
- **The Handed-Over Device:** Another technician opens the field device after a colleague’s pay query.

**OCN-HR10-DX-T01 test portfolio:** The Double Submit; The Mixed Alert; lost response and retry; shared-device sign-out; keyboard-only task; out-of-region content. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; values are teaching figures):

| Record | Situation | Requests affected | Expected handling |
|---|---|---|---|
| OCN-HR10-R01 | The Double Submit | 10 | Retrieve the state before any resend |
| OCN-HR10-R02 | The Mixed Alert | 4 | One current owned answer |
| OCN-HR10-R03 | The Handed-Over Device | 3 | Private route to a person |
| OCN-HR10-R04 | One service connection is down | 12 | Say unavailable and offer the fallback |
| OCN-HR10-R05 | Confirmed request, comparison case | 8 | Show reference, owner and state |

**Design areas to test:** purpose, data separation, human route, review; role, crew, device sharing, signal, hours; worker ID, field device sign-in, status; region, crew, role, assignment; role page, crew audience, rule; menu, job words, order; card, source, as-of time, pending state; step, owner, kit and access date; article, country, role, version; query, technical slang, result type; type, priority, on-call window, sender; network incident, NOC tooling, pointer; request key, accepted, resolved, owner; topic, urgency, history, person; intermittent signal, queue, retry, expiry; task, outdoor glare, one hand, language; sign-out, cache wipe, handover check; location, activity, purpose, retention; time, pay, dispatch-adjacent connection; crew space, moderator, customer-data rule; question, source, preview, handoff; pulse, mobile route, threshold, action; field app link, owner, usage, redirect; release note, field device regression, window; task, attempts, accepted, duplicate, resolved.

**Simulation:** act as Nadia Fernandes; open with the first journey scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OCN-HR10-DX-KPI01:** Receipt coverage = submissions confirmed by the owning service / submissions sampled; pair with task success by worker group and open accessibility defects. Baseline and target are not set.

**Trace:** OCN-HR10-CAP01 → OCN-HR10-VS01 → OCN-HR10-DX-REQ01/02 → OCN-HR10-ADR01 → OCN-HR10-DX-EXP01 → OCN-HR10-DX-T01 → OCN-HR10-DX-KPI01. **OCN-HR10-DX-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR10-ADX0-Architecting-Digital-Employee-Experience/09-HR10-COM-communication-services/0-The-Origin-Story/sprint/communication-services-hr10-origin-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DX- prefix) · [HR10 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR10-ADX0-Architecting-Digital-Employee-Experience/experience-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr10-employee-experience.md) · [matching Notion HR10 page](https://app.notion.com/p/3d0ce6de608981b7a969d2d636d92061).
