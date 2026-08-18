---
name: dev-scope-analyzer
description: Quickly analyze the development scope of new or incremental software requirements from user descriptions, PRDs, prototypes, screenshots, existing documentation, and current code. Use when the user asks what needs to be built or changed, which projects, pages, components, APIs, permissions, data, or external systems are affected, what remains unchanged or out of scope, or what dependencies, risks, implementation order, and acceptance points exist. Default to a direct scope report instead of a lengthy question-by-question interview. When high-impact ambiguity remains, suggest the optional layered-ai-interview workflow only if that skill is currently available and only after providing the useful scope analysis already supported by evidence.
---

# Development Scope Analysis

## Goal

Turn a new or incremental requirement into a concise, evidence-backed development scope. Answer what needs to change, where it changes, what it depends on, and what remains uncertain without defaulting to an interview.

Do not edit code or documents unless the user separately asks for implementation.

## Choose the analysis mode

- Use **incremental mode** when existing behavior, code, documents, or an earlier version can be compared with a new PRD, prototype, screenshot, or request.
- Use **new-requirement mode** when no prior implementation exists. Decompose the requested capability, identify likely ownership and dependencies, and clearly mark assumptions.
- Use **quick mode** when the user only wants a fast understanding. Inspect the minimum sufficient evidence and keep the report compact.
- Use **detailed mode** when the user asks for files, APIs, implementation boundaries, estimates, risks, or acceptance coverage.

## Analyze directly

1. Restate the requested outcome and the explicitly stated scope.
2. Inspect only the relevant materials. Prefer current code and the latest user-approved requirement source.
3. Identify the current behavior before describing a change. For incremental work, compare old and new sources explicitly.
4. Classify each requirement as new, changed, unchanged, removed only when explicit or proven, out of scope, or unresolved.
5. Map the likely impact across projects, applications, pages, components, routes, state, APIs, backend services, data fields, permissions, approval flows, configuration, deployment, hardware, and third-party systems as applicable.
6. Separate work owned by the current project from external dependencies. Record an out-of-scope system when the in-scope work still depends on it.
7. Separate uncertainties into:
   - **blocking**: implementation cannot safely proceed
   - **high-impact decision**: the answer materially changes behavior, architecture, compatibility, cost, or acceptance
   - **non-blocking**: a recommended default can be used
8. Recommend an implementation order and the smallest meaningful acceptance coverage.
9. Assign a complexity level: simple, medium, or complex.
10. Deliver the report immediately. Do not withhold useful findings while waiting for answers.

## Compare requirement sources safely

Use this evidence priority when sources conflict:

1. The user's latest explicit decision
2. The latest approved PRD or acceptance criteria
3. The target prototype or annotated screenshot
4. Current code and runtime behavior
5. Existing module documents
6. Older requirements and historical artifacts

Report conflicts instead of silently choosing a side.

Follow these rules:

- Do not treat a feature omitted from a simplified prototype as deleted.
- Do not invent backend fields, enum values, permissions, or approval behavior from UI appearance.
- Do not call a frontend request definition proof of backend implementation.
- Say which materials and projects were actually checked. Do not claim a whole-workspace audit after a targeted search.
- Mark file and API locations as likely when they have not been verified in current source.

## Keep simple requests fast

For a clear, low-risk requirement, give the answer without asking questions first. Use reasonable, labeled assumptions for implementation details that do not change the product outcome.

Do not trigger an interview merely because information is incomplete. Suggest deeper clarification only when unresolved choices have high impact, such as:

- unclear product goal or user role
- conflicting PRD, prototype, code, or acceptance behavior
- multiple materially different product or technical directions
- undefined ownership across projects or application surfaces
- data-model, API-contract, compatibility, permission, approval, billing, or production-data decisions
- missing acceptance criteria that would change most of the implementation

## Optional layered interview handoff

Keep this skill independent from `layered-ai-interview`.

After completing the current scope report:

1. Check whether `layered-ai-interview` is present in the skills currently available to the session. Do not infer availability only from a filesystem path.
2. If it is unavailable, omit the handoff entirely and leave a concise list of unresolved decisions.
3. If it is available and high-impact ambiguity remains, ask whether the user wants to start a layered interview.
4. Do not invoke the interview without explicit user confirmation.
5. If the user declines, continue with labeled assumptions or leave the blocking items open. Do not repeatedly recommend the interview.
6. If the user originally requested a layered interview, hand off directly rather than asking again.

Use wording similar to:

> The current scope analysis is complete. Several high-impact decisions still affect the data contract and acceptance behavior. `layered-ai-interview` is available. Would you like to start a layered interview to resolve them?

## Output format

Adapt detail to the request. Prefer these sections when useful:

### Scope conclusion

Summarize the required outcome, affected surfaces, and overall complexity.

### Requirement changes

| Requirement | Current state | Required change | Owner/project | Status |
|---|---|---|---|---|

### Development impact

| Project or module | Page/component/API | Required work | Evidence |
|---|---|---|---|

### Dependencies and exclusions

List external systems, backend or hardware dependencies, explicitly excluded work, and unchanged legacy behavior.

### Open decisions

Separate blocking items, high-impact decisions, and non-blocking assumptions. Give a recommended default when safe.

### Implementation and acceptance

Give the recommended sequence, integration needs, compatibility checks, and core acceptance scenarios.

### Complexity and next step

Use:

- **Simple**: scope is clear and implementation can start.
- **Medium**: a few decisions remain but most work is defined.
- **Complex**: multiple high-impact decisions or cross-system conflicts remain.

Only mention the optional layered interview under the availability and confirmation rules above.

## Do not

- Do not turn every scope request into a question-by-question interview.
- Do not ask the user to repeat information already present in supplied materials or code.
- Do not confuse scope analysis with implementation authorization.
- Do not produce fake precision when only a short requirement description is available.
- Do not hide uncertainty or mix evidence with assumptions.
- Do not modify `layered-ai-interview` or require its files, references, or scripts.
