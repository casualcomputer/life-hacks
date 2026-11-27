---
name: ado-ai-deployment
description: Draft or revise concise Azure DevOps (ADO) work items and project manager updates from AI deployment notes. Use for model serving, inference endpoints, IDE integration, offline or on-prem deployments, validation, rollout, and release readiness. Covers Azure Boards tasks even when the deployment runs outside Azure.
---

# AI Deployment Work Items and Updates

Use the user's notes and any supplied work item or project template. Return the requested format. If the user gives deployment notes and asks for an ADO task, default to a paste-ready Task.

## Azure DevOps task

- **Title** — Start with a verb and name the deliverable. Include the environment when it affects scope.
- **Description** — Write for the IT project manager. Use up to four short lines, one per applicable label.
  - **Scope** — State what needs to be delivered and, if useful, why.
  - **Completed** — State the confirmed result or milestone reached. Use “Not started” only when confirmed and omit this line when progress is unknown.
  - **Remaining** — State the work or verification still needed. Include a dependency or decision here when it affects delivery.
  - **Expected completion** — Give the supplied target date, time remaining, or estimate range. Label an estimate and keep any condition that affects it. Distinguish work effort from elapsed time. Use “Estimate pending” when timing is relevant and unavailable.
- Include a separate acceptance criteria field only when requested or required by the project template. Use one to three observable checks.

Default to one task. Split work when deliverables can be assigned, verified, or scheduled independently. Keep the Description focused on what affects delivery. Link to supplied technical material for commands, logs, and configuration details. Include a technical constraint in the Description when it changes scope, progress, or timing.

## Project manager update

Write two to four sentences or short bullets. Lead with confirmed progress and its effect on delivery. State the next milestone or verification step and include its expected timing when available. Include a blocker, decision needed, or schedule impact only when known and relevant. Use dates and owners from the notes. For an existing task comment, focus on what changed since the last update.

## Accuracy and scope

Distinguish a targeted fix from broader release readiness. Preserve what was tested, where it was tested, and which relevant checks are pending. Keep proposed work in future tense. Omit unsupported owners, dates, estimates, metrics, approvals, and completion claims. Draft by default. Create or update an Azure DevOps item only when the user explicitly asks to write to the board and the target is available.

## Example

Input — The IDE tool-call error is fixed. Large requests still fail near the supported limit. Fixing and retesting is estimated to take one working day.

**Title**  
Fix failures on large IDE requests

**Description**

- **Scope** — Make large IDE requests work reliably within the supported limit.
- **Completed** — Fixed the IDE tool-call error.
- **Remaining** — Fix the near-limit failures and verify that large requests complete in the IDE.
- **Expected completion** — Estimated one working day to fix and retest.

**PM update**  
The IDE tool-call error is fixed. Fixing and retesting the remaining large-request issue is estimated to take one working day.
