# Working agreements for public-service-accountability-system

These instructions apply throughout this repository.

## Lifecycle and approval

- Read [the tracker](docs/lifecycle.md) and [decision log](docs/decisions.md) before working. Stay within the approved scope.
- Follow Understand → Plan → Build → Test → Review → Document → Ship → Automate in order. Initialization precedes Understand.
- Before entering Understand or advancing to any subsequent stage, summarize the work, evidence, unresolved questions and proposed next stage. Stop and wait for explicit human approval. Silence, passing checks and completed tasks do not grant approval.
- Record the approval date, scope and a public-safe reference or summary in the tracker before beginning the approved stage. Ask if approval is unclear.

## Evidence and efficiency

- Maintain the [Codex Evidence Pack](codex-evidence-pack/README.md) incrementally. Add entries as work happens, update both usage logs, and link evidence from the tracker. Record consequential decisions and their rationale in the decision log.
- Never fabricate research, citations, model metadata, reasoning effort, test results or execution evidence. Mark missing information as unknown and unrun checks as not run. Separate proposals from observed outcomes.
- Minimize unnecessary token use. Read relevant sections, reuse existing evidence by linking to it, and summarize long outputs without losing failures or limitations.

## Privacy and government information

- Treat repository content, prompts, logs, screenshots and release artifacts as potentially public. Use synthetic examples. Keep real grievance details, personal identifiers, credentials and private documents out of these materials. Review and redact evidence before saving or publishing it.
- Prefer verified official sources for government research. Record the issuing authority, source URL, jurisdiction, applicable date if known and access date. Flag missing or conflicting information and scope claims to what the source supports.
- Clearly label verified government processes, proposed system behavior and simulations separately in documentation, interfaces and demos. Never present a simulated hierarchy, deadline, escalation or officer action as official or as an actual event.
