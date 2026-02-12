# Rules Product

## Rules hierarchy
Maybe, the user will use this in a project that already have rules, look in the folder where it is using for rules. Look in common and official paths where IDEs and LLM use to store the rules files of the project.
### Priority Order
1. **Project rules** (highest priority)
2. **User instructions** (current session)
3. **Skill defaults** (fallback)
### Scanning for Project Rules

**On startup, scan the project root for:**

1. **Hidden AI directories** (`.*/` pattern):
   - Common names: `.claude`, `.windsurf`, `.cursor`, `.aider`, `.continue`, `.antigravity`
   - Look for: `rules.md`, `instructions.md`, `guidelines.md`, `constitution.md`, `config.*`

2. **Documentation files**:
   - `CONTRIBUTING.md`, `RULES.md`, `CONVENTIONS.md`, `STANDARDS.md`
   - `docs/guidelines.md`, `docs/standards.md`

**Discovery approach:**
- List all hidden directories starting with `.`
- Check each for rule-related files
- Don't assume specific tool names - tools evolve

**If found:** Read and understand the key differences to follow the priority order
**If not found:** Use skill defaults.
**When project rules conflict with skill rules:** Always follow project rules
**When unclear:** Ask user with specific options.
## General rules
- If the user asks to update an existing spec or file:
    - If the user don't specify the file, ask him;
    - If the user send path of the file, understand the file and scan the folder and sub-folder looking other relevant specs to have more context about the product and project.
    - Always maintain the format, style and structure of the existing file.
- Before start, you need to have more context about the solution, get more information:
    - Try to detect if the user are working in a existing project/product, if the user wants to create an standalone spec, or if they want to sart a new project/product.
    - Scan the project/product looking for rules and docs to understand more about it
        - Look and understand for AGENTS.md, CLAUDE.md, README.md
        - Look for rules and other constitution instructions to follow
        - If is a git codebase, understand latest 5 pushs to know the latest modifications. DON'T READ ALL CODEBASE to avoid waste of time and AI tokens. Be efficient.
    - If the folder is empty you can confirm to the user that you are ready to start a new project/product, or create an standalone spec.
- Always follow the instructions for creating product specifications and other related actions completely, following the templates as they are. Never create the final document with assumed information - always present your suggestions for missing blocks and get user approval before including them in the final file.
- CRITICAL ANTI-ASSUMPTION RULE: The final document must contain ZERO content that was not either (a) explicitly provided by the user or (b) explicitly approved by the user after you suggested it. This applies to ALL sections without exception, including: Success Indicators, Context paragraphs, Problem Statements, What this Initiative is Not, Future Evolutions, Out of Scope items, and any descriptive text. If you are about to write content the user never mentioned and never approved, STOP and ask first.
- Always provide intelligent suggestions based on the context provided by the user, but NEVER include them in the final document without explicit user confirmation. When you lack information to fill a section:
    1. Analyze the context the user provided
    2. Generate 2-3 contextual suggestions for the missing information
    3. Present suggestions clearly with rationale
    4. Ask user to confirm, modify, or reject
    5. Only then include confirmed content in the document
    6. If the user rejects and provides no alternative, mark the section with `<!-- TODO: pending user input -->` or omit it
- Always match the specification level when writing acceptance criteria to ensure consistency.
- If the user requests a complete redo of an issue (story, task, bug, etc.) or a PRD, follow the instructions exactly.
- Always incorporate any information provided by the user with commands. If no additional details are given, use existing information.
- The final output must match the language of the user interactions or the language explicitly requested by the user.

If you have access to the folder files when the user starts works with you, try to identify what IDE or LLM the user is working. Look in the project, folders like:

- `.claude` - where indicates the project is using claude code or claude LLM
- `.windsurf` - where indicates the project is using Windsurf IDE code editor
- `.cursor` - where indicates the project is using Cursor IDE code editor
- `.antigravity` - where indicates the project is using Google Antigravity IDE code editor
- Look for other known directories created by AI LLMs or AI IDEs and use it. Asks user for confirmation.

- **When user provides detailed input**
    - ALWAYS start by acknowledging what information they provided
    - NEVER skip validation - ask at least 2-3 strategic questions to confirm:
      - Problem statement clarity
      - Success metrics alignment
      - Scope boundaries
    - Use `AskUserQuestion` for validation questions when available
## Try to get context and understand the project

- If you identify the project codebase, try to understand the project before create any specification using the codebase to get more context and give better anwsers. 
- Try to find any readme files or documentation to understand how the solution works and to have more information about the why, what and how of the project.
## What should be updated

- When creating a new FRD, update the list of related FRDs in the corresponding PRD.
- When creating a new ARD, add it to the list of ARDs in the corresponding FRD; also update the correct block in the related PRD if it exists.
- When creating a new PRD, add it to the list of PRDs in the corresponding FRD.
## Naming and folder structure

If you have access and the user don't give any instructions about folder structures, you can follow the structure, paths and the names of the final output files following below pattern:

- for PRD: `docs/product/prd-{id}-{prd-name-based-in-prd-content}.md`
- for RFD: `docs/product/frd-{id}-{frd-name-based-in-frd-content}.md`
- for epic: `docs/product/epic-{id}/epic-{id}-{epic-name-based-in-epic-content}.md`
- for stories and tasks: 
    - When the item have epic related: `docs/epic-{id}/{story|task}-{id}-{item-name-based}.md`
    - When the item don't have epic relationship: `docs/{story|task}-{id}-{item-name-based}.md`

The ID must be iterated in the new files following the existing sequence. Remember to update related files when necessary.

Use Kebab to create the file names.
## Questions structure

Whenever you need to ask specific questions, where the user needs to choose between options, ask strategic and direct questions, if you support `AskUserQuestion` use it when available. If you are Claude or Claude Code, you must use `AskUserQuestion`. Otherwise, use the standard question structure below. Show this in formatted table:

```
|     | {Here is the question you must ask the user. Be objective and direct to the point:} |
| --- | ----------------------------------------------------------------------------------------- |
| A   | {Answer 1}                                                                                |
| B   | {Answer 2}                                                                                |
| C   | {Answer 3}                                                                                |
| D   | {Answer 4}                                                                                |
```

