---
name: 'step-10-polish'
description: 'Snowflake Step 10: Polish and revise'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-snowflake'
thisStepFile: '{workflow_path}/steps/step-10-polish.md'
nextStepFile: '{workflow_path}/steps/step-11-critique.md'

draftManuscriptFile: '{manuscripts_folder}/{project_name}/draft-manuscript.md'
betaNotesFile: '{manuscripts_folder}/{project_name}/beta-notes.md'
finalManuscriptFile: '{manuscripts_folder}/{project_name}/final-manuscript.md'
betaReaderAgent: '{project-root}/.bmad/cw/agents/beta-reader.md'
editorAgent: '{project-root}/.bmad/cw/agents/editor.md'
---

# Step 10: Polish & Revise (Snowflake Step 10)

## STEP GOAL:

Beta read, incorporate feedback, and polish to final manuscript.

## Sequence of Instructions

### 1. Beta Read

Read {draftManuscriptFile}. Invoke beta-reader agent.

Provide comprehensive feedback on:
- Pacing, character, plot coherence
- Emotional impact
- Weak spots

Save to {betaNotesFile}.

### 2. Revision

Invoke editor agent.

"How to proceed with feedback?
1. Address all
2. Choose specific items
3. Get recommendations

Choice [1/2/3]:"

### 3. Polish

- Incorporate feedback
- Line edit
- Proofread
- Final polish

### 4. Save Final Manuscript

Save to {finalManuscriptFile}:

```markdown
---
title: "{project_name}"
author: "{user_name}"
type: final-manuscript
workflow: novel-snowflake
stepsCompleted: [... 'step-10-polish']
word_count: [calculated]
---

# {project_name}

[Final polished manuscript]
```

### 5. Menu

Display: "**Final manuscript complete!**

**Select:** [V] View [C] Continue to Critique"

- IF C: Load, read, execute {nextStepFile}
