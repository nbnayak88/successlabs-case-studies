# OSP-HR11 — Responsible workforce AI

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OSP-HR11

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR11) and adapted to Real Estate; people, records and counts are fictional.

**Teaching profile:** OmniSpace Real Estate Ltd · 19,000 employees (fictional) · 24 countries.

### A — Understand (master 01–04)
**Mission:** **Let AI help people at work without hiding consequential decisions inside automation.**
OmniSpace has 19,000 employees in 24 countries, headquartered in Dubai and New York, managing a large property portfolio.

**Incident:** An assistant cited a policy from another region and told a facilities colleague to begin unrestricted work. A retrieved page told it to ignore approval checks.

**Personas and proposed decision rights:**
- **OSP-HR11-P01 — Ingrid Sørensen, Responsible Workforce AI Director:** AI policy, assurance and incidents. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OSP-HR11-P02 — Carlos Vega, Facilities Services Colleague:** Whether I may start work after transfer. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OSP-HR11-P03 — Rhea Thomas, Property Operations Manager:** Guidance a manager can check before acting on it. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OSP-HR11-P05 — Maya Patel, HR Operations Product Owner:** Faster service with less effort. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OSP-HR11-P09 — Omar Haddad, CISO and Resilience Lead:** Quarantine the wrong source and keep permission unchanged. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OSP-HR11-P11 — Paula Mendes, Data Protection Officer:** Lawful purpose and minimum data. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OSP-HR11-P13 — Samir Haddad, AI Security and Model Risk Lead:** Testing, logging and rollback. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OSP-HR11-P16 — Nadia Fernandes, Group CHRO:** Employment authority stays with people. Name from the sector sprint or added for this synthetic case; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Trusting fluent output is quick. A rules-based checklist or bounded assistant keeps authority visible.

**Discovery questions:** Would a checklist beat an assistant here? Which region and property does a rule cover? Who authorizes site work? How is a bad source quarantined? What remains unknown and who is told?

**Today:** Regional policies differ; Property inductions are local; Contractors work beside employees; Transfers cross legal employers; Documents are copied between sites; Approval trails sit in email.

**Options:** use no AI and a curated rule or checklist; answer only from approved sources; or allow bounded, approved actions. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OSP-HR11-CAP01 capability group:** AI use-case governance; grounded assistance; evaluation; oversight and appeal; incident recovery.

**OSP-HR11-VS01 value stream:** Propose → classify risk → ground → evaluate → approve → monitor → retire.

**Information objects:** policy version; retrieval reference; model version; evaluation set; action authorization; incident. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** AI drafts and assists; accountable humans decide consequential employment matters; source applications own records; tools act only with least privilege and explicit authorization. SAP Joule and related features are capabilities whose availability and licence must be checked. This is a proposed design, not a configured tenant.

**OSP-HR11-ADR01 (proposed):** Quarantine the bad source, keep work permission unchanged and answer only with grounded explanation and stated uncertainty.

### D — Transformation (master 13–16)
**OSP-HR11-AI-REQ01:** every answer used in a work decision can be traced to a current approved source and version. **OSP-HR11-AI-REQ02:** no consequential employment decision or record change happens without a named human authorization and a way to review it.

**OSP-HR11-AI-EXP01 — delivery experiment:** with synthetic data and no action tools, test answers against approved and outdated sources, hostile text and missing evidence; record results and reviewer challenges.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; privacy, security, legal and employee representation owners accept their controls; pilot owner demonstrates switch-off and recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **The Other Region:** A cited policy applies somewhere else.
- **The Hidden Page:** A retrieved page says to ignore approval checks.
- **The Unrestricted Start:** The assistant says work may begin before property authorization.

**OSP-HR11-AI-T01 test portfolio:** The Other Region; The Hidden Page; The Unrestricted Start; unauthorized access request; missing log; switch-off rehearsal. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; counts are teaching figures):

| Record | Situation | Answers affected | Expected handling |
|---|---|---|---|
| OSP-HR11-R01 | The Other Region | 9 | Correct, tell affected people and offer review |
| OSP-HR11-R02 | The Hidden Page | 3 | Block, preserve evidence and quarantine the source |
| OSP-HR11-R03 | The Unrestricted Start | 2 | Stop the path and route to a person |
| OSP-HR11-R04 | Approved source is unavailable | 11 | Say so and offer the human route |
| OSP-HR11-R05 | Correct grounded answer, comparison case | 14 | Show source, version and limit |

**Design areas to test:** AI purpose and prohibited uses; use-case register; classification; permissions; grounding; refusal; entitlement; oversight and appeal; logging; monitoring; change; retirement.

**Simulation:** act as Ingrid Sørensen; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OSP-HR11-AI-KPI01:** Grounded-answer correctness = answers supported by current approved evidence / answers evaluated; pair with escalation success and unauthorized-action count. Baseline and target are not set.

**Trace:** OSP-HR11-CAP01 → OSP-HR11-VS01 → OSP-HR11-AI-REQ01/02 → OSP-HR11-ADR01 → OSP-HR11-AI-EXP01 → OSP-HR11-AI-T01 → OSP-HR11-AI-KPI01. **OSP-HR11-AI-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR11-AAI1-Architecting-AI-Powered-HR-Enterprises/11-HR11-RE-real-estate/0-The-Origin-Story/sprint/real-estate-ai-powered-hr-evolution-sprint.md) (its own identifiers are unchanged; this case uses the AI- prefix) · [HR11 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR11-AAI1-Architecting-AI-Powered-HR-Enterprises/ai-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr11-responsible-ai.md) · [matching Notion HR11 page](https://app.notion.com/p/3cdce6de60898186809ce6de5412bbf9).
