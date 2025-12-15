---
name: 'step-05-outline'
description: 'Create story structure and outline with plot-architect agent'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-greenfield'
thisStepFile: '{workflow_path}/steps/step-05-outline.md'
nextStepFile: '{workflow_path}/steps/step-06-draft.md'

conceptBriefFile: '{outlines_folder}/{project_name}/concept-brief.md'
worldGuideFile: '{worldbuilding_folder}/{project_name}/world-guide.md'
charactersFile: '{characters_folder}/{project_name}/characters.md'
outlineFile: '{outlines_folder}/{project_name}/story-outline.md'
plotArchitectAgent: '{project-root}/.bmad/cw/agents/plot-architect.md'
---

# Step 5: Story Structure & Outline

## STEP GOAL:

Collaborate with plot-architect to create detailed story outline with structure, chapters, and scenes.

## Sequence of Instructions

### 1. Review and Introduce

Read all Phase 1 materials. Invoke plot-architect agent.

Display: "**Phase 2: OUTLINING - Story Structure Analysis**"

### 2. Structure Selection

"Which structure?
1. Three-Act (Classic)
2. Hero's Journey
3. Save the Cat
4. Seven-Point
5. Custom

Choice [1-5]:"

### 3. Outline Development

Develop:
1. Story structure type
2. Act summaries
3. Major plot points
4. Chapter breakdown
5. Scene list per chapter
6. Character arc milestones
7. Thematic progression
8. Word count distribution

### 4. Generate Outline

Save to {outlineFile}:

```markdown
---
title: "{project_name} - Story Outline"
type: outline
workflow: novel-greenfield
stepsCompleted: ['step-01-setup', 'step-02-premise', 'step-03-world', 'step-04-characters', 'step-05-outline']
---

# Story Outline: {project_name}

## Structure Type
[Selected]

## Act Structure
[Act summaries]

## Major Plot Points
[Key beats]

## Chapter Breakdown
[Chapter-by-chapter with scenes]

## Character Arc Milestones
[Growth mapped to chapters]

## Word Distribution
[Estimates per section]
```

### 5. Menu

Display: "**Phase 2 Complete!** Outline ready for drafting.

**Select:** [A] Advanced Elicitation [P] Party Mode [R] Revise [C] Continue to Drafting"

- IF C: Load, read, execute {nextStepFile}

## 🚨 SUCCESS: Complete outline saved. FAILURE: Incomplete structure.
