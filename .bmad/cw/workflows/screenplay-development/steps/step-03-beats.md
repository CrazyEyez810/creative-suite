---
name: 'step-03-beats'
description: 'Create beat sheet'

workflow_path: '{project-root}/.bmad/cw/workflows/screenplay-development'
thisStepFile: '{workflow_path}/steps/step-03-beats.md'
nextStepFile: '{workflow_path}/steps/step-04-treatment.md'

loglineFile: '{outlines_folder}/{working_title}/logline.md'
beatSheetFile: '{outlines_folder}/{working_title}/beat-sheet.md'
plotArchitectAgent: '{project-root}/.bmad/cw/agents/plot-architect.md'
---

# Step 3: Beat Sheet

## STEP GOAL:

Structure screenplay using proven beat sheet format.

## Sequence of Instructions

### 1. Review and Introduce

Read {loglineFile}. Invoke plot-architect agent.

Display: "**Phase 2: Beat Sheet**

Which structure?
1. Save the Cat (Blake Snyder's 15 beats)
2. Three-Act Structure (Classic)
3. Hero's Journey (Campbell/Vogler)
4. Custom

Choice [1/2/3/4]:"

### 2. Apply Structure

Develop all major beats with page numbers:
- Opening Image (p.1)
- Theme Stated (p.5)
- Setup (p.1-10)
- Catalyst (p.12)
- Debate (p.12-25)
- Break into Two (p.25)
- B Story (p.30)
- Fun and Games (p.30-55)
- Midpoint (p.55)
- Bad Guys Close In (p.55-75)
- All Is Lost (p.75)
- Dark Night (p.75-85)
- Break into Three (p.85)
- Finale (p.85-110)
- Final Image (p.110)

### 3. Save Beat Sheet

Save to {beatSheetFile}:

```markdown
---
title: "{working_title} - Beat Sheet"
type: beat-sheet
workflow: screenplay-development
stepsCompleted: [... 'step-03-beats']
target_pages: {target_length_pages}
---

# Beat Sheet - {working_title}

## Structure: [Selected]

## Act One (pp. 1-25)

### Opening Image (p.1)
[Description]

### Theme Stated (p.5)
[Description]

[Continue all beats...]

## Act Two (pp. 25-85)
[All beats...]

## Act Three (pp. 85-{target_length_pages})
[All beats...]

## Key Turning Points
- Catalyst: p.[X]
- Midpoint: p.[X]
- All Is Lost: p.[X]
- Climax: p.[X]
```

### 4. Menu

Display: "**Beat sheet complete!**

**Select:** [R] Revise [C] Continue to Treatment"

- IF C: Load, read, execute {nextStepFile}
