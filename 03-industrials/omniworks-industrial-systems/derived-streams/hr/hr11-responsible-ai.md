# OW-HR11 — Responsible workforce AI

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OW-HR11

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR11) and adapted to Industrials; people, records and counts are fictional.

**Teaching profile:** OmniWorks Industrial Systems Ltd · 74,000 employees (fictional) · 36 countries.

### A — Understand (master 01–04)
**Mission:** **Let AI help people at work without hiding consequential decisions inside automation.**
OmniWorks runs 61 manufacturing, engineering and assembly facilities and 320 service depots with 74,000 employees in 36 countries.

**Incident:** A manager copilot gave an outdated policy meant for a different audience. It shaped a promotion discussion and logs were incomplete.

**Personas and proposed decision rights:**
- **OW-HR11-P01 — Dr. Tara Menon, Responsible Workforce AI Director:** AI policy, assurance and incidents. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OW-HR11-P02 — Carlos Mendes, Depot Maintenance Technician:** A fair promotion conversation and a way to contest. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OW-HR11-P03 — Laura Stein, Field Service Manager:** Advice that can be checked before it is repeated. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OW-HR11-P05 — Ben Foster, HR Operations Product Owner:** Faster service with less effort. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OW-HR11-P09 — Pablo Ruiz, Technical Policy Owner:** One applicable version for each audience. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OW-HR11-P11 — Julia Hoffmann, Data Protection Officer:** Lawful purpose and minimum data. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OW-HR11-P13 — Daniel Cho, AI Security and Model Risk Lead:** Testing, logging and rollback. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OW-HR11-P16 — Renate Vogel, Worker Ethics Representative:** No surveillance or hidden scoring. Name from the sector sprint or added for this synthetic case; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Closing cases automatically clears the queue. A challenge nobody answered is not resolved.

**Discovery questions:** Which audience does each policy apply to? What may a copilot draft and what may it never close? What must a log hold? Who answers an employee challenge? What evidence releases automation?

**Today:** Policies vary by plant and union agreement; Depot managers rely on memory; Case closure is measured by speed; Search returns old versions; Field staff reach HR late; Answer logs are partial.

**Options:** use no AI and a curated rule or checklist; answer only from approved sources; or allow bounded, approved actions. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OW-HR11-CAP01 capability group:** AI use-case governance; grounded assistance; evaluation; oversight and appeal; incident recovery.

**OW-HR11-VS01 value stream:** Propose → classify risk → ground → evaluate → approve → monitor → retire.

**Information objects:** policy version; retrieval reference; model version; evaluation set; action authorization; incident. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** AI drafts and assists; accountable humans decide consequential employment matters; source applications own records; tools act only with least privilege and explicit authorization. SAP Joule and related features are capabilities whose availability and licence must be checked. This is a proposed design, not a configured tenant.

**OW-HR11-ADR01 (proposed):** Separate an answer, a draft action and an authorized decision, and keep an employee’s challenge open until a person responds.

### D — Transformation (master 13–16)
**OW-HR11-AI-REQ01:** every answer used in a work decision can be traced to a current approved source and version. **OW-HR11-AI-REQ02:** no consequential employment decision or record change happens without a named human authorization and a way to review it.

**OW-HR11-AI-EXP01 — delivery experiment:** with synthetic data and no action tools, test answers against approved and outdated sources, hostile text and missing evidence; record results and reviewer challenges.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; privacy, security, legal and employee representation owners accept their controls; pilot owner demonstrates switch-off and recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **The Wrong Audience:** A copilot answer applies a head office rule to a depot technician.
- **The Auto-Closed Case:** A workflow proposes closing a promotion question after an AI reply.
- **The Thin Log:** An appeal arrives and the source version was never recorded.

**OW-HR11-AI-T01 test portfolio:** The Wrong Audience; The Auto-Closed Case; The Thin Log; unauthorized access request; missing log; switch-off rehearsal. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; counts are teaching figures):

| Record | Situation | Answers affected | Expected handling |
|---|---|---|---|
| OW-HR11-R01 | The Wrong Audience | 9 | Correct, tell affected people and offer review |
| OW-HR11-R02 | The Auto-Closed Case | 3 | Block, preserve evidence and quarantine the source |
| OW-HR11-R03 | The Thin Log | 2 | Stop the path and route to a person |
| OW-HR11-R04 | Approved source is unavailable | 11 | Say so and offer the human route |
| OW-HR11-R05 | Correct grounded answer, comparison case | 14 | Show source, version and limit |

**Design areas to test:** AI purpose and prohibited uses; use-case register; classification; permissions; grounding; refusal; entitlement; oversight and appeal; logging; monitoring; change; retirement.

**Simulation:** act as Dr. Tara Menon; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OW-HR11-AI-KPI01:** Grounded-answer correctness = answers supported by current approved evidence / answers evaluated; pair with escalation success and unauthorized-action count. Baseline and target are not set.

**Trace:** OW-HR11-CAP01 → OW-HR11-VS01 → OW-HR11-AI-REQ01/02 → OW-HR11-ADR01 → OW-HR11-AI-EXP01 → OW-HR11-AI-T01 → OW-HR11-AI-KPI01. **OW-HR11-AI-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR11-AAI1-Architecting-AI-Powered-HR-Enterprises/03-HR11-IND-industrials/0-The-Origin-Story/sprint/industrials-hr11-origin-evolution-sprint.md) (its own identifiers are unchanged; this case uses the AI- prefix) · [HR11 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR11-AAI1-Architecting-AI-Powered-HR-Enterprises/ai-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr11-responsible-ai.md) · [matching Notion HR11 page](https://app.notion.com/p/f96a44996783418cadc7eaba3aa6d02d).
