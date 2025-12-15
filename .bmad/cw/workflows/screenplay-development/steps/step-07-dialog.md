---
name: 'step-07-dialog'
description: 'Polish dialogue'

workflow_path: '{project-root}/.bmad/cw/workflows/screenplay-development'
thisStepFile: '{workflow_path}/steps/step-07-dialog.md'
nextStepFile: '{workflow_path}/steps/step-08-format.md'

draftScriptFile: '{drafts_folder}/{working_title}/draft-script.fountain'
dialogSpecialistAgent: '{project-root}/.bmad/cw/agents/dialog-specialist.md'
---

# Step 7: Dialogue Polish

## STEP GOAL:

Refine all dialogue for character voice, subtext, and cinematic impact.

## Sequence of Instructions

### 1. Review and Introduce

Read {draftScriptFile}. Invoke dialog-specialist agent.

Display: "**Phase 6: Dialogue Polish**

Refining dialogue..."

### 2. Polish Dialogue

Apply:
1. Distinct character voices
2. Cut unnecessary dialogue (show, don't tell)
3. Add subtext and conflict
4. Improve rhythm and pacing
5. Natural spoken sound
6. Remove exposition dumps
7. Ensure dialogue serves character/story

### 3. Update Script

Update {draftScriptFile} with polished dialogue.

### 4. Menu

Display: "**Dialogue polish complete!**

**Select:** [C] Continue to Format Check"

- IF C: Load, read, execute {nextStepFile}
