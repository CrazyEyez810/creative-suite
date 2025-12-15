---
name: 'step-09-draft'
description: 'Snowflake Step 9: Draft manuscript'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-snowflake'
thisStepFile: '{workflow_path}/steps/step-09-draft.md'
nextStepFile: '{workflow_path}/steps/step-10-polish.md'

outlineFile: '{outlines_folder}/{project_name}/snowflake-outline.md'
charactersFile: '{characters_folder}/{project_name}/characters.md'
draftManuscriptFile: '{manuscripts_folder}/{project_name}/draft-manuscript.md'
editorAgent: '{project-root}/.bmad/cw/agents/editor.md'
---

# Step 9: Draft Manuscript (Snowflake Step 9)

## STEP GOAL:

Draft complete manuscript following the detailed Snowflake outline.

## Sequence of Instructions

### 1. Review and Introduce

Read {outlineFile} and {charactersFile}. Invoke editor agent.

Display: "**Snowflake Step 9: Draft the Manuscript**

With your detailed Snowflake outline, write the first draft!

Target: {default_word_count} words"

### 2. Drafting Mode

"How to draft?
1. Sequential (all chapters)
2. Chapter by Chapter (review between)
3. Selective

Choice [1/2/3]:"

### 3. Execute Drafting

- Follow Snowflake outline precisely
- Reference character profiles for voice
- Expand each scene into full prose
- Maintain consistency
- Target word count

### 4. Save Draft

Save to {draftManuscriptFile}:

```markdown
---
title: "{project_name}"
type: draft-manuscript
workflow: novel-snowflake
stepsCompleted: [... 'step-09-draft']
word_count: [calculated]
---

# {project_name}

[Complete draft manuscript]
```

### 5. Menu

Display: "**Draft complete!** Word count: [X]

**Select:** [R] Revise [C] Continue to Polish"

- IF C: Load, read, execute {nextStepFile}
