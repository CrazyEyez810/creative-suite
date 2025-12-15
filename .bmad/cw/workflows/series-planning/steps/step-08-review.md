---
name: 'step-08-review'
description: 'Editorial review of series plan'

workflow_path: '{project-root}/.bmad/cw/workflows/series-planning'
thisStepFile: '{workflow_path}/steps/step-08-review.md'
nextStepFile: '{workflow_path}/steps/step-09-complete.md'

seriesRoadmapFile: '{outlines_folder}/{series_title}/series-roadmap.md'
seriesBibleFile: '{worldbuilding_folder}/{series_title}/series-bible.md'
characterArcMapFile: '{characters_folder}/{series_title}/character-arc-map.md'
installmentOverviewsFile: '{outlines_folder}/{series_title}/installment-overviews.md'
editorAgent: '{project-root}/.bmad/cw/agents/editor.md'
---

# Step 8: Editorial Review

## STEP GOAL:

Review complete series plan for consistency, escalation, and potential issues.

## Sequence of Instructions

### 1. Review and Introduce

Read all planning documents. Invoke editor agent.

Display: "**Phase 7: Editorial Review**

Working with the Editor to review your series plan..."

### 2. Conduct Editorial Review

Evaluate:
1. Complete series roadmap
2. Consistency across installments
3. Escalation and variety
4. Character arcs are satisfying
5. Market positioning is valid
6. Potential plot holes
7. Pacing across series
8. Final recommendations

### 3. Present Review Notes

Display editorial findings:

"**Editorial Review Notes**

**Strengths:**
- [Strength 1]
- [Strength 2]
- [Strength 3]

**Areas for Improvement:**
- [Area 1]
- [Area 2]

**Consistency Check:**
- [Any consistency issues found]

**Escalation Assessment:**
- [How well stakes build across series]

**Character Arc Review:**
- [Assessment of character development]

**Recommendations:**
1. [Recommendation 1]
2. [Recommendation 2]
3. [Recommendation 3]"

### 4. Menu

Display: "**Editorial review complete!**

**Select:** [R] Revise Roadmap Based on Notes [C] Continue to Completion"

- IF R: Apply recommended changes to series roadmap and affected documents
- IF C: Load, read, execute {nextStepFile}
