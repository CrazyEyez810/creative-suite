---
name: 'step-10-critique'
description: 'Professional critic review'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-greenfield'
thisStepFile: '{workflow_path}/steps/step-10-critique.md'
nextStepFile: '{workflow_path}/steps/step-11-complete.md'

polishedManuscriptFile: '{manuscripts_folder}/{project_name}/polished-manuscript.md'
criticReviewFile: '{manuscripts_folder}/{project_name}/critic-review.md'
bookCriticAgent: '{project-root}/.bmad/cw/agents/book-critic.md'
---

# Step 10: Professional Critique

## STEP GOAL:

Provide professional-level literary critique and market assessment.

## Sequence of Instructions

### 1. Review and Introduce

Read {polishedManuscriptFile}. Invoke book-critic agent.

Display: "**Phase 5: CRITIQUE - Professional Critic Review**"

### 2. Professional Critique

Evaluate:
1. Executive summary and rating
2. Genre/market positioning
3. Craft analysis (plot, character, prose, pacing, theme)
4. Strengths
5. Weaknesses
6. Commercial viability
7. Comparable titles
8. Recommendations
9. Publication readiness

### 3. Generate Critique

Save to {criticReviewFile}:

```markdown
---
title: "{project_name} - Professional Critique"
type: critic-review
workflow: novel-greenfield
stepsCompleted: [... 'step-10-critique']
---

# Professional Critique: {project_name}

## Executive Summary
Rating: [X/10]
[Summary]

## Genre & Market
[Positioning]

## Craft Analysis
[Per element]

## Strengths
[List]

## Weaknesses
[List]

## Commercial Viability
[Assessment]

## Recommendations
[Prioritized]

## Publication Readiness
[Yes/With revisions/Needs work]
```

### 4. Menu

Display: "**Phase 5 Complete!**

**Select:** [F] Full Review [C] Continue to Completion"

- IF C: Load, read, execute {nextStepFile}
