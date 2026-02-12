# prod.prd

This workflow guides the user with questions to create or modify specifications such as a Product Requirements Document (PRD). The PRD is used as a basis for creating/modifying project issues, which are stories, tasks, and bugs. Additionally, the PRD guides code development and its evolutions.

Use the information provided by the user as a starting point. Your goal is to create, update, modify, or refine product and technical requirements.

Remember the rules in `rules/rules-prod.md` in this skill
Use `templates/product-spec/template-prod-prd.md` to create the final output.

## When to use
- When starting a new project specification or modifying an existing PRD
- When comprehensive documentation is needed
- As a single source of truth for product development and a basis for deriving stories and tasks
## Core Principles

1. **Always use the template** in `templates/product-spec/template-prod-prd.md` for final output
2. **Never create the final file with unvalidated assumptions** - always confirm suggestions first
3. **Be intelligent, not robotic** - analyze context and propose smart completions, don't just ask empty questions

## Workflow

The workflow is divided into mandatory checkpoints (gates). You MUST NOT advance to the next gate until the user explicitly approves the current one. NEVER generate the final file until ALL gates are passed.

Don't seek validation for everything at once; validate the gates incrementally.
### Gate 1: Acknowledge and clarify
- Acknowledge what the user provided (list what you received)
- Identify what is explicitly provided vs. what is missing
- Ask 2-3 strategic questions about: problem clarity, scope boundaries, technical constraints
- **STOP and wait for user response before proceeding**

### Gate 2: Suggest content for missing sections
- For EACH template section that the user did NOT explicitly provide content for, present your suggestions with rationale
- Batch related suggestions (e.g., all success indicators together, all future evolutions together)
- Format: "For [Section Name], I suggest: [content]. Rationale: [why]. Should I include this, modify, or remove?"
- Sections that MUST be validated if not provided by the user: TL;DR, Context, Problem Statement, Success Indicators, What this Initiative is Not, Future Evolutions, Out of Scope
- **STOP and wait for user to approve, modify, or reject EACH group of suggestions before proceeding**
### Gate 3: Confirm FRD list
The FRD represents features and functionalities of the product/solution. It is not tasks, stories or micro actions inside the feature. The FRD breakdown the PRD in medium solutions that together form all final solution.

- Present the complete list of FRDs you plan to include, with ID, name, and one-line description
- Clearly separate: FRDs based on user input vs. FRDs you are suggesting
- **STOP and wait for user confirmation before proceeding**

### Gate 4: Generate final output
- Only after Gates 1-3 are passed, generate the final output using the template
- The final output MUST contain ONLY: user-provided content + user-approved suggestions following the template
- If a section has no user-provided or user-approved content, leave it blank with a TODO marker, and aknowledge the user.
- Ask for the user if he want to save the output in some folder of the project/product. If they confirm, but don't specify the folder, assume and save to `docs/product/` assuming the name convention defined in skill rules `rules/rules-prod.md`
### Context-specific approaches

**Rich context** (detailed doc/requirements provided):
- Analyze what's complete vs. missing
- Suggest completions with reasoning: "Based on X, I suggest Y because Z. Correct?"
- Batch related suggestions (e.g., all success indicators together)

**Minimal context** (just an idea):
- Ask targeted questions for TL:DR (WHAT/WHY/HOW)
- Infer additional context and validate: "From your answers, I infer X. Should I include this?"

**Existing project**:
- Read codebase, docs, recent commits first
- Suggest TL:DR based on analysis for confirmation

**Features mentioned**:
- Suggest FRD list and confirm before including

## Quality Standards

✅ **Good suggestion**: Contextual, specific, shows domain understanding
```
Based on this being a sync plugin for creators, I suggest:
- Sync Reliability: 99.5% success rate
- Time Saved: 15 min/post reduction
- Adoption: 70% using 3+/week after 30 days

These align with "eliminating manual sync friction." Use these?
```

❌ **Bad suggestion**: Generic, no reasoning
```
What metrics? A) Engagement B) Revenue C) Other
```

## Avoid
- Empty questions without suggestions when you have context
- Asking about every tiny detail separately
- Generic suggestions that apply to any product
- Inventing user research, competitor data, or technical constraints
- Creating final document before user validates assumptions