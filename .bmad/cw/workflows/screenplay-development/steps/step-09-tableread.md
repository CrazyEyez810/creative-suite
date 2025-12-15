---
name: 'step-09-tableread'
description: 'Table read feedback'

workflow_path: '{project-root}/.bmad/cw/workflows/screenplay-development'
thisStepFile: '{workflow_path}/steps/step-09-tableread.md'
nextStepFile: '{workflow_path}/steps/step-10-final.md'

draftScriptFile: '{drafts_folder}/{working_title}/draft-script.fountain'
tableReadNotesFile: '{manuscripts_folder}/{working_title}/table-read-notes.md'
betaReaderAgent: '{project-root}/.bmad/cw/agents/beta-reader.md'
---

# Step 9: Table Read Feedback

## STEP GOAL:

Simulate table read experience and gather performance feedback.

## Sequence of Instructions

### 1. Review and Introduce

Read {draftScriptFile}. Invoke beta-reader agent.

Display: "**Phase 8: Table Read Feedback**

Simulating table read experience..."

### 2. Table Read Analysis

Evaluate:
1. Pacing and flow
2. Dialogue sounds natural spoken aloud
3. Scenes that drag or rush
4. Unclear action or staging
5. Emotional impact
6. Genre effectiveness
7. Specific notes and suggestions

### 3. Save Notes

Save to {tableReadNotesFile}:

```markdown
---
title: "{working_title} - Table Read Notes"
type: table-read-notes
workflow: screenplay-development
stepsCompleted: [... 'step-09-tableread']
---

# Table Read Notes

## Overall Impression
[Summary]

## Pacing Analysis
### Act One
[Assessment]
### Act Two
[Assessment]
### Act Three
[Assessment]

## Dialogue Effectiveness
[Assessment]

## Scene-Specific Notes
### [Scene]
[Notes]

## Character Voice Consistency
[Assessment]

## Emotional Beats
[Assessment]

## Revision Suggestions
1. [Suggestion]
2. [Suggestion]
```

### 4. Menu

Display: "**Table read notes complete!**

**Select:** [F] Full Notes [C] Continue to Final Script"

- IF C: Load, read, execute {nextStepFile}
