---
name: 'step-07-scenes'
description: 'Snowflake Step 6: Scene list'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-snowflake'
thisStepFile: '{workflow_path}/steps/step-07-scenes.md'
nextStepFile: '{workflow_path}/steps/step-08-outline.md'

synopsisFile: '{outlines_folder}/{project_name}/synopsis.md'
sceneListFile: '{outlines_folder}/{project_name}/scene-list.md'
plotArchitectAgent: '{project-root}/.bmad/cw/agents/plot-architect.md'
---

# Step 7: Scene List (Snowflake Step 6)

## STEP GOAL:

Break the synopsis into a list of all scenes (50-100 for a typical novel).

## Sequence of Instructions

### 1. Review and Introduce

Read {synopsisFile}. Invoke plot-architect agent.

Display: "**Snowflake Step 6: Create Scene List**

Break your story into individual scenes. A typical novel has 50-100 scenes."

### 2. Develop Scene List

For each scene, note:
1. Scene number
2. One-line description
3. POV character
4. What happens (1-2 sentences)
5. Disaster/conflict
6. Scene objective

### 3. Save Scene List

Save to {sceneListFile}:

```markdown
---
title: "{project_name} - Scene List"
type: scene-list
workflow: novel-snowflake
stepsCompleted: [... 'step-07-scenes']
scene_count: [X]
---

# Scene List

## Act One

### Scene 1
- **POV:** [Character]
- **Description:** [One line]
- **What Happens:** [1-2 sentences]
- **Conflict/Disaster:** [What goes wrong]
- **Objective:** [What this scene accomplishes]

### Scene 2
[Continue...]

## Act Two
[Continue...]

## Act Three
[Continue...]

---
Total Scenes: [X]
```

### 4. Menu

Display: "**Scene list complete!** Total scenes: [X]

**Select:** [R] Revise [C] Continue to Full Outline"

- IF C: Load, read, execute {nextStepFile}
