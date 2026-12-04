# ODG-HR10 — Digital employee experience

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — ODG-HR10

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR10) and adapted to Consumer Staples; people, records and amounts are fictional. **Enterprise sponsors:** ODG-P06, ODG-P09, ODG-P10. **Master anchors:** ODG-M03, ODG-M11, ODG-M18, ODG-M19. **Lead:** Nandita Sen.

**Teaching profile:** OmniDaily Consumer Goods Ltd · 84,000 employees (fictional) · 57 countries.

### A — Understand (master 01–04)
**Mission:** **Help every worker find the right service, know their request arrived and reach a person, without surveillance.**
OmniDaily has 84,000 employees in 57 countries, 78 factories and co-packing facilities, 112 distribution centres and 1,900 distributors.

**Incident:** A factory supervisor sought a time correction. The tick confirmed only a local submission, the next kiosk user could see the request and an outdated article routed a quality concern to HR.

**Personas and proposed decision rights:**
- **ODG-HR10-P01 — Nandita Sen, Group CHRO:** One guided task with visible status for factory teams. Same name as enterprise persona ODG-P06. Proposed domain design owner; sponsor approves funding.
- **ODG-HR10-P02 — Joseph Mwangi, Factory Line Supervisor:** A correction that is acknowledged before shift end. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **ODG-HR10-P03 — Marta Kowalski, Distribution Centre Operator:** Status checks from a shared handheld. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **ODG-HR10-P04 — Isabelle Martin, Internal Communications Lead:** Messages that reach the right people without noise. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **ODG-HR10-P05 — Rahul Iyer, HR and Time Service Owner:** Corrections with the facts needed to act. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** A large dashboard looks complete and adds effort. One guided task shows status and may seem too small for leadership.

**Discovery questions:** Which one task goes first? Which state may show a green tick? How are quality concerns kept out of the HR queue? What is cleared from a kiosk? When does a person take over from self-service?

**Today:** Time corrections are raised on paper and by message; Kiosks sit beside production lines; Success screens appear before acknowledgement; Quality and HR routes are confused; Distributor staff access is undefined; Content differs by plant and country.

**Options:** keep local portals with clear ownership; move to one front door for everything; or use a common front door with a few justified journeys and local content. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**ODG-HR10-CAP01 capability group:** journey orchestration; content and knowledge; notifications; identity and access; accessible services; assisted routes; employee listening.

**ODG-HR10-VS01 value stream:** Need → discover service → authenticate → act → track → resolve → feedback.

**Information objects:** service case; journey; language; accessibility need; notification priority; feedback. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central and service applications own facts and transactions; SAP SuccessFactors Work Zone presents and orchestrates; Joule and Qualtrics are capabilities whose licensing must be checked; a portal card never overwrites a source record. This is a proposed design, not a configured tenant.

**ODG-HR10-ADR01 (proposed):** Start with one task-led route with visible submitted, acknowledged, assigned and resolved states.

### D — Transformation (master 13–16)
**ODG-HR10-DX-REQ01:** a request is shown as received only when the owning service confirms it with a reference. **ODG-HR10-DX-REQ02:** a failed or unknown outcome stays visible as such, can be retried without duplication and has a human route.

**ODG-HR10-DX-EXP01 — delivery experiment:** with synthetic data, run one journey for a small group, replay the scenes on real devices and signal, check receipts against the owning system and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; privacy, security, accessibility and employee representation owners accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Journey scenes:**
- **The Early Tick:** A correction shows success while the time service has returned nothing and month end is tonight.
- **The Visible Request:** The next supervisor at the kiosk can see the previous correction.
- **The Misrouted Concern:** An outdated article sends a product quality concern into the HR queue.

**ODG-HR10-DX-T01 test portfolio:** The Early Tick; The Visible Request; lost response and retry; shared-device sign-out; keyboard-only task; out-of-region content. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; values are teaching figures):

| Record | Situation | Requests affected | Expected handling |
|---|---|---|---|
| ODG-HR10-R01 | The Early Tick | 10 | Retrieve the state before any resend |
| ODG-HR10-R02 | The Visible Request | 4 | One current owned answer |
| ODG-HR10-R03 | The Misrouted Concern | 3 | Private route to a person |
| ODG-HR10-R04 | One service connection is down | 12 | Say unavailable and offer the fallback |
| ODG-HR10-R05 | Confirmed request, comparison case | 8 | Show reference, owner and state |

**Design areas to test:** purpose, status honesty, human route, review; role, line, shift, kiosk, language, distance; worker ID, badge sign-in, status, fallback; plant, line, cost centre, supervisor; role page, plant audience, rule; one task entry, label, order, language; status card, source, reference, time; correction step, owner, cut-off date; guidance, topic owner, version, plant; query, line term, result type; type, priority, line window, sender; quality hold, safety stop, channel, pointer; request key, submitted, acknowledged, assigned, resolved; topic, dispute, history, consent; signal, factory dead zone, retry; task, glove touch, noise, language; idle reset, history, screen shield; kiosk log, purpose, viewer, retention; time, payroll, HR case connection; line community, moderator, closure; question, source, preview, handoff; pulse, kiosk or paper, threshold; paper form, local page, owner, retire date; release note, kiosk regression, window; task, attempts, acknowledged, resolved.

**Simulation:** act as Nandita Sen; open with the first journey scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**ODG-HR10-DX-KPI01:** Receipt coverage = submissions confirmed by the owning service / submissions sampled; pair with task success by worker group and open accessibility defects. Baseline and target are not set.

**Trace:** ODG-HR10-CAP01 → ODG-HR10-VS01 → ODG-HR10-DX-REQ01/02 → ODG-HR10-ADR01 → ODG-HR10-DX-EXP01 → ODG-HR10-DX-T01 → ODG-HR10-DX-KPI01. **ODG-HR10-DX-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR10-ADX0-Architecting-Digital-Employee-Experience/05-HR10-CS-consumer-staples/0-The-Origin-Story/sprint/consumer-staples-hr10-origin-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DX- prefix) · [HR10 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR10-ADX0-Architecting-Digital-Employee-Experience/experience-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr10-employee-experience.md) · [matching Notion HR10 page](https://app.notion.com/p/3d0ce6de60898140b833ceffb836b430).
