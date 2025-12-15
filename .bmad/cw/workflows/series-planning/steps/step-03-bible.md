---
name: 'step-03-bible'
description: 'Build series bible'

workflow_path: '{project-root}/.bmad/cw/workflows/series-planning'
thisStepFile: '{workflow_path}/steps/step-03-bible.md'
nextStepFile: '{workflow_path}/steps/step-04-character-arcs.md'

highConceptFile: '{outlines_folder}/{series_title}/high-concept.md'
seriesBibleFile: '{worldbuilding_folder}/{series_title}/series-bible.md'
worldBuilderAgent: '{project-root}/.bmad/cw/agents/world-builder.md'
---

# Step 3: Series Bible

## STEP GOAL:

Create comprehensive series bible with world, rules, and consistency guidelines.

## Sequence of Instructions

### 1. Review and Introduce

Read {highConceptFile}. Invoke world-builder agent.

Display: "**Phase 2: Series Bible**

Working with the World Builder to create your comprehensive series bible..."

### 2. Build Series Bible

Develop:
1. World/setting for the entire series
2. Rules, systems, and laws that remain consistent
3. History and lore spanning the series timeline
4. Tone and atmosphere
5. Locations featured across installments
6. Cultural, social, political structures
7. Visual style and aesthetic guidelines
8. Series conventions and rules

### 3. Save Series Bible

Save to {seriesBibleFile}:

```markdown
---
title: "{series_title} - Series Bible"
type: series-bible
workflow: series-planning
stepsCompleted: [... 'step-03-bible']
---

# Series Bible

## World Overview
[Key characteristics of the world]

## Geography & Important Locations
[Major locations across installments]

## History & Timeline
[Series timeline and key historical events]

## Cultural & Societal Structures
[Cultures, societies, organizations]

## Rules & Systems
[Magic, technology, or other systems]

## Tone & Atmosphere
[The overall feel of the series]

## Visual Style Guide
[Aesthetic guidelines]

## Series Conventions
[POV, structure, recurring elements]

## Consistency Guidelines
[Rules to maintain across installments]

## Evolution Across Installments
[How the world changes through the series]
```

### 4. Menu

Display: "**Series bible complete!**

Saved to: {seriesBibleFile}

**Select:** [V] View [R] Revise [C] Continue to Character Arcs"

- IF R: Revise series bible based on feedback
- IF C: Load, read, execute {nextStepFile}
