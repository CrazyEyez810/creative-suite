---
name: 'step-07-roadmap'
description: 'Compile master series roadmap'

workflow_path: '{project-root}/.bmad/cw/workflows/series-planning'
thisStepFile: '{workflow_path}/steps/step-07-roadmap.md'
nextStepFile: '{workflow_path}/steps/step-08-review.md'

highConceptFile: '{outlines_folder}/{series_title}/high-concept.md'
seriesBibleFile: '{worldbuilding_folder}/{series_title}/series-bible.md'
characterArcMapFile: '{characters_folder}/{series_title}/character-arc-map.md'
installmentOverviewsFile: '{outlines_folder}/{series_title}/installment-overviews.md'
marketPositioningFile: '{outlines_folder}/{series_title}/market-positioning.md'
seriesRoadmapFile: '{outlines_folder}/{series_title}/series-roadmap.md'
narrativeDesignerAgent: '{project-root}/.bmad/cw/agents/narrative-designer.md'
---

# Step 7: Master Series Roadmap

## STEP GOAL:

Synthesize all planning documents into a unified master roadmap.

## Sequence of Instructions

### 1. Review and Introduce

Read all planning documents:
- {highConceptFile}
- {seriesBibleFile}
- {characterArcMapFile}
- {installmentOverviewsFile}
- {marketPositioningFile}

Invoke narrative-designer agent.

Display: "**Phase 6: Master Series Roadmap**

Working with the Narrative Designer to compile your complete series roadmap..."

### 2. Compile Master Roadmap

Synthesize:
1. All previous planning documents
2. Unified series roadmap
3. Progression of series arc
4. Character development across series
5. Key milestones and payoffs
6. Writing/production schedule
7. Series timeline
8. Consistency checkpoints
9. Dependencies between installments

### 3. Save Master Roadmap

Save to {seriesRoadmapFile}:

```markdown
---
title: "{series_title} - Master Roadmap"
type: series-roadmap
workflow: series-planning
stepsCompleted: [... 'step-07-roadmap']
---

# Master Series Roadmap

## Executive Summary

### Series Overview
[High-level summary of the series]

### Total Installments and Format
**Installments:** {num_installments}
**Format:** {format_type}
**Genre:** {genre}

### Series Arc Summary
[The overarching story in brief]

---

## Series Timeline

### Chronological Events
[Timeline of major events across the series]

### Major Series Milestones
1. [Milestone 1]
2. [Milestone 2]
3. [Milestone 3]

### Character Arc Milestones
[Key turning points for character development]

### World State Evolution
[How the world changes through the series]

---

## Installment Breakdown

### Overview Grid
| # | Title | Main Focus | Stakes | Connection |
|---|-------|------------|--------|------------|
| 1 | [Title] | [Focus] | [Stakes] | [Series connection] |
| 2 | [Title] | [Focus] | [Stakes] | [Series connection] |

### Dependencies and Connections
[What must happen before what]

### Escalation Pattern
[How tension builds across the series]

### Variety and Pacing
[How installments differ to maintain interest]

---

## Character Journey

### Main Character Arcs Across Series
#### [Character Name]
[Complete arc summary from start to finish]

### Relationship Evolution
[How key relationships change]

### Growth Checkpoints
[Where we see measurable character growth]

---

## World Evolution

### How World Changes Across Series
[Major world-state changes]

### Major World Events
[Big events that affect the world]

### Setting Progression
[How locations evolve]

---

## Production Plan

### Writing/Production Order
[Recommended order for creating installments]

### Dependencies
[What needs to be completed before what]

### Consistency Checkpoints
[When to verify series continuity]

---

## Series Payoffs

### Major Reveals and Payoffs
[Big reveals planned across the series]

### Setup and Payoff Tracking
| Setup | Payoff | Installment |
|-------|--------|-------------|
| [Setup] | [Payoff] | [When] |

### Foreshadowing Plan
[Elements planted early for later payoff]

### Ultimate Series Resolution
[How it all ends]
```

### 4. Menu

Display: "**Master series roadmap complete!**

Saved to: {seriesRoadmapFile}

**Select:** [V] View [R] Revise [C] Continue to Editorial Review"

- IF R: Revise roadmap based on feedback
- IF C: Load, read, execute {nextStepFile}
