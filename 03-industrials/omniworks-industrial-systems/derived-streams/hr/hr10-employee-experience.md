# OW-HR10 — Digital employee experience

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OW-HR10

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR10) and adapted to Industrials; people, records and amounts are fictional. **Lead:** Neha Verma.

**Teaching profile:** OmniWorks Industrial Systems Ltd · 74,000 employees (fictional) · 36 countries.

### A — Understand (master 01–04)
**Mission:** **Help every worker find the right service, know their request arrived and reach a person, without surveillance.**
OmniWorks runs 61 manufacturing, engineering and assembly facilities and 320 service depots with 74,000 employees in 36 countries.

**Incident:** The source scenario reports 94% communication reach for desk workers and 46% for shift workers. A field technician’s leave request timed out after the portal had shown a confirmation.

**Personas and proposed decision rights:**
- **OW-HR10-P01 — Neha Verma, Digital Employee Experience Director:** Inclusive tasks for desk, shift and field workers. Name taken from the sprint or added for this synthetic case. Proposed domain design owner; sponsor approves funding.
- **OW-HR10-P02 — Carlos Mendes, Shift Operator:** Tasks that finish within a short break. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OW-HR10-P03 — Aisha Rahman, Mobile Field Technician:** Actions that survive a weak connection. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OW-HR10-P04 — Laura Stein, Internal Communications Lead:** Messages that reach the right people without noise. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OW-HR10-P05 — Ben Foster, HR Service Delivery Owner:** Self-service that never silently closes a complex case. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Email counts look like success. Delivery, accessible receipt, understanding and response are different things.

**Discovery questions:** Which tasks matter most to plant and field workers? What counts as reach: delivered, seen or acknowledged? Who may send an urgent message? How is a confidential pay question protected on a kiosk? What may an assistant start on a worker’s behalf?

**Today:** Email is the main channel although many shift workers lack it; Depot tools and plant portals differ; Mobile tasks fail on weak signal; Confirmation screens appear before the server answers; Kiosks are shared across shifts; Safety readiness and HR news are easy to confuse.

**Options:** keep local portals with clear ownership; move to one front door for everything; or use a common front door with a few justified journeys and local content. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OW-HR10-CAP01 capability group:** journey orchestration; content and knowledge; notifications; identity and access; accessible services; assisted routes; employee listening.

**OW-HR10-VS01 value stream:** Need → discover service → authenticate → act → track → resolve → feedback.

**Information objects:** service case; journey; language; accessibility need; notification priority; feedback. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central and service applications own facts and transactions; SAP SuccessFactors Work Zone presents and orchestrates; Joule and Qualtrics are capabilities whose licensing must be checked; a portal card never overwrites a source record. This is a proposed design, not a configured tenant.

**OW-HR10-ADR01 (proposed):** Design one front door that separates delivered, seen, understood and acted on, and shows unknown outcomes as unknown.

### D — Transformation (master 13–16)
**OW-HR10-DX-REQ01:** a request is shown as received only when the owning service confirms it with a reference. **OW-HR10-DX-REQ02:** a failed or unknown outcome stays visible as such, can be retried without duplication and has a human route.

**OW-HR10-DX-EXP01 — delivery experiment:** with synthetic data, run one journey for a small group, replay the scenes on real devices and signal, check receipts against the owning system and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; privacy, security, accessibility and employee representation owners accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Journey scenes:**
- **The Reach Gap:** Leaders quote email reach while the night shift has not seen a changed shift-premium notice.
- **The False Confirmation:** A technician sees a confirmation, then the portal loses the server response.
- **The Pay Question:** A confidential pay inquiry is left open on a shop-floor kiosk at shift change.

**OW-HR10-DX-T01 test portfolio:** The Reach Gap; The False Confirmation; lost response and retry; shared-device sign-out; keyboard-only task; out-of-region content. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; values are teaching figures):

| Record | Situation | Requests affected | Expected handling |
|---|---|---|---|
| OW-HR10-R01 | The Reach Gap | 10 | Retrieve the state before any resend |
| OW-HR10-R02 | The False Confirmation | 4 | One current owned answer |
| OW-HR10-R03 | The Pay Question | 3 | Private route to a person |
| OW-HR10-R04 | One service connection is down | 12 | Say unavailable and offer the fallback |
| OW-HR10-R05 | Confirmed request, comparison case | 8 | Show reference, owner and state |

**Design areas to test:** purpose, reach limit, human route, review; role, shift pattern, depot, device, signal; worker ID, account, device, status; depot, plant, qualification area, manager; role page, depot audience, rule, owner; menu, job words, order, language; card, source system, as-of time, error; move step, owner, tool access, date; instruction, plant applicability, revision, owner; query, equipment term, result, zero result; type, priority, shift window, acknowledgment; safety system, permit, toolbox channel, pointer; request key, state, time, owner; topic, urgency, history, consent; signal, queue, retry, duplicate check; task, glove and glare use, language, reading level; session, kiosk reset, cache, download; page activity, purpose, viewer, retention; leave, pay, learning and service connection; depot space, moderator, rule, closure; question, source, preview, confirmation; pulse survey, mobile link, threshold, action; depot tool, plant portal, owner, redirect; release note, device regression, rollback; task, attempts, completed, assisted, repeat.

**Simulation:** act as Neha Verma; open with the first journey scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OW-HR10-DX-KPI01:** Receipt coverage = submissions confirmed by the owning service / submissions sampled; pair with task success by worker group and open accessibility defects. Baseline and target are not set.

**Trace:** OW-HR10-CAP01 → OW-HR10-VS01 → OW-HR10-DX-REQ01/02 → OW-HR10-ADR01 → OW-HR10-DX-EXP01 → OW-HR10-DX-T01 → OW-HR10-DX-KPI01. **OW-HR10-DX-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR10-ADX0-Architecting-Digital-Employee-Experience/03-HR10-IND-industrials/0-The-Origin-Story/sprint/industrials-hr10-origin-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DX- prefix) · [HR10 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR10-ADX0-Architecting-Digital-Employee-Experience/experience-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr10-employee-experience.md) · [matching Notion HR10 page](https://app.notion.com/p/3f0c392acc49482d9569d1ceec6f1ea3).
