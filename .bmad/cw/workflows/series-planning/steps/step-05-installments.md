---
name: 'step-05-installments'
description: 'Plot installment overviews'

workflow_path: '{project-root}/.bmad/cw/workflows/series-planning'
thisStepFile: '{workflow_path}/steps/step-05-installments.md'
nextStepFile: '{workflow_path}/steps/step-06-market.md'

highConceptFile: '{outlines_folder}/{series_title}/high-concept.md'
seriesBibleFile: '{worldbuilding_folder}/{series_title}/series-bible.md'
characterArcMapFile: '{characters_folder}/{series_title}/character-arc-map.md'
installmentOverviewsFile: '{outlines_folder}/{series_title}/installment-overviews.md'
plotArchitectAgent: '{project-root}/.bmad/cw/agents/plot-architect.md'
---

# Step 5: Installment Overviews

## STEP GOAL:

Plan each installment in the series with specific conflicts, arcs, and connections.

## Sequence of Instructions

### 1. Review and Introduce

Read {highConceptFile}, {seriesBibleFile}, and {characterArcMapFile}. Invoke plot-architect agent.

Display: "**Phase 4: Installment Overviews**

Working with the Plot Architect to plan each installment in the series..."

### 2. Plan Each Installment

For each of {num_installments} installments, develop:
1. Installment-specific conflict and stakes
2. Character arcs for this installment
3. Key plot points and turning points
4. How it advances series arc
5. Beginning and ending points
6. Installment summary
7. Cliffhangers or hooks to next installment
8. Variety and escalation across series

### 3. Save Installment Overviews

Save to {installmentOverviewsFile}:

```markdown
---
title: "{series_title} - Installment Overviews"
type: installment-overviews
workflow: series-planning
stepsCompleted: [... 'step-05-installments']
---

# Installment Overviews

## Installment 1: [Title]

**Timeframe within series:** [When this takes place]

### Main Conflict and Stakes
[What's at stake in this installment]

### Character Arcs Featured
[Which characters arc in this installment]

### Key Plot Points
1. [Plot point]
2. [Plot point]
3. [Plot point]

### Beginning State
[Where things stand at the start]

### Ending State
[Where things end]

### Connection to Series Arc
[How this advances the overall story]

### Hook to Next Installment
[Cliffhanger or setup]

### Unique Features/Themes
[What makes this installment distinct]

### Target Length
[Pages/episodes/chapters]

---

## Installment 2: [Title]
[Continue for all installments...]

---

## Series Arc Progression
[Summary of how the series builds across installments]
```

### 4. Menu

Display: "**Installment overviews complete!**

Planned {num_installments} installments with escalating stakes and character development.

Saved to: {installmentOverviewsFile}

**Select:** [V] View [R] Revise [C] Continue to Market Positioning"

- IF R: Revise installment overviews based on feedback
- IF C: Load, read, execute {nextStepFile}
