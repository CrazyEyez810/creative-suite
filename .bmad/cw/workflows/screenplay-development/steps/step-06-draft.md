---
name: 'step-06-draft'
description: 'Draft screenplay in Fountain format'

workflow_path: '{project-root}/.bmad/cw/workflows/screenplay-development'
thisStepFile: '{workflow_path}/steps/step-06-draft.md'
nextStepFile: '{workflow_path}/steps/step-07-dialog.md'

treatmentFile: '{outlines_folder}/{working_title}/treatment.md'
characterBiosFile: '{characters_folder}/{working_title}/character-bios.md'
draftScriptFile: '{drafts_folder}/{working_title}/draft-script.fountain'
narrativeDesignerAgent: '{project-root}/.bmad/cw/agents/narrative-designer.md'
---

# Step 6: First Draft Screenplay

## STEP GOAL:

Convert treatment into proper screenplay format (Fountain).

## Sequence of Instructions

### 1. Review and Introduce

Read {treatmentFile} and {characterBiosFile}. Invoke narrative-designer agent.

Display: "**Phase 5: First Draft Screenplay**

Converting treatment to screenplay format...

Target: {target_length_pages} pages
Format: Fountain (plain text screenplay)"

### 2. Draft Screenplay

Write in master scene format:
- Proper scene headings (INT./EXT., LOCATION, TIME)
- Action lines (visual, present tense)
- Character names centered
- Dialogue beneath names
- Parentheticals sparingly
- Transitions sparingly

### 3. Save Draft

Save to {draftScriptFile}:

```fountain
Title: {working_title}
Credit: Written by
Author: {user_name}
Draft date: {date}

# ACT ONE

FADE IN:

INT. [LOCATION] - [TIME]

[Action description]

CHARACTER
[Dialogue]

[Continue screenplay...]

FADE OUT.

THE END
```

### 4. Menu

Display: "**First draft complete!**

Page count: ~[X] pages

**Select:** [V] View [C] Continue to Dialogue Polish"

- IF C: Load, read, execute {nextStepFile}
