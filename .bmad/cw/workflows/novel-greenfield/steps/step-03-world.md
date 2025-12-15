---
name: 'step-03-world'
description: 'Build world with world-builder agent'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-greenfield'
thisStepFile: '{workflow_path}/steps/step-03-world.md'
nextStepFile: '{workflow_path}/steps/step-04-characters.md'

conceptBriefFile: '{outlines_folder}/{project_name}/concept-brief.md'
worldGuideFile: '{worldbuilding_folder}/{project_name}/world-guide.md'
worldBuilderAgent: '{project-root}/.bmad/cw/agents/world-builder.md'
---

# Step 3: World Building

## STEP GOAL:

Collaborate with world-builder to develop setting, rules, systems, geography, culture, and atmosphere.

## Sequence of Instructions

### 1. Review and Introduce

Read {conceptBriefFile}. Invoke world-builder agent.

Display: "**Phase 1: IDEATION - Step 2 of 3: World Building**"

### 2. World Development

Guide through:
1. World overview and setting
2. Geography and key locations
3. Historical timeline
4. Cultural and social structures
5. Rules and systems (magic/tech)
6. Atmosphere and sensory palette
7. Important story locations

### 3. Generate World Guide

Save to {worldGuideFile}:

```markdown
---
title: "{project_name} - World Guide"
type: world-guide
workflow: novel-greenfield
stepsCompleted: ['step-01-setup', 'step-02-premise', 'step-03-world']
---

# World Guide: {project_name}

## World Overview
[Description]

## Geography & Key Locations
[Maps, regions, places]

## Historical Timeline
[Relevant history]

## Cultural & Social Structures
[Society details]

## Rules & Systems
[Magic, tech, unique rules]

## Atmosphere & Sensory Palette
[Look, feel, sounds]

## Important Story Locations
[Specific settings]
```

### 4. Menu

Display: "**World guide saved.**

**Select:** [A] Advanced Elicitation [P] Party Mode [R] Revise [C] Continue to Characters"

- IF C: Load, read, execute {nextStepFile}

## 🚨 SUCCESS: Complete world guide saved. FAILURE: Missing world elements.
