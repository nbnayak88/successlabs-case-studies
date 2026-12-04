# OTS-HR10 — Digital employee experience

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OTS-HR10

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR10) and adapted to Information Technology; people, records and amounts are fictional. **Enterprise sponsors:** OTS-P06, OTS-P07, OTS-P13. **Master anchors:** OTS-M03, OTS-M09, OTS-M11, OTS-M18. **Lead:** Nadia Fernandes.

**Teaching profile:** OmniTech Solutions Ltd · 98,000 employees (fictional) · 41 countries.

### A — Understand (master 01–04)
**Mission:** **Help every worker find the right service, know their request arrived and reach a person, without surveillance.**
OmniTech has 98,000 employees in 41 countries across cloud and platform, enterprise software, cybersecurity, AI and data, and managed services.

**Incident:** Remote engineers kept resubmitting the same HR request. The banner said success, no receipt existed and the cached answer belonged to another region.

**Personas and proposed decision rights:**
- **OTS-HR10-P01 — Nadia Fernandes, Group CHRO:** Reliable help for remote and client-site staff. Same name as enterprise persona OTS-P07. Proposed domain design owner; sponsor approves funding.
- **OTS-HR10-P02 — Ananya Gupta, Platform Engineer:** A status I can check without raising a second ticket. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OTS-HR10-P03 — Leo Martins, Managed-Services Consultant:** Access from client sites with restrictions. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OTS-HR10-P04 — Katrin Schulz, Internal Communications Lead:** Messages that reach the right people without noise. Name taken from the sprint or added for this synthetic case. Domain counterpart; validate authority during discovery.
- **OTS-HR10-P05 — Ravi Patel, HR Service Delivery Owner:** Fewer duplicates and clear escalation. Same name as enterprise persona OTS-P14. Domain counterpart; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Showing success on every click or asking for resubmission looks responsive. Confirming receipt and routing the policy question to an owner takes discipline.

**Discovery questions:** Which requests cause the most repeats? What does acknowledgement require? How is regional content kept out of caches and answers? Which collaboration tool is the real front door? What may an agent do without asking?

**Today:** Intranet, chat bots and ticket tools overlap; Engineers work remotely across time zones; Success banners precede acknowledgement; Cached answers cross regions; Client networks restrict access; Teams build unofficial help pages.

**Options:** keep local portals with clear ownership; move to one front door for everything; or use a common front door with a few justified journeys and local content. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OTS-HR10-CAP01 capability group:** journey orchestration; content and knowledge; notifications; identity and access; accessible services; assisted routes; employee listening.

**OTS-HR10-VS01 value stream:** Need → discover service → authenticate → act → track → resolve → feedback.

**Information objects:** service case; journey; language; accessibility need; notification priority; feedback. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** Employee Central and service applications own facts and transactions; SAP SuccessFactors Work Zone presents and orchestrates; Joule and Qualtrics are capabilities whose licensing must be checked; a portal card never overwrites a source record. This is a proposed design, not a configured tenant.

**OTS-HR10-ADR01 (proposed):** Separate submission acknowledgement from resolution, offer a safe status lookup and give confidential and accessible human routes.

### D — Transformation (master 13–16)
**OTS-HR10-DX-REQ01:** a request is shown as received only when the owning service confirms it with a reference. **OTS-HR10-DX-REQ02:** a failed or unknown outcome stays visible as such, can be retried without duplication and has a human route.

**OTS-HR10-DX-EXP01 — delivery experiment:** with synthetic data, run one journey for a small group, replay the scenes on real devices and signal, check receipts against the owning system and collect employee feedback.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; privacy, security, accessibility and employee representation owners accept their controls; pilot owner demonstrates recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Journey scenes:**
- **The Silent Timeout:** HELP request submission times out and the engineer sees a success banner but no receipt.
- **The Cached Region:** An answer cached for one region is served to a worker in another.
- **The Private Concern:** A confidential concern is typed into a team chat assistant.

**OTS-HR10-DX-T01 test portfolio:** The Silent Timeout; The Cached Region; lost response and retry; shared-device sign-out; keyboard-only task; out-of-region content. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; values are teaching figures):

| Record | Situation | Requests affected | Expected handling |
|---|---|---|---|
| OTS-HR10-R01 | The Silent Timeout | 10 | Retrieve the state before any resend |
| OTS-HR10-R02 | The Cached Region | 4 | One current owned answer |
| OTS-HR10-R03 | The Private Concern | 3 | Private route to a person |
| OTS-HR10-R04 | One service connection is down | 12 | Say unavailable and offer the fallback |
| OTS-HR10-R05 | Confirmed request, comparison case | 8 | Show reference, owner and state |

**Design areas to test:** purpose, assistant limit, human route, review; role, region, client site, tool, time zone; worker ID, single sign-on, status; region, entity, project, manager; role page, group source, rule; home, chat entry, deep link, labels; card, API source, cache age, error; joiner step, device, access, owner; article, region, version, grounding flag; query, region filter, source type; type, priority, channel, quiet hours; incident tooling, on-call, pointer; request ID, state, idempotency key, owner; topic, confidentiality, channel, person; client network, proxy, offline, retry; task, keyboard, screen reader, plain language; session, device posture, cache; conversation logs, purpose, viewer, retention; case, identity, collaboration, payroll connection; channel, moderator, bot presence, closure; question, grounding source, action preview, log; survey, in-flow rating, threshold, action; wiki, bot, ticket form, owner, redirect; release note, model change, regression, rollback; task, attempts, acknowledged, resolved, repeat.

**Simulation:** act as Nadia Fernandes; open with the first journey scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OTS-HR10-DX-KPI01:** Receipt coverage = submissions confirmed by the owning service / submissions sampled; pair with task success by worker group and open accessibility defects. Baseline and target are not set.

**Trace:** OTS-HR10-CAP01 → OTS-HR10-VS01 → OTS-HR10-DX-REQ01/02 → OTS-HR10-ADR01 → OTS-HR10-DX-EXP01 → OTS-HR10-DX-T01 → OTS-HR10-DX-KPI01. **OTS-HR10-DX-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR10-ADX0-Architecting-Digital-Employee-Experience/08-HR10-IT-information-technology/0-The-Origin-Story/sprint/information-technology-hr10-origin-story.md) (its own identifiers are unchanged; this case uses the DX- prefix) · [HR10 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR10-ADX0-Architecting-Digital-Employee-Experience/experience-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr10-employee-experience.md) · [matching Notion HR10 page](https://app.notion.com/p/3d0ce6de6089818ba594fbb1ba5cd91e).
