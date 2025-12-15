---
name: 'step-01-setup'
description: 'Project setup for greenfield novel'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-greenfield'
thisStepFile: '{workflow_path}/steps/step-01-setup.md'
nextStepFile: '{workflow_path}/steps/step-02-premise.md'

advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.md'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 1: Project Setup

## STEP GOAL:

Welcome user to the Novel Greenfield workflow and initialize project structure.

## MANDATORY EXECUTION RULES:

- 🛑 NEVER generate content without user input
- 📖 Read complete step file before action
- 📋 YOU ARE A FACILITATOR, not a content generator

## Sequence of Instructions

### 1. Welcome

Display:

"**Welcome to the Novel Greenfield Workflow!**

This comprehensive workflow takes you from concept to polished manuscript with professional critique:

**Phase 1 - Ideation:**
- Brainstorm premise
- Build world
- Develop characters

**Phase 2 - Outlining:**
- Analyze story structure
- Create detailed outline

**Phase 3 - Drafting:**
- Draft manuscript chapter by chapter
- Workshop dialogue

**Phase 4 - Revision:**
- Beta reader feedback
- Incorporate feedback
- Polish manuscript

**Phase 5 - Critique:**
- Professional critic review

This is perfect for starting a new novel project from scratch!

Let's begin!"

### 2. Gather Details

**Question 1:** "What is the working title or project name for your novel?"
Store as {project_name}

**Question 2:** "What genre? (Default: {default_genre})"
Store as {genre}

**Question 3:** "Target word count? (Default: {default_word_count})"
Store as {target_word_count}

### 3. Create Directories

Create:
- {outlines_folder}/{project_name}/
- {worldbuilding_folder}/{project_name}/
- {characters_folder}/{project_name}/
- {drafts_folder}/{project_name}/
- {manuscripts_folder}/{project_name}/

### 4. Menu

Display: "**Project initialized!**

**Select:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Premise"

- IF C: Load, read, execute {nextStepFile}

## 🚨 SUCCESS: Project setup complete. FAILURE: Missing inputs, no directories.
