---
id: ado-workflow
name: Azure DevOps Workflow
version: 1.0.0
description: >-
  Development workflow integrating Azure DevOps work items with Git commits and
  state management.
category: workflow
language: en
dependencies:
  - git-cli
requires:
  mcp:
    - azure-devops
  cli:
    - git
  env:
    - AZURE_DEVOPS_PAT
tags:
  - azure-devops
  - work-items
  - workflow
  - state-management
---
# ADO Workflow Skill

Reusable skill that integrates Azure DevOps work items with local Git operations. Manages work item states, links commits to tasks, and keeps ADO in sync with development progress. Uses MCP tools as primary interface with CLI fallback.

## Setup

1. Verify MCP server "azure-devops" is available (check `mcp__azure-devops__*` tools)
2. If MCP is NOT available: fall back to `az` CLI commands for all operations
3. Verify `git` is installed and repository is initialized
4. **NEVER** print or display the value of `AZURE_DEVOPS_PAT`

## Rules

1. ALWAYS reference ADO work item IDs in commit messages (e.g., `feat: implement login #123`)
2. NEVER update work item state without verifying current state first
3. NEVER print or display PAT/token values
4. Make atomic commits — one logical change per commit
5. Use Conventional Commits format (`feat:`, `fix:`, `docs:`, `refactor:`, `chore:`, etc.)
6. Keep ADO work item state in sync with actual progress
7. ALWAYS confirm with the user before changing work item states
8. Organization, project, area paths, and states are project-specific — do not hardcode them
9. Work item states may use custom/localized names — always verify before updating
10. When creating Tasks: do NOT assign, ALWAYS ask Area Path, activity requires user selection

## Operations

### list

List work items assigned to the current user.

**MCP:** `mcp__azure-devops__wit_my_work_items` with `project: {project}`, `type: "assignedtome"`, `includeCompleted: false`

**Fallback:**
```bash
AZURE_DEVOPS_EXT_PAT=$AZURE_DEVOPS_PAT az boards query \
  --wiql "SELECT [System.Id], [System.Title], [System.State], [System.WorkItemType] FROM WorkItems WHERE [System.AssignedTo] = @Me AND [System.State] <> 'Closed'" \
  --project {project} --organization {organization} --output table
```

**Output:** Display ID, Title, State, Assigned To, Work Item Type as formatted table.

### show

Show full details of a work item by ID.

**Params:** `id` (required)

**MCP:** `mcp__azure-devops__wit_get_work_item` with `id: {id}`, `project: {project}`, `expand: "relations"`

**Fallback:**
```bash
AZURE_DEVOPS_EXT_PAT=$AZURE_DEVOPS_PAT az boards work-item show --id {id} --organization {organization} --output json
```

**Output:** Parse and display id, type, title, state, description, acceptance criteria, assignedTo, iterationPath, areaPath, priority, storyPoints, relations.

### start

Start working on a task — set state to active and begin implementation.

**Params:** `id` (required)

**Process:**
1. Fetch work item details using "show" operation
2. Display title, description, and acceptance criteria to user
3. Update state to the active state in ADO
4. Create implementation plan based on requirements
5. Ask user for confirmation before proceeding

**MCP:** `mcp__azure-devops__wit_update_work_item` with `id: {id}`, `updates: [{"path": "/fields/System.State", "value": "{active_state}"}]`

**Fallback:**
```bash
AZURE_DEVOPS_EXT_PAT=$AZURE_DEVOPS_PAT az boards work-item update --id {id} --state "{active_state}" --organization {organization} --output json
```

**Output:** Confirm state change. Show implementation plan. Wait for user approval.

### complete

Complete a task — verify criteria, final commit, set state to closed.

**Params:** `id` (required)

**Process:**
1. Fetch work item details — verify acceptance criteria are met
2. Run final tests if applicable
3. Make final commit referencing work item ID
4. Update state to "Closed" in ADO
5. Add completion comment with commit SHA

**MCP:** `mcp__azure-devops__wit_update_work_item` with `id: {id}`, `updates: [{"path": "/fields/System.State", "value": "Closed"}]`

**Fallback:**
```bash
AZURE_DEVOPS_EXT_PAT=$AZURE_DEVOPS_PAT az boards work-item update --id {id} --state "Closed" --organization {organization} --output json
```

**Output:** Confirm completion. Show final commit SHA, updated state, summary.

### commit

Make an incremental commit linked to a work item.

**Params:** `message` (optional), `work-item-id` (optional)

**Process:**
1. Delegate to git-cli skill `/git-commit`
2. Append work item reference to commit message (e.g., `#123`)

**Output:** Commit hash, message, files changed. Tip: use `/git-push` to push.

**Notes:** This operation delegates to the git-cli skill for actual Git operations.

### create

Create a new work item in ADO.

**Params:** `type` (required), `title` (required), `description` (optional), `area-path` (optional — ALWAYS ask user), `activity` (optional — present types to user)

**MCP:** `mcp__azure-devops__wit_create_work_item` with `project: {project}`, `type: "{type}"`, `title: "{title}"`, `additionalFields: {"System.Description": "{description}", "System.AreaPath": "{area-path}", "Microsoft.VSTS.Common.Activity": "{activity}", "Microsoft.VSTS.Scheduling.OriginalEstimate": 0, "Microsoft.VSTS.Scheduling.RemainingWork": 0, "Microsoft.VSTS.Scheduling.CompletedWork": 0}`

**Fallback:**
```bash
AZURE_DEVOPS_EXT_PAT=$AZURE_DEVOPS_PAT az boards work-item create \
  --type "{type}" --title "{title}" --project {project} \
  --organization {organization} --area "{area-path}" \
  --fields "Microsoft.VSTS.Common.Activity={activity}" \
  --output json
```

**Output:** Parse response: extract id, title, state, url.

**Notes:**
- Omit additionalFields entries for params not provided
- Do NOT assign unless explicitly requested
- ALWAYS ask user for Area Path before executing

## Error Handling

| Error | Cause | Resolution |
|-------|-------|------------|
| MCP server not available | Not configured or not running | Check `.mcp.json`, verify PAT in `.env`, restart AI tool |
| 401 / 403 | Invalid or expired PAT | Check PAT scopes: Work Items (Read, Write, Manage), Project (Read) |
| Work item type not found | Process template mismatch | Agile = "User Story", Scrum = "Product Backlog Item" |
| State transition not allowed | Invalid state change | Verify allowed transitions for the work item type |
| MCP tool call fails | Various | Fall back to `az` CLI equivalent command |
