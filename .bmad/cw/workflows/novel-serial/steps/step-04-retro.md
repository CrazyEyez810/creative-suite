---
name: 'step-04-retro'
description: 'Arc retrospective'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-serial'
thisStepFile: '{workflow_path}/steps/step-04-retro.md'
nextStepFile: '{workflow_path}/steps/step-05-critique.md'

publicationLogFile: '{published_folder}/{project_name}/publication-log.md'
retroFile: '{published_folder}/{project_name}/retro.md'
betaReaderAgent: '{project-root}/.bmad/cw/agents/beta-reader.md'
---

# Step 4: Arc Retrospective

## STEP GOAL:

Analyze arc performance and gather lessons for next arc.

## Sequence of Instructions

### 1. Review and Introduce

Read {publicationLogFile}. Invoke beta-reader agent.

Display: "**Retrospective**

Analyzing arc performance and gathering insights..."

### 2. Retrospective Analysis

Evaluate:
1. What worked well
2. What could improve
3. Pacing across arc
4. Reader engagement patterns
5. Plot thread status
6. Character development
7. Lessons learned
8. Recommendations for next arc

### 3. Save Retrospective

Save to {retroFile}:

```markdown
---
title: "{project_name} - Arc Retrospective"
type: retrospective
workflow: novel-serial
arc_number: [X]
---

# Arc Retrospective

## Arc Summary
- Chapters: [count]
- Total Words: [count]
- Duration: [dates]

## What Worked Well
1. [Success]
2. [Success]

## Areas for Improvement
1. [Area]
2. [Area]

## Pacing Analysis
[Assessment]

## Plot Thread Status
- [Thread]: [Status]

## Character Development
[Assessment per character]

## Lessons Learned
1. [Lesson]
2. [Lesson]

## Recommendations for Next Arc
1. [Recommendation]
2. [Recommendation]
```

### 4. Menu

Display: "**Retrospective complete!**

Review insights before next arc planning.

**Select:** [F] Full Retro [C] Continue to Season Critique"

- IF C: Load, read, execute {nextStepFile}
