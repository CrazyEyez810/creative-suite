---
name: 'step-11-critique'
description: 'Professional critique'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-snowflake'
thisStepFile: '{workflow_path}/steps/step-11-critique.md'
nextStepFile: '{workflow_path}/steps/step-12-complete.md'

finalManuscriptFile: '{manuscripts_folder}/{project_name}/final-manuscript.md'
criticReviewFile: '{manuscripts_folder}/{project_name}/critic-review.md'
bookCriticAgent: '{project-root}/.bmad/cw/agents/book-critic.md'
---

# Step 11: Professional Critique

## STEP GOAL:

Professional literary critique and market assessment.

## Sequence of Instructions

### 1. Review and Critique

Read {finalManuscriptFile}. Invoke book-critic agent.

Evaluate:
1. Executive summary and rating
2. Genre/market positioning
3. Craft analysis
4. Snowflake Method effectiveness for this story
5. Strengths and weaknesses
6. Commercial viability
7. Recommendations

### 2. Save Critique

Save to {criticReviewFile}:

```markdown
---
title: "{project_name} - Critique"
type: critic-review
workflow: novel-snowflake
stepsCompleted: [... 'step-11-critique']
---

# Professional Critique

## Executive Summary
Rating: [X/10]

## Craft Analysis
[Per element]

## Snowflake Method Assessment
[How well the method served this story]

## Strengths
[List]

## Weaknesses
[List]

## Recommendations
[Prioritized]

## Publication Readiness
[Assessment]
```

### 3. Menu

Display: "**Critique complete!**

**Select:** [F] Full Review [C] Continue to Completion"

- IF C: Load, read, execute {nextStepFile}
