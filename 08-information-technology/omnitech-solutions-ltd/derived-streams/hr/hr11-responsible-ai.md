# OTS-HR11 — Responsible workforce AI

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OTS-HR11

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR11) and adapted to Information Technology; people, records and counts are fictional.

**Teaching profile:** OmniTech Solutions Ltd · 98,000 employees (fictional) · 41 countries.

### A — Understand (master 01–04)
**Mission:** **Let AI help people at work without hiding consequential decisions inside automation.**
OmniTech has 98,000 employees in 41 countries across cloud and platform, enterprise software, cybersecurity, AI and data, and managed services.

**Incident:** An assistant answered a mobility question from an obsolete policy and retrieved a restricted client’s staffing note.

**Personas and proposed decision rights:**
- **OTS-HR11-P01 — Grace Menon, AI Product and Model Governance Lead:** Contain the path and keep a minimised trace. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OTS-HR11-P02 — Ananya Gupta, Consulting Engineer:** A correct mobility answer without client data exposure. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OTS-HR11-P03 — Leo Martins, Engineering Delivery Manager:** Guidance a manager can check before acting on it. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OTS-HR11-P05 — Ravi Patel, HR Operations Product Owner:** Faster service with less effort. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OTS-HR11-P09 — Mei Lin, Data Governance and Knowledge Lead:** Which policy and which client context were used. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OTS-HR11-P11 — Oskar Lind, Data Protection Officer:** Lawful purpose and minimum data. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OTS-HR11-P13 — Marcus Okoro, AI Security and Model Risk Lead:** Testing, logging and rollback. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OTS-HR11-P16 — Nadia Fernandes, Group CHRO:** Convenience without losing human decisions. Name from the sector sprint or added for this synthetic case; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** A better prompt looks like a fix. An authorization failure cannot be prompted away.

**Discovery questions:** Which data may an HR assistant ever index? Who may build an agent that reads HR data? What proves access control works outside the prompt? What is kept in an incident trace? What must pass before restoring service?

**Today:** Teams build agents independently; Client restrictions live in contracts; Indexes copy documents without permissions; Remote staff rely on chat; Releases ship weekly; Logs are verbose and widely readable.

**Options:** use no AI and a curated rule or checklist; answer only from approved sources; or allow bounded, approved actions. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OTS-HR11-CAP01 capability group:** AI use-case governance; grounded assistance; evaluation; oversight and appeal; incident recovery.

**OTS-HR11-VS01 value stream:** Propose → classify risk → ground → evaluate → approve → monitor → retire.

**Information objects:** policy version; retrieval reference; model version; evaluation set; action authorization; incident. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** AI drafts and assists; accountable humans decide consequential employment matters; source applications own records; tools act only with least privilege and explicit authorization. SAP Joule and related features are capabilities whose availability and licence must be checked. This is a proposed design, not a configured tenant.

**OTS-HR11-ADR01 (proposed):** Stop the affected path, contain access, keep a minimised trace and route to a specialist before any restored release.

### D — Transformation (master 13–16)
**OTS-HR11-AI-REQ01:** every answer used in a work decision can be traced to a current approved source and version. **OTS-HR11-AI-REQ02:** no consequential employment decision or record change happens without a named human authorization and a way to review it.

**OTS-HR11-AI-EXP01 — delivery experiment:** with synthetic data and no action tools, test answers against approved and outdated sources, hostile text and missing evidence; record results and reviewer challenges.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; privacy, security, legal and employee representation owners accept their controls; pilot owner demonstrates switch-off and recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **The Obsolete Policy:** A fluent answer cites a retired mobility rule.
- **The Client Note:** Search returns a restricted client’s staffing note.
- **The Weekly Release:** A model change ships and behaviour regresses.

**OTS-HR11-AI-T01 test portfolio:** The Obsolete Policy; The Client Note; The Weekly Release; unauthorized access request; missing log; switch-off rehearsal. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; counts are teaching figures):

| Record | Situation | Answers affected | Expected handling |
|---|---|---|---|
| OTS-HR11-R01 | The Obsolete Policy | 9 | Correct, tell affected people and offer review |
| OTS-HR11-R02 | The Client Note | 3 | Block, preserve evidence and quarantine the source |
| OTS-HR11-R03 | The Weekly Release | 2 | Stop the path and route to a person |
| OTS-HR11-R04 | Approved source is unavailable | 11 | Say so and offer the human route |
| OTS-HR11-R05 | Correct grounded answer, comparison case | 14 | Show source, version and limit |

**Design areas to test:** AI purpose and prohibited uses; use-case register; classification; permissions; grounding; refusal; entitlement; oversight and appeal; logging; monitoring; change; retirement.

**Simulation:** act as Grace Menon; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OTS-HR11-AI-KPI01:** Grounded-answer correctness = answers supported by current approved evidence / answers evaluated; pair with escalation success and unauthorized-action count. Baseline and target are not set.

**Trace:** OTS-HR11-CAP01 → OTS-HR11-VS01 → OTS-HR11-AI-REQ01/02 → OTS-HR11-ADR01 → OTS-HR11-AI-EXP01 → OTS-HR11-AI-T01 → OTS-HR11-AI-KPI01. **OTS-HR11-AI-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR11-AAI1-Architecting-AI-Powered-HR-Enterprises/08-HR11-IT-information-technology/0-The-Origin-Story/sprint/information-technology-hr11-origin-story.md) (its own identifiers are unchanged; this case uses the AI- prefix) · [HR11 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR11-AAI1-Architecting-AI-Powered-HR-Enterprises/ai-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr11-responsible-ai.md) · [matching Notion HR11 page](https://app.notion.com/p/3d0ce6de60898137871df7a14e54ed96).
