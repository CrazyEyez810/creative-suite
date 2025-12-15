---
name: 'step-09-revise'
description: 'Incorporate feedback and polish'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-greenfield'
thisStepFile: '{workflow_path}/steps/step-09-revise.md'
nextStepFile: '{workflow_path}/steps/step-10-critique.md'

dialogPassFile: '{manuscripts_folder}/{project_name}/dialog-pass.md'
betaNotesFile: '{manuscripts_folder}/{project_name}/beta-notes.md'
polishedManuscriptFile: '{manuscripts_folder}/{project_name}/polished-manuscript.md'
editorAgent: '{project-root}/.bmad/cw/agents/editor.md'
---

# Step 9: Revision & Polish

## STEP GOAL:

Incorporate beta feedback and polish to publication quality.

## Sequence of Instructions

### 1. Review and Introduce

Read {dialogPassFile} and {betaNotesFile}. Invoke editor agent.

Display: "**Phase 4: REVISION - Step 2 of 2: Incorporate Feedback & Polish**"

### 2. Revision Planning

Present priorities from beta notes. Ask:

"How to proceed?
1. Address all feedback
2. Choose specific items
3. Get recommendations

Choice [1/2/3]:"

### 3. Execute Revision

1. Critical revisions
2. Pacing improvements
3. Clarity enhancements
4. Prose polish
5. Proofread
6. Format check

### 4. Generate Polished Manuscript

Save to {polishedManuscriptFile}:

```markdown
---
title: "{project_name}"
author: "{user_name}"
type: polished-manuscript
workflow: novel-greenfield
stepsCompleted: [... 'step-09-revise']
word_count: [calculated]
---

# {project_name}

[Polished manuscript]
```

### 5. Menu

Display: "**Phase 4 Complete!** Manuscript polished.

**Select:** [V] View [C] Continue to Critique"

- IF C: Load, read, execute {nextStepFile}
