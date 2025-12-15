---
name: 'step-03-paragraph'
description: 'Snowflake Step 2: Expand to paragraph'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-snowflake'
thisStepFile: '{workflow_path}/steps/step-03-paragraph.md'
nextStepFile: '{workflow_path}/steps/step-04-char-summary.md'

premiseFile: '{outlines_folder}/{project_name}/premise.txt'
paragraphFile: '{outlines_folder}/{project_name}/premise-paragraph.md'
plotArchitectAgent: '{project-root}/.bmad/cw/agents/plot-architect.md'
---

# Step 3: Paragraph Expansion (Snowflake Step 2)

## STEP GOAL:

Expand one sentence into five sentences following the disaster structure.

## Sequence of Instructions

### 1. Review and Introduce

Read {premiseFile}. Invoke plot-architect agent.

Display: "**Snowflake Step 2: Expand to One Paragraph**

Expand your sentence into 5 sentences:
- Sentence 1: Setup
- Sentence 2: First disaster
- Sentence 3: Second disaster
- Sentence 4: Third disaster
- Sentence 5: Resolution"

### 2. Develop Paragraph

Guide through the five-sentence structure collaboratively.

### 3. Save Paragraph

Save to {paragraphFile}:

```markdown
---
title: "{project_name} - Paragraph Premise"
type: paragraph-premise
workflow: novel-snowflake
stepsCompleted: ['step-01-setup', 'step-02-sentence', 'step-03-paragraph']
---

# Paragraph Premise

**Setup:** [Sentence 1]

**First Disaster:** [Sentence 2]

**Second Disaster:** [Sentence 3]

**Third Disaster:** [Sentence 4]

**Resolution:** [Sentence 5]
```

### 4. Menu

Display: "**Paragraph premise complete!**

**Select:** [R] Revise [C] Continue to Character Summaries"

- IF C: Load, read, execute {nextStepFile}
