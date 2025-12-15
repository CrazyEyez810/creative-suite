---
name: 'step-01-setup'
description: 'Project setup for screenplay'

workflow_path: '{project-root}/.bmad/cw/workflows/screenplay-development'
thisStepFile: '{workflow_path}/steps/step-01-setup.md'
nextStepFile: '{workflow_path}/steps/step-02-logline.md'
---

# Step 1: Project Setup

## STEP GOAL:

Initialize screenplay project with industry-standard structure.

## Sequence of Instructions

### 1. Welcome

Display:

"**Welcome to the Screenplay Development Workflow!**

This workflow guides you through professional screenplay development:

1. Logline and premise
2. Beat sheet (Save the Cat or similar)
3. Prose treatment
4. Character biographies
5. First draft screenplay
6. Dialogue polish
7. Format and technical check
8. Table read feedback
9. Final shooting script

Let's begin!"

### 2. Gather Details

**Question 1:** "What is the working title of your screenplay?"
Store as {working_title}

**Question 2:** "Genre? (action, thriller, comedy, drama, sci-fi, horror)
Default: {default_genre}"
Store as {genre}

**Question 3:** "Target page length? (Standard: 90-120 pages)
Default: 110 pages"
Store as {target_length_pages}

### 3. Create Directories

Create:
- {outlines_folder}/{working_title}/
- {characters_folder}/{working_title}/
- {drafts_folder}/{working_title}/
- {manuscripts_folder}/{working_title}/

### 4. Menu

Display: "**Screenplay project initialized!**

**Select:** [C] Continue to Logline"

- IF C: Load, read, execute {nextStepFile}
