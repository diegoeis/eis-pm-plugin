---
description: This command list all projects in a concise summary and table with status and other informations from existent status report files or informations provided by the user
argument-hint: <list all my projects and your status>
---
# Status List projects

**Template**: `${CLAUDE_PLUGIN_ROOT}/skills/project-status-report/templates/template-projects-list.md`

See the skill `${CLAUDE_PLUGIN_ROOT}/skills/project-status-report` and trigger the skill command `${CLAUDE_PLUGIN_ROOT}/skills/project-status-report/status.list.projects.md`

When invoked follow these steps:

1. **Read memory context FIRST** (if exists):
    - Check for `pm-memory/` in working directory
    - If found, read it to understand: names, file patterns, etc
    - If NOT found, suggest running `/eis-pm-plugin:memory` first to create it
2. **Read the template** to understand EXACT output format:
    - `skills/project-status-report/templates/template-projects-list.md`
3. **Read general rules**:
    - `skills/project-status-report/SKILL.md`
    - `skills/project-status-report/rules/status-report-rules.md`
4. **Read specific instructions**:
    - `skills/project-status-report/commands/status.list.projects.md`
5. **Generate output** matching template structure EXACTLY:
