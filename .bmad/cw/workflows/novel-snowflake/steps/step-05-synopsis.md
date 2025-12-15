---
name: 'step-05-synopsis'
description: 'Snowflake Step 4: One-page synopsis'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-snowflake'
thisStepFile: '{workflow_path}/steps/step-05-synopsis.md'
nextStepFile: '{workflow_path}/steps/step-06-deep-char.md'

paragraphFile: '{outlines_folder}/{project_name}/premise-paragraph.md'
synopsisFile: '{outlines_folder}/{project_name}/synopsis.md'
plotArchitectAgent: '{project-root}/.bmad/cw/agents/plot-architect.md'
---

# Step 5: One-Page Synopsis (Snowflake Step 4)

## STEP GOAL:

Expand paragraph premise to one page (350-500 words).

## Sequence of Instructions

### 1. Review and Introduce

Read {paragraphFile}. Invoke plot-architect agent.

Display: "**Snowflake Step 4: Expand to One-Page Synopsis**

Expand each sentence from your paragraph into a full paragraph. Target: 350-500 words."

### 2. Expand Synopsis

Expand each of the five sentences into a full paragraph with more detail about:
- Characters involved
- Specific events
- Escalation of stakes
- Resolution details

### 3. Save Synopsis

Save to {synopsisFile}:

```markdown
---
title: "{project_name} - Synopsis"
type: synopsis
workflow: novel-snowflake
stepsCompleted: [... 'step-05-synopsis']
word_count: [350-500]
---

# One-Page Synopsis

## Setup
[Expanded paragraph]

## First Disaster
[Expanded paragraph]

## Second Disaster
[Expanded paragraph]

## Third Disaster
[Expanded paragraph]

## Resolution
[Expanded paragraph]
```

### 4. Menu

Display: "**One-page synopsis complete!** (~[X] words)

**Select:** [R] Revise [C] Continue to Deep Character Development"

- IF C: Load, read, execute {nextStepFile}
