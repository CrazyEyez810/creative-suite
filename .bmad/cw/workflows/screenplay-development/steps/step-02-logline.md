---
name: 'step-02-logline'
description: 'Craft logline and premise'

workflow_path: '{project-root}/.bmad/cw/workflows/screenplay-development'
thisStepFile: '{workflow_path}/steps/step-02-logline.md'
nextStepFile: '{workflow_path}/steps/step-03-beats.md'

loglineFile: '{outlines_folder}/{working_title}/logline.md'
plotArchitectAgent: '{project-root}/.bmad/cw/agents/plot-architect.md'
---

# Step 2: Logline & Premise

## STEP GOAL:

Distill story into compelling logline and expanded premise.

## Sequence of Instructions

### 1. Introduce

Invoke plot-architect agent.

Display: "**Phase 1: Logline & Premise**

Let's distill your story into a compelling logline."

### 2. Develop Logline

Guide through:
1. Core story concept
2. Protagonist and goal
3. Central conflict
4. Stakes
5. Craft one-sentence logline (25-30 words)
6. Expand to paragraph premise

### 3. Save Logline

Save to {loglineFile}:

```markdown
---
title: "{working_title} - Logline"
type: logline
workflow: screenplay-development
stepsCompleted: ['step-01-setup', 'step-02-logline']
---

# Logline & Premise

## Logline
[One sentence, 25-30 words]

## Premise
[100-150 word expansion]

## Protagonist
[Description]

## Central Conflict
[Description]

## Stakes
[What's at risk]

## Genre & Tone
{genre} - [tone description]
```

### 4. Menu

Display: "**Logline complete!**

**Select:** [R] Revise [C] Continue to Beat Sheet"

- IF C: Load, read, execute {nextStepFile}
