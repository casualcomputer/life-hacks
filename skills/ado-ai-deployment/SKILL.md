---
name: ado-ai-deployment
description: Draft or revise concise Azure DevOps (ADO) work items and project manager updates from AI deployment notes. Use for model serving, inference endpoints, IDE integration, offline or on-prem deployments, validation, rollout, and release readiness. Covers Azure Boards tasks even when the deployment runs outside Azure.
---

# AI Deployment Work Items and Updates

Use the user's notes and any supplied work item or project template. Return the requested format. If the user gives deployment notes and asks for an ADO task, default to a paste-ready Task.

## Azure DevOps task

- **Title** — Start with a verb. Name the deliverable and environment when it matters.
- **Description** — Use one to three sentences for the outcome, scope, and reason the work matters. Name the model, service, client, or environment when it affects delivery.
- **Done when** — Give one to three observable checks. Match the scope of the task. Use the project's acceptance criteria field when provided. Use the team's terminology and template where available.
- **Dependency** — Add one line when a known approval, handoff, or prerequisite affects progress. State what it prevents.

Default to one task. Split work when deliverables can be assigned, verified, or scheduled independently. Keep implementation steps, commands, logs, and tuning details in linked technical material when supplied. Retain a technical constraint when it changes scope or the definition of done.

## Project manager update

Write two to four sentences or short bullets. Lead with confirmed progress and its effect on delivery. State the next milestone or verification step. Include a blocker, decision needed, or schedule impact only when known and relevant. Use dates and owners from the notes. For an existing task comment, focus on what changed since the last update.

## Accuracy and scope

Distinguish a targeted fix from broader release readiness. Preserve what was tested, where it was tested, and which relevant checks are pending. Keep proposed work in future tense. Omit unsupported owners, dates, estimates, metrics, approvals, and completion claims. Draft by default. Create or update an Azure DevOps item only when the user explicitly asks to write to the board and the target is available.

## Example

Input — A streamed tool-call error was fixed for the IDE client. Requests near the context limit still fail. Multi-user validation is pending.

**Title**  
Verify inference requests near the context limit

**Description**  
Investigate the remaining failures near the context limit so IDE users can work with larger prompts reliably.

**Done when**

- A request within the supported limit completes end to end in the IDE.
- A request beyond the limit returns a clear error in the IDE.

**PM update**  
The streamed tool-call error in the IDE has been fixed. Requests near the context limit still fail, and multi-user validation is pending. Next, verify the context-limit behavior in the IDE.
