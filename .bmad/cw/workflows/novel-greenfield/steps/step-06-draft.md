---
name: 'step-06-draft'
description: 'Draft manuscript chapter by chapter'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-greenfield'
thisStepFile: '{workflow_path}/steps/step-06-draft.md'
nextStepFile: '{workflow_path}/steps/step-07-dialog.md'

outlineFile: '{outlines_folder}/{project_name}/story-outline.md'
charactersFile: '{characters_folder}/{project_name}/characters.md'
worldGuideFile: '{worldbuilding_folder}/{project_name}/world-guide.md'
draftManuscriptFile: '{manuscripts_folder}/{project_name}/draft-manuscript.md'
editorAgent: '{project-root}/.bmad/cw/agents/editor.md'
---

# Step 6: Manuscript Drafting

## STEP GOAL:

Draft complete novel following outline, maintaining consistency with characters and world.

## Sequence of Instructions

### 1. Review and Introduce

Read outline, characters, world. Invoke editor agent.

Display: "**Phase 3: DRAFTING - Step 1 of 2: Manuscript Drafting**

Target: {target_word_count} words"

### 2. Drafting Mode

"How to approach drafting?
1. Sequential (all chapters)
2. Chapter by Chapter (review between)
3. Selective (choose specific chapters)

Choice [1/2/3]:"

### 3. Execute Drafting

For each chapter:
- Follow outline structure
- Reference characters for voice
- Reference world for details
- Maintain consistency
- Track word count

### 4. Generate Draft

Save to {draftManuscriptFile}:

```markdown
---
title: "{project_name}"
type: draft-manuscript
workflow: novel-greenfield
stepsCompleted: ['step-01-setup', 'step-02-premise', 'step-03-world', 'step-04-characters', 'step-05-outline', 'step-06-draft']
word_count: [calculated]
---

# {project_name}

[Complete draft manuscript]
```

### 5. Menu

Display: "**Draft complete!** Word count: [X]

**Select:** [A] Advanced Elicitation [P] Party Mode [R] Revise [C] Continue to Dialogue Workshop"

- IF C: Load, read, execute {nextStepFile}

## 🚨 SUCCESS: Complete draft saved. FAILURE: Incomplete or off-outline.
