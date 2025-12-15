---
name: 'step-09-revise'
description: 'Incorporate feedback and polish manuscript'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-writing'
thisStepFile: '{workflow_path}/steps/step-09-revise.md'
nextStepFile: '{workflow_path}/steps/step-10-critique.md'

dialogPassFile: '{manuscripts_folder}/{working_title}/dialog-pass.md'
betaNotesFile: '{manuscripts_folder}/{working_title}/beta-notes.md'
polishedManuscriptFile: '{manuscripts_folder}/{working_title}/polished-manuscript.md'

editorAgent: '{project-root}/.bmad/cw/agents/editor.md'
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.md'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 9: Revision & Polish

## STEP GOAL:

Collaborate with the editor agent to incorporate beta feedback, strengthen weak areas, improve pacing, and polish the manuscript to publication quality.

## MANDATORY EXECUTION RULES:

- 🛑 Review beta notes before making changes
- 📖 Read complete step file before action
- ✅ Invoke editor persona for revision expertise
- 🎯 User decides which feedback to incorporate

## Sequence of Instructions

### 1. Review and Introduce

Read {dialogPassFile} and {betaNotesFile}. Invoke editor agent.

Display: "**Phase 4: REVISION - Step 2 of 2: Incorporate Feedback & Polish**

Working with the Editor to revise and polish your manuscript...

I've reviewed the beta feedback. Let's incorporate the improvements and give your novel its final polish."

### 2. Revision Planning

Present beta feedback priorities:

"**Revision Priorities from Beta Read:**

**Must Address (Critical):**
[List critical issues]

**Should Address (Important):**
[List important improvements]

**Consider (Optional):**
[List optional refinements]

How would you like to proceed?
1. Address all feedback
2. Choose specific items
3. Get my recommendations

Your choice [1/2/3]:"

### 3. Execute Revision

Based on user decision, perform:

1. **Critical Revisions** - Address major issues identified
2. **Pacing Improvements** - Fix slow or rushed sections
3. **Clarity Enhancements** - Clear up confusion
4. **Strengthen Weak Areas** - Improve identified weaknesses
5. **Polish Prose** - Final line-level editing
6. **Proofread** - Grammar, spelling, consistency
7. **Format Check** - Professional manuscript formatting

### 4. Generate Polished Manuscript

Save to {polishedManuscriptFile}:

```markdown
---
title: "{working_title}"
author: "{user_name}"
type: polished-manuscript
genre: "{genre}"
workflow: novel-writing
stepsCompleted: ['step-01-setup', 'step-02-premise', 'step-03-world', 'step-04-characters', 'step-05-outline', 'step-06-draft', 'step-07-dialog', 'step-08-beta', 'step-09-revise']
created: {date}
word_count: [calculated]
---

# {working_title}

[Complete polished manuscript]

---
*Polished manuscript - Novel Writing Workflow*
*Word Count: [X] words*
```

### 5. Save and Present Menu

Display: "**Polished manuscript saved to:** {polishedManuscriptFile}

**Phase 4 Complete!** Your manuscript has been revised and polished.

**Revisions Applied:**
- Critical issues addressed: [X]
- Pacing improvements: [X]
- Prose polish passes: [X]

**Select an Option:** [A] Advanced Elicitation [P] Party Mode [V] View Manuscript [C] Continue to Professional Critique"

- IF C: Load, read, execute {nextStepFile}

## 🚨 SUCCESS: Feedback incorporated, polished manuscript saved. FAILURE: Feedback ignored, incomplete revision.
