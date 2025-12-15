---
name: 'step-08-beta'
description: 'Beta reader feedback with beta-reader agent'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-writing'
thisStepFile: '{workflow_path}/steps/step-08-beta.md'
nextStepFile: '{workflow_path}/steps/step-09-revise.md'

dialogPassFile: '{manuscripts_folder}/{working_title}/dialog-pass.md'
betaNotesFile: '{manuscripts_folder}/{working_title}/beta-notes.md'

betaReaderAgent: '{project-root}/.bmad/cw/agents/beta-reader.md'
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.md'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 8: Beta Reader Feedback

## STEP GOAL:

Collaborate with the beta-reader agent to simulate reader experience and gather comprehensive feedback on story effectiveness, pacing, character development, and emotional engagement.

## MANDATORY EXECUTION RULES:

- 🛑 Provide feedback only - no edits in this step
- 📖 Read complete step file before action
- ✅ Invoke beta-reader persona for reader perspective
- 🎯 Balance honesty with constructive support

## Sequence of Instructions

### 1. Review and Introduce

Read {dialogPassFile}. Invoke beta-reader agent.

Display: "**Phase 4: REVISION - Step 1 of 2: Beta Reader Feedback**

Working with the Beta Reader to get reader perspective...

I'm reading your manuscript as a reader would - fresh eyes, no preconceptions. I'll give honest, constructive feedback."

### 2. Beta Read Analysis

Analyze the manuscript for:

1. **Overall Story Effectiveness** - Does it work as a novel?
2. **Pacing Analysis** - Where it drags or rushes
3. **Character Development** - Are characters compelling throughout?
4. **Plot Coherence** - Any holes or inconsistencies?
5. **Emotional Engagement** - Where readers connect/disconnect
6. **Clarity Issues** - Confusing sections
7. **Promise & Payoff** - Does the ending deliver?
8. **Chapter-Level Notes** - Specific feedback per chapter

### 3. Generate Beta Notes

Save to {betaNotesFile}:

```markdown
---
title: "{working_title} - Beta Reader Notes"
type: beta-notes
workflow: novel-writing
stepsCompleted: ['step-01-setup', 'step-02-premise', 'step-03-world', 'step-04-characters', 'step-05-outline', 'step-06-draft', 'step-07-dialog', 'step-08-beta']
created: {date}
---

# Beta Reader Notes: {working_title}

## Overall Impression
[Summary of reading experience]

## Strengths
1. [Major strength]
2. [Major strength]
3. [Major strength]

## Areas for Improvement
1. [Priority improvement]
2. [Priority improvement]
3. [Priority improvement]

## Pacing Analysis
[Act-by-act pacing assessment]

## Character Feedback
### Protagonist
[Assessment]

### Antagonist
[Assessment]

### Supporting Cast
[Assessment]

## Plot Coherence
[Any holes or inconsistencies noted]

## Emotional Engagement
[Where engagement was high/low]

## Chapter-Specific Notes

### Chapter 1
[Specific feedback]

[Continue for each chapter...]

## Revision Priorities
1. [Highest priority]
2. [Second priority]
3. [Third priority]

---
*Beta Reader Notes - Novel Writing Workflow*
```

### 4. Save and Present Menu

Display: "**Beta notes saved to:** {betaNotesFile}

Review this feedback carefully before revision.

**Select an Option:** [A] Advanced Elicitation [P] Party Mode [F] View Full Notes [Q] Ask About Feedback [C] Continue to Revision"

- IF C: Load, read, execute {nextStepFile}

## 🚨 SUCCESS: Comprehensive feedback provided, saved. FAILURE: Vague feedback, missing analysis.
