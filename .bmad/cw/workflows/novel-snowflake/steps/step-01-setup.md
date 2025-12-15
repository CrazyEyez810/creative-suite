---
name: 'step-01-setup'
description: 'Setup and Snowflake Method introduction'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-snowflake'
thisStepFile: '{workflow_path}/steps/step-01-setup.md'
nextStepFile: '{workflow_path}/steps/step-02-sentence.md'
---

# Step 1: Project Setup & Snowflake Introduction

## STEP GOAL:

Introduce the Snowflake Method and initialize project.

## Sequence of Instructions

### 1. Welcome

Display:

"**Welcome to the Novel Snowflake Workflow!**

This workflow implements Randy Ingermanson's Snowflake Method - a structured approach that starts simple and expands iteratively, like a snowflake growing from a crystal.

**The 10 Snowflake Steps:**
1. One-sentence premise (15 words)
2. Expand to one paragraph (5 sentences)
3. Character summaries
4. Expand to one-page synopsis
5. Deep character development
6. Create scene list
7-8. Expand scenes to full outline
9. Draft the manuscript
10. Polish and revise
+ Professional critique

This method ensures solid foundation before drafting!

Let's begin!"

### 2. Gather Details

**Question 1:** "What is your novel project name?"
Store as {project_name}

**Question 2:** "Genre? (Default: {default_genre})"
Store as {genre}

### 3. Create Directories

Create:
- {outlines_folder}/{project_name}/
- {characters_folder}/{project_name}/
- {drafts_folder}/{project_name}/
- {manuscripts_folder}/{project_name}/

### 4. Menu

Display: "**Ready to begin the Snowflake Method!**

**Select:** [C] Continue to One-Sentence Premise"

- IF C: Load, read, execute {nextStepFile}
