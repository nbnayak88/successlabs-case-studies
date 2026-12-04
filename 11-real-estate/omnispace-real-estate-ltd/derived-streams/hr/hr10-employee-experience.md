# OSP-HR10 — Digital employee experience

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OSP-HR10

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR10) and adapted to Real Estate; people, records and amounts are fictional. **Enterprise sponsors:** OSP-P06, OSP-P07, OSP-P14. **Master anchors:** OSP-M03, OSP-M10, OSP-M11, OSP-M18. **Lead:** Ingrid Sørensen.

**Teaching profile:** OmniSpace Real Estate Ltd · 19,000 employees (fictional) · 24 countries.

### A — Understand (master 01–04)
**Mission:** **Help every worker find the right service, know their request arrived and reach a person, without surveillance.**
OmniSpace has 19,000 employees in 24 countries, headquartered in Dubai and New York, managing a large property portfolio.

**Incident:** A property colleague questioned a pay statement from a shared kiosk. The screen offered HR, IT and facilities links with no receipt, and a tenant maintenance alert also appeared.

**Personas and proposed decision rights:**
- **OSP-HR10-P01 — Ingrid Sørensen, Adoption and Change Lead:** One bounded help journey that site staff will use. Same name as enterprise persona OSP-P14. Proposed domain design owner; sponsor approves funding.
- **OSP-HR10-P02 — Carlos Vega, Property Services Colleague:** A pay answer without visiting head office. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OSP-HR10-P03 — Rhea Thomas, Facilities Technician:** Mobile help between buildings. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OSP-HR10-P04 — Heidi Brandt, Internal Communications Lead:** Messages that reach the right people without noise. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OSP-HR10-P05 — Maya Patel, HR Service Delivery Owner:** Receipts, ownership and confidential escalation. Same name as enterprise persona OSP-P03. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Merging all records or adding more links is quick to promise. One bounded help journey with explicit ownership is slower and clearer.

**Discovery questions:** Which one journey goes first? Which service owns HR, IT and facilities requests? How are tenant incidents kept apart? What may a property kiosk retain? What may an assistant route or answer?

**Today:** Sites use different link pages; HR, IT and facilities requests look alike; Kiosks are shared across contractors and staff; Receipts are missing; Tenant alerts and staff news mix; Policy regions differ across 24 countries.

**Options:** keep local portals with clear ownership; move to one front door for everything; or use a common front door with a few justified journeys and local content. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OSP-HR10-CAP01 capability group:** journey orchestration; content and knowledge; notifications; identity and access; accessible services; assisted routes; employee listening.

**OSP-HR10-VS01 value stream:** Need → discover service → authenticate → act → track → resolve → feedback.

**Information objects:** service case; journey; language; accessibility need; notification priority; feedback. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central and service applications own facts and transactions; SAP SuccessFactors Work Zone presents and orchestrates; Joule and Qualtrics are capabilities whose licensing must be checked; a portal card never overwrites a source record. This is a proposed design, not a configured tenant.

**OSP-HR10-ADR01 (proposed):** Design one bounded help journey with a receipt lookup, session protection, confidential escalation and tenant incidents kept in their own channel.

### D — Transformation (master 13–16)
**OSP-HR10-DX-REQ01:** a request is shown as received only when the owning service confirms it with a reference. **OSP-HR10-DX-REQ02:** a failed or unknown outcome stays visible as such, can be retried without duplication and has a human route.

**OSP-HR10-DX-EXP01 — delivery experiment:** with synthetic data, run one journey for a small group, replay the scenes on real devices and signal, check receipts against the owning system and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; privacy, security, accessibility and employee representation owners accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Journey scenes:**
- **The Lost Pay Question:** The browser times out after submission and the colleague cannot tell whether a case exists.
- **The Visible Draft:** The next kiosk user, from a contractor firm, can see the previous draft.
- **The Tenant Alert:** A tenant maintenance emergency appears beside HR news on the staff screen.

**OSP-HR10-DX-T01 test portfolio:** The Lost Pay Question; The Visible Draft; lost response and retry; shared-device sign-out; keyboard-only task; out-of-region content. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; values are teaching figures):

| Record | Situation | Requests affected | Expected handling |
|---|---|---|---|
| OSP-HR10-R01 | The Lost Pay Question | 10 | Retrieve the state before any resend |
| OSP-HR10-R02 | The Visible Draft | 4 | One current owned answer |
| OSP-HR10-R03 | The Tenant Alert | 3 | Private route to a person |
| OSP-HR10-R04 | One service connection is down | 12 | Say unavailable and offer the fallback |
| OSP-HR10-R05 | Confirmed request, comparison case | 8 | Show reference, owner and state |

**Design areas to test:** purpose, journey boundary, human route, review; role, site, building access, device, language; worker ID, account, kiosk method, status; site, policy region, entity, manager; role page, site audience, rule; menu, plain labels, order; card, source, as-of time, error; move step, site badge, owner, date; policy, region, version, review date; query, building term, result type; type, priority, site, sender; building alarm, tenant incident system, pointer; request key, receipt, state, owner; topic, urgency, history, person; signal, basement, retry, queue; task, lighting, screen reader, language; idle clear, draft rule, sign-out; kiosk logs, purpose, viewer, retention; payroll, IT service, facilities connection; site space, moderator, tenant rule; question, region source, routing log, handoff; pulse, kiosk or mobile, threshold, action; link page, owner, usage, redirect; release note, kiosk regression, rollback; task, attempts, receipted, resolved, assisted.

**Simulation:** act as Ingrid Sørensen; open with the first journey scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OSP-HR10-DX-KPI01:** Receipt coverage = submissions confirmed by the owning service / submissions sampled; pair with task success by worker group and open accessibility defects. Baseline and target are not set.

**Trace:** OSP-HR10-CAP01 → OSP-HR10-VS01 → OSP-HR10-DX-REQ01/02 → OSP-HR10-ADR01 → OSP-HR10-DX-EXP01 → OSP-HR10-DX-T01 → OSP-HR10-DX-KPI01. **OSP-HR10-DX-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR10-ADX0-Architecting-Digital-Employee-Experience/11-HR10-RE-real-estate/0-The-Origin-Story/sprint/real-estate-digital-employee-experience-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DX- prefix) · [HR10 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR10-ADX0-Architecting-Digital-Employee-Experience/experience-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr10-employee-experience.md) · [matching Notion HR10 page](https://app.notion.com/p/3cdce6de608981538957ffefef1a5bce).
