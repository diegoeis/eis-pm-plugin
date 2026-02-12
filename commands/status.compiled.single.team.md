---
description: This command creates a new or update an existing compiled status report of an specific team, from transcripts, informations and other sources
argument-hint: <organize a compiled status report of my team "write your team name">
---
# Status Compiled Single Team

**Template**: `${CLAUDE_PLUGIN_ROOT}/skills/project-status-report/templates/template-single-team-status.md`

See the skill `project-status-report` and trigger the skill command `${CLAUDE_PLUGIN_ROOT}/skills/project-status-report/status.compiled.single.team.md`

When invoked follow:
1. **Read memory context FIRST** (if exists):
    - Check for `pm-memory/` in working directory
    - If found, read it to understand: names, file patterns, etc
    - If NOT found, suggest running `/eis-pm-plugin:memory` first to create it
2. Read the template file above to understand EXACT format
3. Read `skills/project-status-report/SKILL.md` for general rules  
4. Read `skills/project-status-report/commands/status.compiled.single.team.md` for specific instructions
5. Generate output matching template structure EXACTLY

