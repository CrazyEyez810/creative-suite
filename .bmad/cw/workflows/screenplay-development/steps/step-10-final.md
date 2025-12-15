---
name: 'step-10-final'
description: 'Final shooting script'

workflow_path: '{project-root}/.bmad/cw/workflows/screenplay-development'
thisStepFile: '{workflow_path}/steps/step-10-final.md'
nextStepFile: '{workflow_path}/steps/step-11-complete.md'

draftScriptFile: '{drafts_folder}/{working_title}/draft-script.fountain'
tableReadNotesFile: '{manuscripts_folder}/{working_title}/table-read-notes.md'
finalScreenplayFile: '{manuscripts_folder}/{working_title}/final-screenplay.fountain'
editorAgent: '{project-root}/.bmad/cw/agents/editor.md'
---

# Step 10: Final Shooting Script

## STEP GOAL:

Create final, polished shooting script.

## Sequence of Instructions

### 1. Review and Introduce

Read {draftScriptFile} and {tableReadNotesFile}. Invoke editor agent.

Display: "**Phase 9: Final Shooting Script**

Creating production-ready script..."

### 2. Final Revisions

1. Incorporate table read feedback
2. Final polish
3. Ensure all scenes essential
4. Verify proper format
5. Grammar/spelling check
6. Add scene numbers (production)
7. Finalize page count

### 3. Save Final Script

Save to {finalScreenplayFile}:

```fountain
Title: {working_title}
Credit: Written by
Author: {user_name}
Contact: [Contact info]
Draft date: {date}
Draft: Final

# ACT ONE

FADE IN:

1 INT. [LOCATION] - [TIME] 1

[Complete final screenplay with scene numbers]

FADE OUT.

THE END
```

### 4. Menu

Display: "**Final screenplay complete!**

Page count: [X] pages
Format: Shooting script ready

**Select:** [V] View [C] Continue to Completion"

- IF C: Load, read, execute {nextStepFile}
