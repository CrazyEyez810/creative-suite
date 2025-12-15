---
name: 'step-02-sentence'
description: 'Snowflake Step 1: One-sentence premise'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-snowflake'
thisStepFile: '{workflow_path}/steps/step-02-sentence.md'
nextStepFile: '{workflow_path}/steps/step-03-paragraph.md'

premiseFile: '{outlines_folder}/{project_name}/premise.txt'
plotArchitectAgent: '{project-root}/.bmad/cw/agents/plot-architect.md'
---

# Step 2: One-Sentence Premise (Snowflake Step 1)

## STEP GOAL:

Distill entire novel into one sentence (about 15 words).

## Sequence of Instructions

### 1. Introduce

Invoke plot-architect agent.

Display: "**Snowflake Step 1: One-Sentence Premise**

Distill your entire novel into ONE sentence (about 15 words). This is the DNA of your story."

### 2. Develop One-Sentence

Guide through:
1. Core story idea
2. Protagonist and goal
3. Central conflict
4. Craft one powerful sentence (15 words or less)
5. Make it compelling and marketable

### 3. Save Premise

Save to {premiseFile}:
```
[One sentence premise - 15 words or less]
```

Display: "**One-sentence premise complete!**

\"{premise_sentence}\"

This single sentence captures the essence of your novel."

### 4. Menu

Display: "**Select:** [R] Revise [C] Continue to Paragraph Expansion"

- IF C: Load, read, execute {nextStepFile}
