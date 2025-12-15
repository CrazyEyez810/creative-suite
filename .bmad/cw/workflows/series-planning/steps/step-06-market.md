---
name: 'step-06-market'
description: 'Genre and market alignment'

workflow_path: '{project-root}/.bmad/cw/workflows/series-planning'
thisStepFile: '{workflow_path}/steps/step-06-market.md'
nextStepFile: '{workflow_path}/steps/step-07-roadmap.md'

highConceptFile: '{outlines_folder}/{series_title}/high-concept.md'
installmentOverviewsFile: '{outlines_folder}/{series_title}/installment-overviews.md'
marketPositioningFile: '{outlines_folder}/{series_title}/market-positioning.md'
genreSpecialistAgent: '{project-root}/.bmad/cw/agents/genre-specialist.md'
---

# Step 6: Genre & Market Alignment

## STEP GOAL:

Ensure the series is properly positioned for its target market and genre.

## Sequence of Instructions

### 1. Review and Introduce

Read {highConceptFile} and {installmentOverviewsFile}. Invoke genre-specialist agent.

Display: "**Phase 5: Genre & Market Alignment**

Working with the Genre Specialist to ensure market positioning..."

### 2. Analyze Market Positioning

Evaluate:
1. Genre expectations for series format
2. Comparable successful series
3. Genre tropes being used or subverted
4. Series delivers on genre promises
5. Pacing appropriate for format
6. Commercial viability
7. Target market segments
8. Positioning and marketing angles

### 3. Save Market Positioning

Save to {marketPositioningFile}:

```markdown
---
title: "{series_title} - Market Positioning"
type: market-positioning
workflow: series-planning
stepsCompleted: [... 'step-06-market']
---

# Market Positioning

## Genre Classification
**Primary Genre:** [Genre]
**Subgenres:** [Subgenres]

## Comparable Titles/Series
- [Comparable 1] - [Why it's comparable]
- [Comparable 2] - [Why it's comparable]
- [Comparable 3] - [Why it's comparable]

## Target Audience Demographics
**Age Range:** [Range]
**Primary Readers:** [Description]
**Secondary Markets:** [Other potential audiences]

## Genre Expectations Analysis
### Expected Elements
[What readers of this genre expect]

### How We Deliver
[How the series meets these expectations]

## Tropes Used/Subverted
### Tropes Embraced
- [Trope and how it's used]

### Tropes Subverted
- [Trope and how it's subverted]

## Commercial Viability Assessment
[Analysis of market potential]

## Unique Selling Points
1. [USP 1]
2. [USP 2]
3. [USP 3]

## Series Hooks and Appeal
[What will draw readers/viewers in]

## Publishing/Distribution Strategy
[Recommended approach for release]

## Marketing Positioning
[How to position for maximum impact]
```

### 4. Menu

Display: "**Market positioning complete!**

Saved to: {marketPositioningFile}

**Select:** [V] View [R] Revise [C] Continue to Master Roadmap"

- IF R: Revise market positioning based on feedback
- IF C: Load, read, execute {nextStepFile}
