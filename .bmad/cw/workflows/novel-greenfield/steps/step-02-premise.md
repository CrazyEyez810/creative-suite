---
name: 'step-02-premise'
description: 'Brainstorm premise with narrative-designer agent'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-greenfield'
thisStepFile: '{workflow_path}/steps/step-02-premise.md'
nextStepFile: '{workflow_path}/steps/step-03-world.md'

conceptBriefFile: '{outlines_folder}/{project_name}/concept-brief.md'
narrativeDesignerAgent: '{project-root}/.bmad/cw/agents/narrative-designer.md'
---

# Step 2: Premise Brainstorming

## STEP GOAL:

Collaborate with narrative-designer to develop core premise, logline, conflict, and unique selling points.

## Sequence of Instructions

### 1. Introduce

Invoke narrative-designer agent.

Display: "**Phase 1: IDEATION - Step 1 of 3: Premise Brainstorming**"

### 2. Develop Concept

Guide through:
1. Core story idea/concept
2. Genre and target audience
3. Central conflict
4. Protagonist and antagonist
5. What makes this story unique
6. Key story beats
7. Thematic elements
8. Comparable titles

### 3. Generate Concept Brief

Save to {conceptBriefFile}:

```markdown
---
title: "{project_name}"
type: concept-brief
workflow: novel-greenfield
stepsCompleted: ['step-01-setup', 'step-02-premise']
---

# Concept Brief: {project_name}

## Story Parameters
- Working Title: {project_name}
- Genre: {genre}
- Target Word Count: {target_word_count}

## Logline
[One sentence]

## Premise
[2-3 paragraphs]

## Core Conflict
[Description]

## Protagonist Overview
[Character overview]

## Antagonist Overview
[Character overview]

## Unique Selling Points
[What makes it fresh]

## Thematic Elements
[Themes explored]

## Comparable Titles
[Market positioning]
```

### 4. Menu

Display: "**Concept brief saved.**

**Select:** [A] Advanced Elicitation [P] Party Mode [R] Revise [C] Continue to World Building"

- IF C: Load, read, execute {nextStepFile}

## 🚨 SUCCESS: Complete concept brief saved. FAILURE: Missing elements.
