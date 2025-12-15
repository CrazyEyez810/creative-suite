---
name: 'step-08-outline'
description: 'Snowflake Steps 7-8: Full outline expansion'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-snowflake'
thisStepFile: '{workflow_path}/steps/step-08-outline.md'
nextStepFile: '{workflow_path}/steps/step-09-draft.md'

sceneListFile: '{outlines_folder}/{project_name}/scene-list.md'
charactersFile: '{characters_folder}/{project_name}/characters.md'
outlineFile: '{outlines_folder}/{project_name}/snowflake-outline.md'
plotArchitectAgent: '{project-root}/.bmad/cw/agents/plot-architect.md'
---

# Step 8: Full Outline (Snowflake Steps 7-8)

## STEP GOAL:

Expand each scene from one line to 1-2 paragraphs, organized into chapters.

## Sequence of Instructions

### 1. Review and Introduce

Read {sceneListFile} and {charactersFile}. Invoke plot-architect agent.

Display: "**Snowflake Steps 7-8: Expand Scenes to Full Outline**

Expand each scene from one line to 1-2 paragraphs with full detail."

### 2. Expand Scenes

For each scene, expand to include:
1. Scene setup
2. Character goals in scene
3. Conflict/disaster detail
4. Scene outcome
5. Emotional beats
6. How it connects to next scene

Organize into chapters.

### 3. Save Full Outline

Save to {outlineFile}:

```markdown
---
title: "{project_name} - Snowflake Outline"
type: snowflake-outline
workflow: novel-snowflake
stepsCompleted: [... 'step-08-outline']
---

# Snowflake Outline

## Chapter 1: [Title]

### Scene 1
[1-2 paragraph expansion with setup, goals, conflict, outcome, emotional beats]

### Scene 2
[Continue...]

---

## Chapter 2: [Title]
[Continue...]

---

## Major Turning Points
- Act One → Two: [Description]
- Midpoint: [Description]
- Act Two → Three: [Description]
- Climax: [Description]
```

### 4. Menu

Display: "**Full outline complete!** Your novel is fully planned using the Snowflake Method.

**Select:** [R] Revise [C] Continue to Drafting"

- IF C: Load, read, execute {nextStepFile}
