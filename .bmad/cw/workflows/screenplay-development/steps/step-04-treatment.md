---
name: 'step-04-treatment'
description: 'Expand into prose treatment'

workflow_path: '{project-root}/.bmad/cw/workflows/screenplay-development'
thisStepFile: '{workflow_path}/steps/step-04-treatment.md'
nextStepFile: '{workflow_path}/steps/step-05-characters.md'

beatSheetFile: '{outlines_folder}/{working_title}/beat-sheet.md'
treatmentFile: '{outlines_folder}/{working_title}/treatment.md'
narrativeDesignerAgent: '{project-root}/.bmad/cw/agents/narrative-designer.md'
---

# Step 4: Prose Treatment

## STEP GOAL:

Expand beat sheet into detailed prose treatment (10-20 pages).

## Sequence of Instructions

### 1. Review and Introduce

Read {beatSheetFile}. Invoke narrative-designer agent.

Display: "**Phase 3: Prose Treatment**

Expanding beats into narrative prose..."

### 2. Write Treatment

Expand each beat into prose:
- Present tense, third person
- Describe major scenes
- Show character development
- Establish tone and style
- Include key dialogue moments
- Visual style notes
- Target 10-20 pages

### 3. Save Treatment

Save to {treatmentFile}:

```markdown
---
title: "{working_title} - Treatment"
type: treatment
workflow: screenplay-development
stepsCompleted: [... 'step-04-treatment']
---

# Treatment - {working_title}

## Genre: {genre}
## Target Pages: {target_length_pages}

---

## ACT ONE

[Prose narrative of Act One...]

---

## ACT TWO

[Prose narrative of Act Two...]

---

## ACT THREE

[Prose narrative of Act Three...]

---
*Treatment: ~[X] pages*
```

### 4. Menu

Display: "**Treatment complete!** (~[X] pages)

**Select:** [R] Revise [C] Continue to Characters"

- IF C: Load, read, execute {nextStepFile}
