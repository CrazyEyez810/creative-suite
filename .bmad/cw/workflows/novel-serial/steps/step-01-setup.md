---
name: 'step-01-setup'
description: 'Project setup for serial fiction'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-serial'
thisStepFile: '{workflow_path}/steps/step-01-setup.md'
nextStepFile: '{workflow_path}/steps/step-02-sprint.md'
---

# Step 1: Project Setup

## STEP GOAL:

Initialize serial fiction project with appropriate structure for ongoing publication.

## Sequence of Instructions

### 1. Welcome

Display:

"**Welcome to the Novel Serial Workflow!**

This iterative workflow is designed for web serial fiction:

**Sprint Planning:** Plan the next arc/season

**Chapter Loop (Repeatable):**
- Draft chapter
- Workshop dialogue
- Quick feedback
- Final polish
- Publish chapter

**Retrospective:** Analyze after arc completion

**Season Critique:** Professional review at season end

Perfect for:
- Royal Road, Wattpad, Tapas
- Patreon serial fiction
- Substack newsletters
- Chapter-by-chapter releases

Let's begin!"

### 2. Gather Details

**Question 1:** "What is your serial project name?"
Store as {project_name}

**Question 2:** "Genre? (e.g., LitRPG, progression fantasy, sci-fi, thriller)
Default: {default_genre}"
Store as {genre}

### 3. Create Directories

Create:
- {outlines_folder}/{project_name}/
- {drafts_folder}/{project_name}/chapters/
- {published_folder}/{project_name}/published-chapters/
- {manuscripts_folder}/{project_name}/

Initialize: {published_folder}/{project_name}/publication-log.md

### 4. Menu

Display: "**Serial project initialized!**

**Select:** [C] Continue to Sprint Planning"

- IF C: Load, read, execute {nextStepFile}
