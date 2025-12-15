---
name: 'step-08-beta'
description: 'Beta reader feedback'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-greenfield'
thisStepFile: '{workflow_path}/steps/step-08-beta.md'
nextStepFile: '{workflow_path}/steps/step-09-revise.md'

dialogPassFile: '{manuscripts_folder}/{project_name}/dialog-pass.md'
betaNotesFile: '{manuscripts_folder}/{project_name}/beta-notes.md'
betaReaderAgent: '{project-root}/.bmad/cw/agents/beta-reader.md'
---

# Step 8: Beta Reader Feedback

## STEP GOAL:

Simulate reader experience and gather comprehensive feedback.

## Sequence of Instructions

### 1. Review and Introduce

Read {dialogPassFile}. Invoke beta-reader agent.

Display: "**Phase 4: REVISION - Step 1 of 2: Beta Reader Feedback**"

### 2. Beta Analysis

Analyze:
1. Overall story effectiveness
2. Pacing (drags/rushes)
3. Character development
4. Plot coherence
5. Emotional engagement
6. Clarity issues
7. Chapter-by-chapter notes

### 3. Generate Beta Notes

Save to {betaNotesFile}:

```markdown
---
title: "{project_name} - Beta Notes"
type: beta-notes
workflow: novel-greenfield
stepsCompleted: [... 'step-08-beta']
---

# Beta Reader Notes

## Overall Impression
[Summary]

## Strengths
[What works]

## Areas for Improvement
[Priority fixes]

## Pacing Analysis
[Assessment]

## Character Feedback
[Per character]

## Chapter Notes
[Specific feedback]

## Revision Priorities
[Ordered list]
```

### 4. Menu

Display: "**Beta notes saved.**

**Select:** [F] Full Notes [Q] Questions [C] Continue to Revision"

- IF C: Load, read, execute {nextStepFile}
