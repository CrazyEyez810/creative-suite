---
name: 'step-02-high-concept'
description: 'Define series high concept'

workflow_path: '{project-root}/.bmad/cw/workflows/series-planning'
thisStepFile: '{workflow_path}/steps/step-02-high-concept.md'
nextStepFile: '{workflow_path}/steps/step-03-bible.md'

highConceptFile: '{outlines_folder}/{series_title}/high-concept.md'
plotArchitectAgent: '{project-root}/.bmad/cw/agents/plot-architect.md'
---

# Step 2: Series High Concept

## STEP GOAL:

Define the overarching premise, conflict, and unique elements that span the entire series.

## Sequence of Instructions

### 1. Introduce Phase

Invoke plot-architect agent.

Display: "**Phase 1: Series High Concept**

Working with the Plot Architect to define your series' high concept..."

### 2. Develop High Concept

Collaborate on:
1. Overarching premise of the entire series
2. Main conflict that spans all installments
3. What makes this series unique
4. Series-wide stakes
5. Ultimate resolution
6. Compelling series logline
7. Thematic through-lines

### 3. Save High Concept

Save to {highConceptFile}:

```markdown
---
title: "{series_title} - High Concept"
type: series-high-concept
workflow: series-planning
stepsCompleted: ['step-01-setup', 'step-02-high-concept']
---

# Series High Concept

## Series Logline
[One sentence hook]

## Expanded Premise
[2-3 paragraphs describing the series premise]

## Overarching Conflict
[The main conflict that spans all installments]

## Series-Wide Stakes
[What's at stake across the entire series]

## Ultimate Resolution
[How the series concludes]

## Core Themes
[Thematic through-lines]

## What Makes This Series Unique
[Unique selling points]

## Target Audience
[Who this series is for]

## Comparable Series
[Similar successful series]
```

### 4. Menu

Display: "**Series high concept complete!**

Saved to: {highConceptFile}

**Select:** [V] View [R] Revise [C] Continue to Series Bible"

- IF R: Revise high concept based on feedback
- IF C: Load, read, execute {nextStepFile}
