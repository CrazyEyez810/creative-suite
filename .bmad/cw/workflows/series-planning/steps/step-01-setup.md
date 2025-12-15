---
name: 'step-01-setup'
description: 'Gather series details and setup'

workflow_path: '{project-root}/.bmad/cw/workflows/series-planning'
thisStepFile: '{workflow_path}/steps/step-01-setup.md'
nextStepFile: '{workflow_path}/steps/step-02-high-concept.md'
---

# Step 1: Project Setup

## STEP GOAL:

Gather series details and create project structure.

## Sequence of Instructions

### 1. Welcome

Display: "**Welcome to the Series Planning Workflow, {user_name}!**

This workflow will help you plan a multi-installment narrative series:
1. Define series high concept
2. Build comprehensive series bible
3. Map long-arc character development
4. Plot individual installment overviews
5. Genre and market alignment
6. Compile master series roadmap

This is perfect for:
- Multi-book novel series
- TV series (multiple seasons)
- Web serial fiction
- Episodic content

Let's begin!"

### 2. Gather Series Information

Ask and store:
1. "What is the title of your series?" → {series_title}
2. "What genre is your series? (e.g., epic fantasy, sci-fi space opera, thriller, urban fantasy)" → {genre}
3. "What format will this series take?
   1. Book series (novels)
   2. TV series (seasons/episodes)
   3. Web serial (chapters/installments)
   4. Other" → {format_type}
4. "How many installments are you planning? (e.g., 3 books, 5 seasons, 50 episodes)" → {num_installments}

### 3. Create Project Directories

Create:
- {outlines_folder}/{series_title}/
- {worldbuilding_folder}/{series_title}/
- {characters_folder}/{series_title}/

### 4. Menu

Display: "**Series setup complete!**

**Series:** {series_title}
**Genre:** {genre}
**Format:** {format_type}
**Installments:** {num_installments}

**Select:** [C] Continue to High Concept"

- IF C: Load, read, execute {nextStepFile}
