---
name: 'step-07-dialog'
description: 'Workshop dialogue with dialog-specialist agent'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-greenfield'
thisStepFile: '{workflow_path}/steps/step-07-dialog.md'
nextStepFile: '{workflow_path}/steps/step-08-beta.md'

draftManuscriptFile: '{manuscripts_folder}/{project_name}/draft-manuscript.md'
dialogPassFile: '{manuscripts_folder}/{project_name}/dialog-pass.md'
dialogSpecialistAgent: '{project-root}/.bmad/cw/agents/dialog-specialist.md'
---

# Step 7: Dialogue Workshop

## STEP GOAL:

Polish all dialogue for character voice, subtext, natural flow, and story purpose.

## Sequence of Instructions

### 1. Review and Introduce

Read {draftManuscriptFile}. Invoke dialog-specialist agent.

Display: "**Phase 3: DRAFTING - Step 2 of 2: Dialogue Workshop**"

### 2. Dialogue Workshop

Apply:
1. Distinct character voices
2. Add subtext
3. Tighten exchanges
4. Improve tags/beats
5. Natural speech flow
6. Story service check

### 3. Generate Dialog Pass

Save to {dialogPassFile}:

```markdown
---
title: "{project_name}"
type: dialog-pass
workflow: novel-greenfield
stepsCompleted: [... 'step-07-dialog']
word_count: [calculated]
---

# {project_name}

[Dialogue-polished manuscript]
```

### 4. Menu

Display: "**Phase 3 Complete!** Dialogue polished.

**Select:** [R] Revise [C] Continue to Beta Read"

- IF C: Load, read, execute {nextStepFile}
