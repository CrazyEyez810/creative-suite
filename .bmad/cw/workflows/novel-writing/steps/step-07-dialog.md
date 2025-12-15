---
name: 'step-07-dialog'
description: 'Workshop dialogue with dialog-specialist agent'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-writing'
thisStepFile: '{workflow_path}/steps/step-07-dialog.md'
nextStepFile: '{workflow_path}/steps/step-08-beta.md'

draftManuscriptFile: '{manuscripts_folder}/{working_title}/draft-manuscript.md'
dialogPassFile: '{manuscripts_folder}/{working_title}/dialog-pass.md'

dialogSpecialistAgent: '{project-root}/.bmad/cw/agents/dialog-specialist.md'
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.md'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 7: Dialogue Workshop

## STEP GOAL:

Collaborate with the dialog-specialist agent to review and polish all dialogue, ensuring character-specific voices, subtext, natural flow, and narrative purpose.

## MANDATORY EXECUTION RULES:

- 🛑 Focus only on dialogue - not prose revision
- 📖 Read complete step file before action
- ✅ Invoke dialog-specialist persona for expertise
- 🎯 Preserve author's voice while improving dialogue

## Sequence of Instructions

### 1. Review and Introduce

Read {draftManuscriptFile}. Invoke dialog-specialist agent.

Display: "**Phase 3: DRAFTING - Step 2 of 2: Dialogue Workshop**

Working with the Dialogue Specialist to polish your dialogue...

Strong dialogue reveals character, advances plot, and creates tension. Let's make every conversation count."

### 2. Dialogue Workshop

Apply dialogue expertise:

1. **Character Voices** - Ensure each character has distinct speech patterns
2. **Subtext** - Add layers beneath the surface meaning
3. **Conflict** - Ensure dialogue contains tension or purpose
4. **Tightening** - Cut unnecessary words and exchanges
5. **Tags & Beats** - Improve dialogue tags and action beats
6. **Natural Flow** - Make dialogue sound like real speech
7. **Story Service** - Every line must serve character or plot
8. **Show Don't Tell** - Replace exposition with revelation through dialogue

### 3. Dialogue Improvements

Present key improvements:

"**Dialogue Workshop Results:**

- Character voice consistency: [Assessment]
- Subtext additions: [X] exchanges enhanced
- Dialogue tightened: [X] lines cut
- Tags/beats improved: [X] instances

**Key Improvements Made:**
1. [Specific improvement]
2. [Specific improvement]
3. [Specific improvement]"

### 4. Generate Dialog Pass

Save to {dialogPassFile}:

```markdown
---
title: "{working_title}"
type: dialog-pass
workflow: novel-writing
stepsCompleted: ['step-01-setup', 'step-02-premise', 'step-03-world', 'step-04-characters', 'step-05-outline', 'step-06-draft', 'step-07-dialog']
created: {date}
word_count: [calculated]
---

# {working_title}

[Complete manuscript with polished dialogue]

---
*Dialogue-polished manuscript - Novel Writing Workflow*
*Word Count: [X] words*
```

### 5. Save and Present Menu

Display: "**Dialogue pass saved to:** {dialogPassFile}

**Phase 3 Complete!** Your draft manuscript is complete with polished dialogue.

**Select an Option:** [A] Advanced Elicitation [P] Party Mode [D] Compare Original Dialogue [C] Continue to Beta Read"

- IF C: Load, read, execute {nextStepFile}

## 🚨 SUCCESS: Dialogue improved throughout, saved. FAILURE: No dialogue improvements, changes lost.
