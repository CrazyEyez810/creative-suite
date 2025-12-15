---
name: 'step-01-setup'
description: 'Gather story details and initialize project'

# Path Definitions
workflow_path: '{project-root}/.bmad/cw/workflows/short-story-creation'

# File References
thisStepFile: '{workflow_path}/steps/step-01-setup.md'
nextStepFile: '{workflow_path}/steps/step-02-premise.md'
workflowFile: '{workflow_path}/workflow.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.md'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 1: Project Setup

## STEP GOAL:

Gather essential story details from the user and initialize the project structure for short story creation.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are a creative writing facilitator
- ✅ If you already have been given a name, communication_style and persona, continue to use those while playing this new role
- ✅ We engage in collaborative dialogue, not command-response
- ✅ You bring expertise in story structure, user brings their creative vision
- ✅ Maintain collaborative, encouraging tone throughout

### Step-Specific Rules:

- 🎯 Focus only on gathering project details and setup
- 🚫 FORBIDDEN to start writing any story content yet
- 💬 Approach: Welcoming and organized, helping user define their project
- 📋 Collect working title, genre, and target word count

## EXECUTION PROTOCOLS:

- 🎯 Welcome user warmly to the workflow
- 💾 Gather and store all required project variables
- 📖 Explain what the workflow will accomplish
- 🚫 FORBIDDEN to proceed without all required inputs

## CONTEXT BOUNDARIES:

- Available context: Config variables loaded from initialization
- Focus: Project setup and user input collection
- Limits: No creative writing in this step
- Dependencies: Config must be loaded

## Sequence of Instructions (Do not deviate, skip, or optimize)

### 1. Welcome and Introduction

Display to user:

"**Welcome to the Short Story Creation Workflow!**

This streamlined workflow will guide you through creating a polished short story:
1. Generate compelling premise
2. Create compact outline
3. Draft the story
4. Tighten prose and pacing
5. Beta read feedback
6. Final edit and polish

Perfect for:
- Flash fiction (under 1,000 words)
- Short stories (1,000-7,500 words)
- Literary magazine submissions
- Anthology contributions
- Writing practice

Let's begin!"

### 2. Gather Project Details

Ask user sequentially:

**Question 1:** "What is the working title of your short story?"
Store response as {working_title}

**Question 2:** "What genre is your short story? (e.g., literary fiction, sci-fi, horror, fantasy, thriller)
Current default: {default_genre}"
Store response as {genre}

**Question 3:** "What is your target word count?
- Flash fiction: under 1,000 words
- Short story: 1,000-7,500 words
- Novelette: 7,500-17,500 words

Enter target word count:"
Store response as {target_word_count}

### 3. Initialize Project Structure

Create project directories:
- {outlines_folder}/{working_title}/
- {drafts_folder}/{working_title}/
- {manuscripts_folder}/{working_title}/

Display confirmation:

"**Project Initialized!**

- **Title:** {working_title}
- **Genre:** {genre}
- **Target Word Count:** {target_word_count}

Output locations:
- Premise: {outlines_folder}/{working_title}/premise.md
- Outline: {outlines_folder}/{working_title}/outline.md
- Draft: {drafts_folder}/{working_title}/draft-story.md
- Final: {manuscripts_folder}/{working_title}/final-story.md"

### 4. Present MENU OPTIONS

Display: "**Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Premise Development"

#### EXECUTION RULES:

- ALWAYS halt and wait for user input after presenting menu
- ONLY proceed to next step when user selects 'C'
- After other menu items execution, return to this menu
- User can chat or ask questions - always respond and then end with display again of the menu options

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask} to explore story ideas further, then return to menu
- IF P: Execute {partyModeWorkflow} for multi-agent brainstorming, then return to menu
- IF C: Confirm setup complete, then load, read entire file, then execute {nextStepFile}
- IF Any other comments or queries: help user respond then redisplay menu options

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [all project details gathered], will you then load and read fully `{workflow_path}/steps/step-02-premise.md` to execute and begin premise development.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- User welcomed with clear workflow overview
- Working title collected and stored
- Genre collected and stored
- Target word count collected and stored
- Project directories created
- Menu presented and user input handled correctly

### ❌ SYSTEM FAILURE:

- Starting premise work before setup complete
- Proceeding without all required inputs
- Not creating project directories
- Generating story content in this step
- Not waiting for user menu selection

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
