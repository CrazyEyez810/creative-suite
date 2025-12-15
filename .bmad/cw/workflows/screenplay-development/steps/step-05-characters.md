---
name: 'step-05-characters'
description: 'Write character biographies'

workflow_path: '{project-root}/.bmad/cw/workflows/screenplay-development'
thisStepFile: '{workflow_path}/steps/step-05-characters.md'
nextStepFile: '{workflow_path}/steps/step-06-draft.md'

treatmentFile: '{outlines_folder}/{working_title}/treatment.md'
characterBiosFile: '{characters_folder}/{working_title}/character-bios.md'
characterPsychologistAgent: '{project-root}/.bmad/cw/agents/character-psychologist.md'
---

# Step 5: Character Biographies

## STEP GOAL:

Develop rich character backgrounds for screenplay.

## Sequence of Instructions

### 1. Review and Introduce

Read {treatmentFile}. Invoke character-psychologist agent.

Display: "**Phase 4: Character Biographies**

Developing character backgrounds..."

### 2. Develop Characters

For each major character:
1. Name and role
2. Physical description
3. Background/history
4. Personality/traits
5. Character voice
6. Want vs. Need
7. Internal conflicts
8. Arc through story
9. Relationships

### 3. Save Character Bios

Save to {characterBiosFile}:

```markdown
---
title: "{working_title} - Character Bios"
type: character-bios
workflow: screenplay-development
stepsCompleted: [... 'step-05-characters']
---

# Character Biographies

## [Protagonist Name]

### Role
[Their function]

### Physical
[Description]

### Background
[History]

### Personality
[Traits, voice]

### Want vs. Need
- **Want:** [External goal]
- **Need:** [Internal need]

### Arc
[Transformation]

### Relationships
[Key relationships]

---

## [Antagonist Name]
[Same structure...]

## [Supporting Characters]
[Abbreviated profiles...]
```

### 4. Menu

Display: "**Character bios complete!**

**Select:** [R] Revise [C] Continue to First Draft"

- IF C: Load, read, execute {nextStepFile}
