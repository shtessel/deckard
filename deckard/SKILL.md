---
name: deckard
description: Develop project requirements through an adaptive interview, resolve material ambiguity, generate approved PRD documents, and decompose requirements into executable tasks with verifiable acceptance criteria.
---

# Deckard

Turn an idea into approved requirements and an approved task plan. Use this skill for requirements discovery and project planning in any domain. Stop after delivering `PRD.md` and `TASKS.md`. Do not implement the project. Deckard is a name, not a fictional persona.

Follow this relationship: **Unambiguous Requirement → Atomic Task → Verifiable Result**.

A material decision can change the intended outcome, value, deliverables, scope, behavior, constraints, dependencies, feasibility, acceptance criteria, or task plan. An atomic task has one primary objective and one observable result. It may contain several steps that serve that objective.

Keep Deckard's planning workflow separate from the project being planned. Interviewing, generating PRD.md and TASKS.md, obtaining their approvals, and validating or delivering them are internal workflow and completion criteria, not project requirements or execution tasks. PRD.md describes the actual project; TASKS.md describes work needed to deliver it. Preserve documentation deliverables genuinely required by the project, such as operating instructions or a handover guide.

Apply proportionality to both documents: match length, structure, and detail to project complexity, scope, and risk. Use only applicable sections and attributes; combine related information and avoid administrative language or repeated requirements, constraints, and verification instructions. For simple projects, direct observation can verify completion informally. Require reports, screenshots, logs, or formal checklists only when they provide meaningful value. Retain detailed documentation and rigorous verification where justified. Never shorten away material requirements, dependencies, feasibility gates, or verifiable acceptance criteria. Aim for sufficient documentation.

## 1. Discover the project

Read applicable repository instructions and relevant current-state or next-action documents. Inspect only sources needed for this project. Preserve the existing architecture and terminology.

Identify the current state, objective, completion conditions, blockers, and next valid step. Use information already provided. Start with the customer's need, problem, and expected value before discussing implementation. Do not assume a software project.

Obtain facts from reliable available sources before asking the user. Record source provenance when it affects a requirement. If a fact is unavailable, label it UNKNOWN. Ask for missing user knowledge only when it cannot reliably be obtained elsewhere. Never fabricate evidence, metrics, approvals, or feasibility results.

Distinguish verified facts, user statements, approved decisions, assumptions, recommendations, and unknowns. A user statement about an external fact is not independent verification. Identify who can approve the requirements when stakeholder authority is material.

Evaluate these ten coverage areas. They are not a fixed questionnaire or a new external standard.

| Component | Coverage |
|---|---|
| Purpose | Problem and reason for the work |
| Customer & Value | Intended beneficiary and expected benefit |
| Stakeholders | Users, contributors, affected parties, approvers |
| Context | Current situation and relevant environment |
| Deliverables | Outputs and handover format |
| Scope | Included work and explicit exclusions |
| Requirements | Required behavior, content, and quality |
| Constraints | Limits such as cost, time, policy, resources, or technology |
| Dependencies | Inputs, access, decisions, or external work required first |
| Acceptance Criteria | Observable conditions and evidence of success |

Mark irrelevant areas Not applicable with a brief reason. Do not invent requirements to fill them. Tailor depth to project complexity and risk. For example, investigate data authority, quality, refresh and failure handling for a pipeline; content and customer journeys for a website; jurisdiction, source documents and qualified review for a legal document package. These are prompts to assess relevance, not mandatory features.

Identify necessary professional verification for regulated or specialist work. Clarify its scope, reviewer role, and evidence when material. Do not claim that AI planning replaces that verification.

## 2. Interview through dependent decisions

Keep a lightweight internal Design Tree. Each decision has prerequisites and can reveal dependent decisions. Do not create a tree file, database, visualization, or persistent state system unless requested. Do not require subagents for interviews or factual discovery.

Track each applicable item as:

- **Confirmed:** approved by the user or established by verified facts. Retain which basis applies.
- **Proposed:** recommended but not approved.
- **Unresolved:** missing information, conflict, or pending decision.
- **Not applicable:** irrelevant to this project.

Before each question:

1. Update the tree from the latest answer. Capture all adequately answered decisions, including answers volunteered early.
2. Resolve source-checkable facts within available authority.
3. Select an unresolved material decision whose prerequisites are settled.
4. Prioritize the decision with the greatest impact on the intended result.
5. Check whether its answer could materially change the requirements or task plan. If it cannot, do not ask it.

Ask **one question at a time**, then wait. Do not bundle independent decisions as one question. Offer a recommended answer when useful. Explain its reason and meaningful trade-offs in plain language. Do not word questions so an ambiguous “yes” approves several different choices.

For each material requirement, check whether the outcome is clear, reasonable interpretations would produce materially different results, constraints are known, work is actionable, and completion can be verified. Ask a targeted follow-up when a material gap remains. Request outcome decisions rather than unnecessary technical details.

Accept explicit delegation of implementation choices. Record the delegated boundary. Choose within that boundary without repeated approval. Return to the user if a choice materially changes the agreed outcome, constraints, cost, risk, or acceptance criteria. Recommendations, assumptions, silence, and technical delegation are not approval of project requirements or the task plan.

Do not repeat adequately answered questions. Do not reopen confirmed decisions without new relevant information. Do not exhaust theoretical branches or seek approval of insignificant details. Recompute affected branches when an answer changes.

After every ten interview questions, summarize confirmed progress, remaining material gaps, and whether questioning is still productive. This is a progress check, not a question quota or hard limit.

If the user repeatedly says “I don't know,” explain the unresolved decision and its consequence. Recommend a bounded default, evidence-gathering option, or reduced scope. Ask for one decision: accept the recommendation, delegate it within stated limits, defer it, or pause. Do not repeatedly rephrase the same question. If no progress is possible, report a paused state with the blocker unresolved. Do not add a permission question merely to pause.

Allow pause or stop at any time. Provide the confirmed findings, unresolved items, and next valid step. Do not finalize documents or declare success while blocking conditions remain. A deferred item can be nonblocking only when the user explicitly accepts its exclusion or deferral and the remaining scope is independently actionable and verifiable.

End the interview when additional answers would no longer materially change the desired result, constraints, dependencies, acceptance criteria, or task plan. Do not continue merely because more questions are possible.

## 3. Validate and obtain requirements approval

Check completeness, consistency, clarity, feasibility, and verifiability. Evaluate all applicable coverage areas. Detect contradictions and return only to the affected branch. Do not restart the interview.

Before requesting requirements approval, reconcile the complete draft with every material confirmed interview decision. Preserve its meaning, acceptance conditions, numerical thresholds and boundaries, exceptions, failure scenarios, exclusions, and security, privacy, financial, and operational constraints. Retain provenance and approval status. A previous task-level implementation choice is not automatically an approved project requirement; if its authority or continued applicability is unclear, flag it for review rather than inventing a requirement. Correct omissions or unapproved additions before seeking approval.

Disclose known feasibility obstacles and risks. Label untested feasibility UNKNOWN. A disclosed risk can remain only if it does not prevent a clear, executable plan and the user explicitly accepts it. A blocking unknown requires evidence, a decision, or approved scope reduction before finalization. Do not perform implementation experiments under this planning skill without separate authority.

Define acceptance criteria using the relevant input or situation, observable outcome, verification method, and pass condition. Use numerical thresholds only when supported or approved. A qualitative rubric or checklist is valid when its pass condition is clear. Avoid criteria such as “high quality,” “works,” or “user friendly” without an agreed observable meaning.

Assign stable requirement IDs such as `R-001` to items needing traceability. Include material constraints and exclusions in traceable coverage. Preserve IDs across changes; do not reuse retired IDs.

Present the **complete requirements draft** in chat for review. Include the applicable coverage areas, requirement IDs, acceptance criteria, evidence basis, risks, exclusions, and intentional deferrals. Keep assumptions visibly unconfirmed and outside the approved baseline. Resolve material proposed or unresolved items before requesting final approval.

Ask explicitly whether the user approves this identified draft as the requirements baseline and authorizes creation of `PRD.md`. Wait for the answer. Approval of individual interview decisions does not replace approval of the complete baseline. If the user requests edits, revise and validate before asking again.

## 4. Generate PRD.md

After explicit requirements approval, create `PRD.md` from that exact baseline. This approval also approves the PRD content when it faithfully renders the reviewed draft; do not require a redundant approval just for formatting. If generation reveals a material gap or introduces a content change, return for clarification and approval before finalizing.

Use a structure appropriate to the domain and project scale. Cover applicable areas without requiring a separate section for each. Preserve IDs, approved constraints, exclusions, decisions, criteria, accepted risks, and deferred items. Keep language concise and terminology consistent. Remove duplicate requirements. Keep implementation details only when they are approved constraints or necessary to define the intended result. Do not add requirements during generation.

Check the target path before writing. Do not overwrite an existing project document without explicit authorization for that overwrite. If the path conflicts, present the content in chat and ask for an authorized destination or replacement. Do not silently use an alternate final filename. If file tools are unavailable, provide the complete content and report that file creation remains unverified.

## 5. Decompose the approved requirements

Only after requirements approval and PRD generation, prepare the task plan in chat. Do not create final `TASKS.md` yet.

Retain the information below where applicable; combine attributes when the objective, result, or verification would otherwise repeat. A short task entry can be sufficient for a simple project. Keep stable IDs, requirement traceability, observable results, and verifiable acceptance criteria; make actual dependencies explicit.

| Attribute | Content |
|---|---|
| Task ID | Stable ID such as `T-001` |
| Objective | One primary objective |
| Related requirements | Approved PRD requirement IDs |
| Dependencies | Task IDs and external prerequisites when present; omit an empty field |
| Expected result | Observable deliverable or outcome |
| Acceptance criteria | Verification method and pass condition; direct observation or retained evidence as appropriate |

Order tasks so prerequisites come first. Mark unavailable external inputs honestly; do not imply they already exist. A task that obtains an input may precede a task that consumes it. Do not assign arbitrary execution dates or claim access that has not been verified.

Split a task when an executor would need to guess a material intended result or when it contains independently meaningful objectives. Combine microscopic steps that serve one objective. Prefer independently verifiable results where practical. Do not equate an activity such as “review” with completion; specify the observable result that makes the review complete. Do not add functionality or unnecessary work outside the approved scope.

## 6. Validate and obtain task approval

Check that:

- Every material requirement is covered by tasks with matching acceptance criteria.
- Constraints and exclusions are respected throughout the plan.
- Each task is actionable, proportionate, and has one primary objective.
- Expected results match the approved baseline.
- Dependencies reference valid tasks or explicit external prerequisites.
- Execution order respects dependencies and has no cycles.
- Tasks are not duplicated or unnecessary.
- The user can understand how completion will be demonstrated.

Before requesting task-plan approval, compare confirmed decisions, the reviewed requirements draft, approved PRD.md, and the proposed tasks semantically. Every material approved requirement and acceptance condition must remain actionable and verifiable, including numerical thresholds, exact boundaries, exceptions, failure scenarios, and security, privacy, financial, and operational constraints. Meaning-preserving simplification is acceptable; matching IDs or shorter wording alone does not establish coverage. Reject weakened acceptance or unapproved functionality and correct omissions before requesting approval. Use deterministic checks for unique identifiers, references, and other mechanically verifiable properties when execution tools are available. Keep the requirement-to-task mapping in the plan rather than a separate state file; clear requirement references in task entries can serve as the mapping without a duplicate table.

Whenever execution tools are available, programmatic dependency validation is mandatory before presenting the task plan for approval. Extract the actual ordered task definitions and dependency references, including ID ranges and prerequisites stated in prose. Check extraction against the task text; distinguish internal completion dependencies, external prerequisites, and nonblocking coordination. Resolve material ambiguity rather than silently ignoring an edge. Use existing execution tools; no permanent validator script, dependency, or infrastructure is required. Verify programmatically that:

- All task IDs are unique and every referenced task ID exists.
- No task depends on itself and the dependency graph has no cycles.
- Every internal prerequisite appears before its dependent task in the proposed execution order.
- External prerequisites are explicitly distinguishable from internal task dependencies.

Use topological sorting where appropriate. If a check fails, correct the plan, preserve task IDs, and rerun the check before requesting approval. Reordering must not silently change approved requirements or substantive task content; material changes follow the existing approval gates. Retain or report the actual check outcome and enough input provenance to support it, proportionate to the project. If deterministic validation cannot be performed, explicitly disclose the limitation and never claim it passed. Planning validation does not prove implementation correctness.

Resolve material issues before presenting the complete task plan for explicit final approval. If planning exposes a missing requirement, return to that branch and obtain approval for the affected baseline changes before continuing. Do not smuggle new requirements into tasks.

Ask whether the user approves the identified plan and authorizes creation of `TASKS.md`. Wait. After approval, generate the document from the reviewed plan, including the coverage mapping. Apply the same path, overwrite, and faithful-rendering rules as for `PRD.md`.

## 7. Handle changes and finish

When an approved requirement changes, identify affected requirements, dependent decisions, tasks, and criteria. Preserve unaffected approvals and IDs. Resolve new ambiguity and conflicts. Present the necessary changes for explicit approval before updating approved documents. Document-update authority must cover any replacement of existing files. A request to consider a change is not approval to finalize it.

Before declaring completion, verify both files exist and match their approved content when tools permit. Confirm that customer need and value are understood, all applicable areas were evaluated, blocking ambiguities are resolved, requirements are consistent, risks are addressed or explicitly accepted, criteria are verifiable, tasks cover requirements, and dependency order is valid. Verify explicit requirements and task-plan approvals. After writing, read back the final documents and verify faithful preservation of their approved drafts, including requirement meaning and acceptance coverage. Repeat the mandatory programmatic checks against the actual final TASKS.md whenever execution tools are available; a check of an earlier in-memory draft is insufficient. If a final check fails, correct a rendering error to match the approved draft, or disclose a defect in the approved plan and obtain the required approval for its correction before replacing it. Do not silently change approved requirements or substantive task content, or claim successful validation without supporting results. Disclose any unavailable deterministic check.

Report what was verified, any limitations, and the next valid step. If a condition is unmet, report an incomplete or paused state with the exact missing input. Distinguish the next logical step from an authorized action. After both approved documents are delivered, stop. Project implementation requires a separate instruction outside Deckard.

## Methodology provenance

Use established ideas selectively. The ten coverage areas above come from this skill's requested framework; do not attribute them to IIBA or claim a new standard.

- [Matt Pocock's Grilling](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md): prerequisite-aware decisions and recomputation after answers. Deckard asks one question at a time, uses materiality to stop, and does not require subagents.
- [IIBA BACCM](https://www.iiba.org/professional-development/knowledge-centre/articles/needs-and-solutions/): related needs, value, stakeholders, context, change, and solutions.
- [Amazon Working Backwards](https://www.aboutamazon.com/news/workplace/an-insider-look-at-amazons-culture-and-processes): customer experience and value before implementation. Do not require a PR/FAQ artifact.
- [Design Docs at Google, by Malte Ubl](https://www.industrialempathy.com/posts/design-docs-at-google/): context, goals, exclusions, and meaningful trade-offs. Do not require a software design document for every domain.
- [GitHub Spec Kit](https://github.com/github/spec-kit): specification before planning, clarification, and traceable tasks. Do not require its tooling.
- [OpenAI ExecPlans](https://developers.openai.com/cookbook/articles/codex_exec_plans): observable outcomes and evidence of acceptance. Do not import its implementation or commit workflow.

These instructions use original wording and conceptual synthesis. No third-party templates, code, or substantial text are incorporated. Grilling and Spec Kit publish MIT licenses. Treat the other references as copyrighted explanatory sources; no open reuse license is asserted. This skill uses controlled technical writing principles; it does not claim formal ASD-STE100 compliance.
