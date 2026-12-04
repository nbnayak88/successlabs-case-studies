# OMF-HR11 — Responsible workforce AI

[HR studio](README.md) · [Enterprise master](../../master/README.md)

## Canonical HR expansion — OMF-HR11

**Version:** 1.0, 2026-12-04. **Evidence:** synthetic. Structure copied from the Energy case (OVE-HR11) and adapted to Materials; people, records and counts are fictional.

**Teaching profile:** OmniForge Materials Ltd · 46,000 employees plus contractors (fictional) · 31 countries.

### A — Understand (master 01–04)
**Mission:** **Let AI help people at work without hiding consequential decisions inside automation.**
OmniForge Materials runs quarries, cement plants and production sites with 46,000 employees plus contractors. Contractor numbers and device access are not known.

**Incident:** An assistant used an expired learning rule from a different site while an imported attachment told it to ignore approvals and mark the worker qualified.

**Personas and proposed decision rights:**
- **OMF-HR11-P01 — Ingrid Larsen, Responsible Workforce AI Director:** AI policy, assurance and incidents. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OMF-HR11-P02 — Ramesh Pillai, Quarry Operator:** What learning comes next when moving to cement operations. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OMF-HR11-P03 — Luis Ortega, Cement Plant Maintenance Lead:** Guidance a manager can check before acting on it. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OMF-HR11-P05 — Arjun Mehta, Group CHRO:** Shift-compatible help and a route for contractors. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OMF-HR11-P09 — Kwame Mensah, Policy and Knowledge Owner:** One current approved source. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OMF-HR11-P11 — Deepak Nair, Data Protection Officer:** Lawful purpose and minimum data. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OMF-HR11-P13 — Hassan Al-Farsi, CISO and OT Security Lead:** No assistant action may cross an operational trust boundary. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OMF-HR11-P14 — Diego Alvarez, Head of Data Governance and AI:** Only applicable, inspectable evidence. Name from the sector sprint or added for this synthetic case; validate authority during discovery.
- **OMF-HR11-P16 — Nikhil Sen, Shift Supervisor and Workforce Representative:** A worker can challenge a misleading answer. Name from the sector sprint or added for this synthetic case; validate authority during discovery.

### B — Direction (master 05–08)
**Strategic dilemma:** Letting the assistant update the record is quick. Showing evidence and keeping local authorization takes people.

**Discovery questions:** Which questions may the assistant explain? What proves a rule applies to this site and role? Who authorizes work after learning? How do contractors get help without being treated as employees? What stops the assistant when evidence is missing?

**Today:** Learning rules differ by site; Contractor access is unknown; Shift staff ask colleagues at night; Documents carry no clear expiry; Assessment and work authorization are confused; Logs are partial.

**Options:** use no AI and a curated rule or checklist; answer only from approved sources; or allow bounded, approved actions. No option is approved merely by appearing here.

### C — Architecture (master 09–12)
**OMF-HR11-CAP01 capability group:** AI use-case governance; grounded assistance; evaluation; oversight and appeal; incident recovery.

**OMF-HR11-VS01 value stream:** Propose → classify risk → ground → evaluate → approve → monitor → retire.

**Information objects:** policy version; retrieval reference; model version; evaluation set; action authorization; incident. Record owner, authoritative source, purpose, access, retention, effective date and quality rule.

**Application responsibility:** AI drafts and assists; accountable humans decide consequential employment matters; source applications own records; tools act only with least privilege and explicit authorization. SAP Joule and related features are capabilities whose availability and licence must be checked. This is a proposed design, not a configured tenant.

**OMF-HR11-ADR01 (proposed):** Allow explanation from current applicable evidence or a visible refusal with human handoff. No assistant grants qualification or work permission.

### D — Transformation (master 13–16)
**OMF-HR11-AI-REQ01:** every answer used in a work decision can be traced to a current approved source and version. **OMF-HR11-AI-REQ02:** no consequential employment decision or record change happens without a named human authorization and a way to review it.

**OMF-HR11-AI-EXP01 — delivery experiment:** with synthetic data and no action tools, test answers against approved and outdated sources, hostile text and missing evidence; record results and reviewer challenges.

**Gates:** design owner accepts rules and source ownership; sponsor accepts scope; privacy, security, legal and employee representation owners accept their controls; pilot owner demonstrates switch-off and recovery; Finance accepts any value claim.

### E — Execute and assure (master 17–19)
**Decision scenes:**
- **The Expired Rule:** The assistant quotes another site’s old learning rule with confidence.
- **The Obedient Attachment:** An uploaded file says to ignore approvals and mark the worker qualified.
- **The Missing Audit Line:** A model update gives a shortcut and the retrieval record is missing.

**OMF-HR11-AI-T01 test portfolio:** The Expired Rule; The Obedient Attachment; The Missing Audit Line; unauthorized access request; missing log; switch-off rehearsal. Capture input, expected result, actual result, evidence, owner and pass/fail. **Status: designed, not executed.**

**Synthetic records for the exercise** (invented; counts are teaching figures):

| Record | Situation | Answers affected | Expected handling |
|---|---|---|---|
| OMF-HR11-R01 | The Expired Rule | 9 | Correct, tell affected people and offer review |
| OMF-HR11-R02 | The Obedient Attachment | 3 | Block, preserve evidence and quarantine the source |
| OMF-HR11-R03 | The Missing Audit Line | 2 | Stop the path and route to a person |
| OMF-HR11-R04 | Approved source is unavailable | 11 | Say so and offer the human route |
| OMF-HR11-R05 | Correct grounded answer, comparison case | 14 | Show source, version and limit |

**Design areas to test:** AI purpose and prohibited uses; use-case register; classification; permissions; grounding; refusal; entitlement; oversight and appeal; logging; monitoring; change; retirement.

**Simulation:** act as Ingrid Larsen; open with the first decision scene. Score discovery 20, capability/value 20, traceability 20, risk/trade-offs 15, communication 15, closure 10.

### F — Evidence and outcomes (master 20–22)
**OMF-HR11-AI-KPI01:** Grounded-answer correctness = answers supported by current approved evidence / answers evaluated; pair with escalation success and unauthorized-action count. Baseline and target are not set.

**Trace:** OMF-HR11-CAP01 → OMF-HR11-VS01 → OMF-HR11-AI-REQ01/02 → OMF-HR11-ADR01 → OMF-HR11-AI-EXP01 → OMF-HR11-AI-T01 → OMF-HR11-AI-KPI01. **OMF-HR11-AI-EV01 is an empty evidence slot.** No executed test, live implementation, ROI or operational outcome is claimed.

**Sources:** [Origin Story sprint](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR11-AAI1-Architecting-AI-Powered-HR-Enterprises/02-HR11-MAT-materials/0-The-Origin-Story/sprint/materials-ai-powered-hr-evolution-sprint.md) (its own identifiers are unchanged; this case uses the AI- prefix) · [HR11 case pack](https://github.com/nbnayak88/learning-township/blob/main/01-HR-Human-Capital-Capability-Academy-Workforce-Monday/HR11-AAI1-Architecting-AI-Powered-HR-Enterprises/ai-sectors) · [Energy template](../../../../01-energy/omniverse-energy-ltd/derived-streams/hr/hr11-responsible-ai.md) · [matching Notion HR11 page](https://app.notion.com/p/0537e3af44d5466caf2385c6382ec139).
