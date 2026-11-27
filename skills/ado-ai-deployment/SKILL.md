---
name: ado-ai-deployment
description: Draft or revise concise Azure DevOps (ADO) work items and project manager updates from AI deployment notes. Use for model serving, inference endpoints, IDE integration, offline or on-prem deployments, validation, rollout, and release readiness. Covers Azure Boards tasks even when the deployment runs outside Azure.
---

# AI Deployment Work Items and Updates

Use the user's notes and any supplied work item or project template. Return the requested format. If the user gives deployment notes and asks for an ADO task, default to a paste-ready Task.

## Azure DevOps task

- **Title** — Start with a verb and name the deliverable. Include the environment when it affects scope.
- **Description** — In one or two plain-language sentences, state what the task will deliver and why it matters when useful. Keep this field limited to the task scope. Put completed work, remaining work, estimates, and target dates in a separate update when requested. Leave out all progress and timing information even when the user's notes include it.
- Include a separate acceptance criteria field only when requested or required by the project template. Use one to three observable checks.

Default to one task. Split work when deliverables can be assigned, verified, or scheduled independently. Keep the Description focused on what affects delivery. Link to supplied technical material for commands, logs, and configuration details. Include a technical constraint in the Description only when it defines the scope.

## Progress update for the project manager

When asked for a progress update or work item comment, write a short, paste-ready update separate from the Azure DevOps Description. Use one brief bullet per applicable label, in this order.

- **Activities** — Summarize the work performed during the reporting period.
- **Completed** — State the result delivered or verified. Use Activities and Completed together when each adds useful information. If they would repeat the same fact, keep Completed.
- **Remaining** — State what is still open or needs verification.
- **Blockers** — Include only known blockers. State what is needed and what it prevents. Mention a decision or schedule impact when relevant.
- **Next steps** — State the immediate action and include the estimated effort or target date when supplied. Label estimates and retain conditions that affect timing.

Use confirmed facts from the notes. Omit labels with no useful information. For an existing task comment, focus on changes since the last update.

## Accuracy and scope

Distinguish a targeted fix from broader release readiness. Preserve what was tested, where it was tested, and which relevant checks are pending. Keep proposed work in future tense. Omit unsupported owners, dates, estimates, metrics, approvals, and completion claims. Draft by default. Create or update an Azure DevOps item only when the user explicitly asks to write to the board and the target is available.

## Example

Input — The IDE tool-call error is fixed. Large requests still fail near the supported limit. Fixing and retesting is estimated to take one working day.

**Title**  
Fix failures on large IDE requests

**Description**  
Resolve failures on large IDE requests so developers can use the full supported input limit.

**Progress update**

- **Completed** — Fixed the IDE tool-call error.
- **Remaining** — Large IDE requests still fail near the supported limit.
- **Next steps** — Fix the issue and retest in the IDE. Estimated effort is one working day.
