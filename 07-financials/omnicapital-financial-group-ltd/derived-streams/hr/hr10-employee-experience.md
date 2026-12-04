# OCF-HR10 — Digital employee experience

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OCF-HR10

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR10) and adapted to Financials; people, records and amounts are fictional. **Enterprise sponsors:** OCF-P05, OCF-P07. **Master anchors:** OCF-M03, OCF-M10, OCF-M11, OCF-M18. **Lead:** Nadia Fernandes.

**Teaching profile:** OmniCapital Financial Group Ltd · 32 countries (fictional) · Banking, insurance, wealth, payments and markets.

### A — Understand (master 01–04)
**Mission:** **Help every worker find the right service, know their request arrived and reach a person, without surveillance.**
OmniCapital operates banking, insurance, wealth, payments and markets businesses in 32 countries. Its sources disagree on headcount, so none is stated here.

**Incident:** A branch employee asked a confidential pay question on a shared workstation. The portal timed out after a case was created, and search offered an old policy for another entity.

**Personas and proposed decision rights:**
- **OCF-HR10-P01 — Nadia Fernandes, Group CHRO:** A front door that keeps confidentiality across businesses. Same name as enterprise persona OCF-P07. Proposed domain design owner; sponsor approves funding.
- **OCF-HR10-P02 — Priya Nair, Branch Employee:** A private pay answer from a shared workstation. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OCF-HR10-P03 — Ravi Patel, Mobile Insurance Field Adviser:** Secure help away from the office. Same name as enterprise persona OCF-P14. Domain counterpart; validate authority during discovery.
- **OCF-HR10-P04 — Elisa Romano, Internal Communications Lead:** Messages that reach the right people without noise. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OCF-HR10-P05 — Karen Ng, HR Service Delivery Owner:** Traceable cases with the right entity and owner. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Asking people to resubmit or showing every case to managers is simple and wrong. Resolving state and keeping privacy takes design.

**Discovery questions:** Which journeys are common across entities, and which are local? How is a created case recovered after a timeout? What may a manager see? How are information barriers kept in spaces and search? What may an assistant disclose?

**Today:** Entities keep separate portals and policy libraries; Branch workstations are shared; Cases can be created without a visible confirmation; Search ignores legal entity; Managers ask for case visibility; Resilience plans do not mention the front door.

**Options:** keep local portals with clear ownership; move to one front door for everything; or use a common front door with a few justified journeys and local content. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OCF-HR10-CAP01 capability group:** journey orchestration; content and knowledge; notifications; identity and access; accessible services; assisted routes; employee listening.

**OCF-HR10-VS01 value stream:** Need → discover service → authenticate → act → track → resolve → feedback.

**Information objects:** service case; journey; language; accessibility need; notification priority; feedback. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central and service applications own facts and transactions; SAP SuccessFactors Work Zone presents and orchestrates; Joule and Qualtrics are capabilities whose licensing must be checked; a portal card never overwrites a source record. This is a proposed design, not a configured tenant.

**OCF-HR10-ADR01 (proposed):** Resolve submission state, preserve the case reference and offer a private human channel, with guidance scoped to the legal entity.

### D — Transformation (master 13–16)
**OCF-HR10-DX-REQ01:** a request is shown as received only when the owning service confirms it with a reference. **OCF-HR10-DX-REQ02:** a failed or unknown outcome stays visible as such, can be retried without duplication and has a human route.

**OCF-HR10-DX-EXP01 — delivery experiment:** with synthetic data, run one journey for a small group, replay the scenes on real devices and signal, check receipts against the owning system and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; privacy, security, accessibility and employee representation owners accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Journey scenes:**
- **The Hidden Case:** The portal times out after creating a case and the employee wants to submit again.
- **The Wrong Entity:** Search returns an obsolete policy belonging to another legal entity.
- **The Open Draft:** A confidential pay draft remains on a branch workstation for the next user.

**OCF-HR10-DX-T01 test portfolio:** The Hidden Case; The Wrong Entity; lost response and retry; shared-device sign-out; keyboard-only task; out-of-region content. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; values are teaching figures):

| Record | Situation | Requests affected | Expected handling |
|---|---|---|---|
| OCF-HR10-R01 | The Hidden Case | 10 | Retrieve the state before any resend |
| OCF-HR10-R02 | The Wrong Entity | 4 | One current owned answer |
| OCF-HR10-R03 | The Open Draft | 3 | Private route to a person |
| OCF-HR10-R04 | One service connection is down | 12 | Say unavailable and offer the fallback |
| OCF-HR10-R05 | Confirmed request, comparison case | 8 | Show reference, owner and state |

**Design areas to test:** purpose, entity scope, access limit, review; role, entity, branch, device, access class; worker ID, strong sign-in, status; entity, country, role, secondment; role page, entity audience, barrier rule; menu, entity switch, labels; card, source, entity, as-of time; joiner step, screening owner, access date; policy, entity, jurisdiction, version; query, entity filter, permission; type, priority, entity, record rule; crisis channel, resilience plan, pointer; case reference, state, time, entity, owner; topic, confidentiality class, handoff; network, managed device, retry; task, keyboard, screen reader, language; session timeout, draft storage, clipboard, print; logs, purpose, viewer, retention, region; payroll, case, identity, learning connection; space, membership, barrier, retention; question, entity source, log, handoff; survey, threshold, entity cut, action; entity portal, records duty, owner, redirect; release note, regression, resilience test, rollback; task, attempts, confirmed, resolved, assisted.

**Simulation:** act as Nadia Fernandes; open with the first journey scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OCF-HR10-DX-KPI01:** Receipt coverage = submissions confirmed by the owning service / submissions sampled; pair with task success by worker group and open accessibility defects. Baseline and target are not set.

**Trace:** OCF-HR10-CAP01 → OCF-HR10-VS01 → OCF-HR10-DX-REQ01/02 → OCF-HR10-ADR01 → OCF-HR10-DX-EXP01 → OCF-HR10-DX-T01 → OCF-HR10-DX-KPI01. **OCF-HR10-DX-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR10-ADX0-Architecting-Digital-Employee-Experience/07-HR10-FIN-financials/0-The-Origin-Story/sprint/financials-digital-employee-experience-evolution-sprint.md) (its own identifiers are unchanged; this case uses the DX- prefix) · [HR10 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR10-ADX0-Architecting-Digital-Employee-Experience/experience-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr10-employee-experience.md) · [matching Notion HR10 page](https://app.notion.com/p/2626744de2ab4bf7b418bb3104d90f4e).
