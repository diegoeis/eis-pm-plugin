---
description: This workflow guides the user with questions to create or modify specifications such as a Functional Requirements Document (FRD) using `skills/eis-product-management/commands/spec.frd` command
argument-hint: <create or update a PRD>
---
# Create or Modify a FRD

Read `CLAUDE.md` and `memory/` in the working directory. If don't exist, suggest `/eis-pm-plugin:pm.memory` first.

**Template**: `${CLAUDE_PLUGIN_ROOT}/skills/eis-product-management/templates/product-spec/template-prod-frd.md`

See the skill `eis-product-management` and trigger the skill command `${CLAUDE_PLUGIN_ROOT}/skills/eis-product-management/commands/spec.frd.md`

When invoked follow:
1. **Read memory context FIRST** (if exists):
    - Check for `pm-memory/` in working directory
    - If found, read it to understand: names, file patterns, etc
    - If NOT found, suggest running `/eis-pm-plugin:memory` first to create it
2. Read the template file above to understand EXACT format
3. Read `${CLAUDE_PLUGIN_ROOT}/skills/eis-product-management/SKILL.md` for general rules  
4. Read `${CLAUDE_PLUGIN_ROOT}/skills/eis-product-management/commands/spec.frd.md` for specific instructions
5. Generate output matching template structure EXACTLY

