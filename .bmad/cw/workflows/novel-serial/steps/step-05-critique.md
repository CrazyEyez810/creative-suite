---
name: 'step-05-critique'
description: 'Season/arc professional critique'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-serial'
thisStepFile: '{workflow_path}/steps/step-05-critique.md'
nextStepFile: '{workflow_path}/steps/step-06-complete.md'

criticReviewFile: '{manuscripts_folder}/{project_name}/critic-review.md'
bookCriticAgent: '{project-root}/.bmad/cw/agents/book-critic.md'
---

# Step 5: Season Critique

## STEP GOAL:

Professional critique of the completed arc as a whole.

## Sequence of Instructions

### 1. Compile and Introduce

Compile all published chapters. Invoke book-critic agent.

Display: "**Season Critique**

Professional review of the completed arc..."

### 2. Professional Critique

Evaluate:
1. Arc structure as a whole
2. Character development
3. Pacing for serial format
4. Cliffhanger effectiveness
5. Reader retention strategies
6. Comparison to successful serials
7. Strengths
8. Weaknesses
9. Recommendations

### 3. Save Critique

Save to {criticReviewFile}:

```markdown
---
title: "{project_name} - Season Critique"
type: critic-review
workflow: novel-serial
arc_number: [X]
---

# Season Critique

## Executive Summary
Rating: [X/10]
[Summary]

## Arc Structure
[Analysis]

## Serial-Specific Assessment
- Cliffhanger effectiveness: [Rating]
- Reader retention: [Rating]
- Episode pacing: [Rating]

## Strengths
1. [Strength]
2. [Strength]

## Areas for Improvement
1. [Area]
2. [Area]

## Comparison to Successful Serials
[Assessment]

## Recommendations for Next Season
1. [Recommendation]
2. [Recommendation]
```

### 4. Menu

Display: "**Season critique complete!**

**Select:** [F] Full Review [C] Continue to Completion"

- IF C: Load, read, execute {nextStepFile}
