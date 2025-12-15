---
name: 'step-04-character-arcs'
description: 'Map character arcs across series'

workflow_path: '{project-root}/.bmad/cw/workflows/series-planning'
thisStepFile: '{workflow_path}/steps/step-04-character-arcs.md'
nextStepFile: '{workflow_path}/steps/step-05-installments.md'

highConceptFile: '{outlines_folder}/{series_title}/high-concept.md'
seriesBibleFile: '{worldbuilding_folder}/{series_title}/series-bible.md'
characterArcMapFile: '{characters_folder}/{series_title}/character-arc-map.md'
characterPsychologistAgent: '{project-root}/.bmad/cw/agents/character-psychologist.md'
---

# Step 4: Character Arc Mapping

## STEP GOAL:

Map character development across the entire series, tracking growth and relationships.

## Sequence of Instructions

### 1. Review and Introduce

Read {highConceptFile} and {seriesBibleFile}. Invoke character-psychologist agent.

Display: "**Phase 3: Long-Arc Character Development**

Working with the Character Psychologist to map character development across the series..."

### 2. Map Character Arcs

Develop:
1. Main characters who span multiple installments
2. Multi-installment character arcs
3. Character growth and evolution plans
4. Key relationships and how they change
5. Character state at each major milestone
6. Character introductions and exits
7. Meaningful character development
8. Ensemble balance across installments

### 3. Save Character Arc Map

Save to {characterArcMapFile}:

```markdown
---
title: "{series_title} - Character Arc Map"
type: character-arc-map
workflow: series-planning
stepsCompleted: [... 'step-04-character-arcs']
---

# Character Arc Map

## Main Character Roster
[List of main characters spanning the series]

## Character State at Series Beginning
### [Character Name]
[Initial state, beliefs, situation]

## Arc for Each Installment
### Installment 1
#### [Character Name]
[Arc summary for this installment]

### Installment 2
[Continue for all installments]

## Key Relationship Dynamics
### [Relationship: Character A & Character B]
[Evolution across series]

## Growth Milestones
[Key turning points for character development]

## Character Endings
### [Character Name]
[Where they end up at series conclusion]

## Ensemble Balance Plan
[How characters share focus across installments]

## Character Introduction/Exit Schedule
[When characters enter and leave the series]

## Recurring Character Guidelines
[Rules for consistent portrayal]
```

### 4. Menu

Display: "**Character arc map complete!**

Saved to: {characterArcMapFile}

**Select:** [V] View [R] Revise [C] Continue to Installment Overviews"

- IF R: Revise character arcs based on feedback
- IF C: Load, read, execute {nextStepFile}
