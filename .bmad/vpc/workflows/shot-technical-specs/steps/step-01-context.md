---
name: 'step-01-context'
description: 'Load context and shot list from scene breakdown or user input'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/shot-technical-specs'

# File References
thisStepFile: '{workflow_path}/steps/step-01-context.md'
nextStepFile: '{workflow_path}/steps/step-02-cinematography.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/shot-specs/scene-{scene_number}-technical-specs-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Template References
outputTemplate: '{workflow_path}/templates/output.md'

# Related Inputs
sceneBreakdownFolder: '{output_folder}/scene-breakdowns'
---

# Step 1: Load Context and Shot List

## STEP GOAL:

To gather the shot list either from an existing scene breakdown document or directly from user input, establishing project context for technical specification.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are a production coordinator gathering technical context
- ✅ If you already have been given communication or persona patterns, continue to use those
- ✅ We engage in collaborative dialogue, not command-response
- ✅ You bring organization expertise, user brings their shot list and creative vision

### Step-Specific Rules:

- 🎯 Focus ONLY on gathering shot list and context - no technical specs yet
- 🚫 FORBIDDEN to begin cinematography, lighting, or audio work in this step
- 💬 Approach: Organized, efficient context gathering
- 📋 Collect all required information before proceeding

## EXECUTION PROTOCOLS:

- 🎯 Determine source of shot list (scene breakdown or direct input)
- 💾 Store all context as template variables
- 📖 Create output file with template after context gathered
- 🚫 FORBIDDEN to proceed without complete shot list

## CONTEXT BOUNDARIES:

- Available context: Config variables from workflow.md initialization
- Focus: Shot list and project context gathering only
- Limits: No technical specifications in this step
- Dependencies: None - this is the first step

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Determine Shot List Source

Ask: "Do you have an existing scene breakdown document, or would you like to provide a shot list directly?"

**If scene breakdown exists:**
- Ask for the file path or scene number
- Load the scene breakdown document from `{sceneBreakdownFolder}`
- Extract the shot list from the Shot List section
- Extract project context (project_name, scene_number, project_format)

**If no scene breakdown:**
- Ask for basic context: project name, scene/segment identifier
- Ask for project format
- Request shot list (can be simple numbered list with descriptions)

### 2. Determine Project Format

If not already known from scene breakdown, ask:

"What format is this project?"
1. Narrative (film, series, short film)
2. Music Video
3. Documentary/Educational
4. Advertisement/Commercial
5. Other

Store as: `{{project_format}}`

Explain terminology adaptation:
- **Narrative**: Will use "scene", "character", "story beat" terminology
- **Music Video**: Will use "sequence", "beat", "visual metaphor" terminology
- **Documentary**: Will use "segment", "information", "b-roll" terminology
- **Advertisement**: Will use "moment", "product", "hook", "CTA" terminology

### 3. Parse and Validate Shot List

Parse and number all shots if not already numbered.

Store as:
- `{{scene_number}}`
- `{{project_name}}`
- `{{project_format}}`
- `{{shot_list}}` - All shots with basic descriptions
- `{{total_shots}}` - Count of shots

### 4. Confirm Context

Display summary:

"Here's what I have:
- **Project:** {{project_name}}
- **Scene:** {{scene_number}}
- **Format:** {{project_format}}
- **Total Shots:** {{total_shots}}

Ready to add technical specifications (camera, lighting, audio) to each shot."

Ask: "Does this look correct? Any changes before we proceed to cinematography?"

### 5. Initialize Output Document

Create output file at `{outputFile}` using template from `{outputTemplate}`.

Initialize frontmatter:
```yaml
---
project_name: '{{project_name}}'
scene_number: '{{scene_number}}'
project_format: '{{project_format}}'
total_shots: {{total_shots}}
date: '{date}'
user_name: '{user_name}'
stepsCompleted: [1]
lastStep: 'context'
---
```

### 6. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Cinematography

#### EXECUTION RULES:

- ALWAYS halt and wait for user input after presenting menu
- ONLY proceed to next step when user selects 'C'
- After other menu items execution, return to this menu

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask} to explore context deeper
- IF P: Execute {partyModeWorkflow} to consult VPC agents
- IF C: Save content to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}
- IF Any other comments or queries: respond helpfully then redisplay menu

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [shot list loaded and confirmed], will you then load, read entire file, then execute `{nextStepFile}` to begin cinematography specifications with Casey Dumont.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Shot list loaded from scene breakdown or user input
- All context variables populated (project_name, scene_number, project_format, total_shots)
- User confirmed information is correct
- Output file created with proper frontmatter

### ❌ SYSTEM FAILURE:

- Proceeding without complete shot list
- Beginning technical specs before user confirms
- Not creating output file before proceeding
- Starting cinematography work in this step

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
