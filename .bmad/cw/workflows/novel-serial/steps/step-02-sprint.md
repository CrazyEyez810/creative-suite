---
name: 'step-02-sprint'
description: 'Sprint/Arc planning'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-serial'
thisStepFile: '{workflow_path}/steps/step-02-sprint.md'
nextStepFile: '{workflow_path}/steps/step-03-chapters.md'

releasePlanFile: '{outlines_folder}/{project_name}/release-plan.md'
plotArchitectAgent: '{project-root}/.bmad/cw/agents/plot-architect.md'
---

# Step 2: Sprint Planning

## STEP GOAL:

Plan the next arc/season with chapter breakdown and release schedule.

## Sequence of Instructions

### 1. Introduce and Check Mode

Invoke plot-architect agent.

"Are you:
1. Starting a new serial (Arc 1)
2. Continuing an existing serial (next arc)

Choice [1/2]:"

### 2. For New Serial (Mode 1)

Guide through:
- Overall series concept
- Main characters
- World basics
- First arc premise
- Target chapter count
- Release schedule

### 3. For Continuing (Mode 2)

Review:
- Previous publication log
- Character states
- World state
- Plot threads
- Reader feedback from last retro

### 4. Plan Arc

Develop:
1. Arc conflict and stakes
2. Major story beats
3. Chapter count
4. Chapter summaries
5. Cliffhanger/hook strategy
6. Release schedule

### 5. Save Release Plan

Save to {releasePlanFile}:

```markdown
---
title: "{project_name} - Release Plan"
type: release-plan
workflow: novel-serial
arc_number: [X]
chapter_count: [X]
---

# Release Plan - Arc [X]

## Arc Overview
- **Title:** [Arc title]
- **Premise:** [Arc conflict]
- **Chapters:** [count]
- **Release Schedule:** [frequency]

## Story Beats
[Major beats for this arc]

## Chapter Plan

### Chapter 1: [Title]
[Brief summary and hook]

### Chapter 2: [Title]
[Continue...]

## Character Arcs This Arc
[What changes for each character]

## Cliffhanger Strategy
[How to keep readers engaged]
```

### 6. Menu

Display: "**Arc planned!** {chapter_count} chapters ready.

**Select:** [R] Revise [C] Continue to Chapter Loop"

- IF C: Load, read, execute {nextStepFile}
