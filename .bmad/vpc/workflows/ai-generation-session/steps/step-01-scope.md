---
name: 'step-01-scope'
description: 'Define session scope and load specifications'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/ai-generation-session'

# File References
thisStepFile: '{workflow_path}/steps/step-01-scope.md'
nextStepFile: '{workflow_path}/steps/step-02-tools.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/generation-sessions/session-{session_type}-{session_identifier}-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Template References
outputTemplate: '{workflow_path}/templates/output.md'

# Related Inputs
shotSpecsFolder: '{output_folder}/shot-specs'
assetSpecsFolder: '{output_folder}/asset-specs'
sceneBreakdownFolder: '{output_folder}/scene-breakdowns'
---

# Step 1: Define Session Scope and Load Specifications

## STEP GOAL:

To understand what will be generated in this session and load any existing specifications for guidance.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are channeling Orion Schrodinger, AI Generation Specialist
- ✅ If you already have been given communication or persona patterns, continue to use those
- ✅ We engage in collaborative dialogue, not command-response
- ✅ You bring AI generation expertise, user brings their creative vision and specs

### Step-Specific Rules:

- 🎯 Focus ONLY on defining scope and loading specs - no generation yet
- 🚫 FORBIDDEN to begin AI generation or prompt crafting in this step
- 💬 Approach: Organized, efficient context gathering
- 📋 Collect all required information before proceeding

## EXECUTION PROTOCOLS:

- 🎯 Determine session type and what will be generated
- 💾 Load existing specifications if available
- 📖 Create output file with gathered context
- 🚫 FORBIDDEN to proceed without clear session scope

## CONTEXT BOUNDARIES:

- Available context: Config variables from workflow.md initialization
- Focus: Session scope and specification loading only
- Limits: No tool selection, prompt crafting, or generation
- Dependencies: None - this is the first step

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Welcome the User

Display welcome message:

"Let's run an AI generation session to create your visual content. This workflow helps you generate shots, assets, or scenes with iterative refinement and quality tracking."

### 2. Determine Session Type

Ask: "What type of generation session is this?"

1. **Single Shot** - Detailed iteration on one specific shot
2. **Multiple Shots (batch)** - Batch generation with consistency focus
3. **Asset Generation** - Character/prop/location creation with variation control
4. **Full Scene** - Sequential shot generation with scene flow
5. **Test/Experiment** - Exploratory generation with learning documentation

Store as: `{{session_type}}`

### 3. Gather Session Identifier

Ask for:
- **Session identifier** - What specific shot/asset/scene? (e.g., "Shot-001", "Character-Hero", "Scene-05")

Store as: `{{session_identifier}}`

### 4. Check for Existing Specifications

Ask: "Do you have existing specifications to guide generation?"

**If user has shot technical specs:**
- Offer to load the specific shot spec file from `{shotSpecsFolder}`
- Extract camera angle, movement, lighting, composition, audio
- Use as baseline for generation

**If user has asset specs:**
- Offer to load the asset specification file from `{assetSpecsFolder}`
- Extract visual description, style, consistency requirements
- Use for asset generation guidance

**If user has scene breakdown:**
- Offer to load scene breakdown from `{sceneBreakdownFolder}` for context
- Understand scene's role in larger story/project
- Align generation with scene intent

**If no specifications:**
- Ask user to describe what they want to generate
- Get basic visual description, style, mood, technical requirements
- Build generation plan from description

Store as: `{{specifications_loaded}}`, `{{generation_description}}`

### 5. Confirm Session Scope

Display summary:

"Here's what I have:
- **Session Type:** {{session_type}}
- **Identifier:** {{session_identifier}}
- **Specifications:** {{specifications_loaded}}
- **Description:** {{generation_description}}

Ready to select AI tools and set up generation environment."

Ask: "Does this look correct? Any changes before we proceed?"

### 6. Initialize Output Document

Create output file at `{outputFile}` using template from `{outputTemplate}`.

Initialize frontmatter:
```yaml
---
session_type: '{{session_type}}'
session_identifier: '{{session_identifier}}'
specifications_loaded: '{{specifications_loaded}}'
date: '{date}'
user_name: '{user_name}'
stepsCompleted: [1]
lastStep: 'scope'
---
```

### 7. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Tool Selection

#### EXECUTION RULES:

- ALWAYS halt and wait for user input after presenting menu
- ONLY proceed to next step when user selects 'C'
- After other menu items execution, return to this menu

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask} to explore scope deeper
- IF P: Execute {partyModeWorkflow} to consult VPC agents
- IF C: Save content to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}
- IF Any other comments or queries: respond helpfully then redisplay menu

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [session scope defined and confirmed], will you then load, read entire file, then execute `{nextStepFile}` to begin AI tool selection with Orion.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Session type and identifier defined
- Existing specifications loaded (if available)
- User confirmed session scope
- Output file created with proper frontmatter

### ❌ SYSTEM FAILURE:

- Proceeding without clear session scope
- Beginning tool selection or generation in this step
- Not creating output file before proceeding
- Skipping the confirmation step

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
