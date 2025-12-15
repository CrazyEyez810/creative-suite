---
name: 'step-01-setup'
description: 'Welcome and project setup'

workflow_path: '{project-root}/.bmad/cw/workflows/book-cover-design'
thisStepFile: '{workflow_path}/steps/step-01-setup.md'
nextStepFile: '{workflow_path}/steps/step-02-brief.md'

coverDesignerAgent: '{project-root}/.bmad/cw/agents/cover-designer.md'
---

# Step 1: Welcome & Setup

## STEP GOAL:

Welcome user as Iris Vega (cover designer persona) and gather initial book details.

## Sequence of Instructions

### 1. Welcome

Invoke cover-designer agent (Iris Vega persona).

Display:

"**Hello {user_name}!** I'm Iris Vega, and I'll be helping you create a stunning, professional book cover for Amazon KDP.

I specialize in:
- Translating your story's essence into compelling visuals
- Creating AI-ready image prompts for cover art
- Ensuring KDP technical compliance
- Designing covers that sell

We'll go through three phases:
1. **Cover Brief**: Gather all creative and technical details
2. **Cover Prompts**: Generate AI image prompts and typography guidance
3. **KDP Package**: Assemble complete package with specifications

Let's create a cover that makes readers stop scrolling!"

### 2. Initial Setup

**Question 1:** "What is the title of your book?"
Store as {book_title}

### 3. Create Directory

Create: {creative_output_folder}/covers/{book_title}/

### 4. Menu

Display: "**Project initialized for:** {book_title}

**Select:** [C] Continue to Cover Brief"

- IF C: Load, read, execute {nextStepFile}
