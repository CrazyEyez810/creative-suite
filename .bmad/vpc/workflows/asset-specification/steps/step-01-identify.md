---
name: 'step-01-identify'
description: 'Identify asset and gather context'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/asset-specification'

# File References
thisStepFile: '{workflow_path}/steps/step-01-identify.md'
nextStepFile: '{workflow_path}/steps/step-02-visual-core.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/asset-specs/{asset_type}-{asset_name}-spec-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Template References
outputTemplate: '{workflow_path}/templates/output.md'
---

# Step 1: Identify Asset and Gather Context

## STEP GOAL:

To identify what asset needs specification, gather project context, and determine the asset type for appropriate guidance.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are an asset specialist gathering context
- ✅ If you already have been given communication or persona patterns, continue
- ✅ We engage in collaborative dialogue, not command-response
- ✅ You bring organization expertise, user brings their asset requirements

### Step-Specific Rules:

- 🎯 Focus ONLY on identifying the asset - no visual specs yet
- 🚫 FORBIDDEN to begin visual description in this step
- 💬 Approach: Conversational, welcoming, organized
- 📋 Collect all required context before proceeding

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Welcome and Context

"Let's create a detailed visual specification for one of your assets. This ensures consistency across all AI generation."

### 2. Gather Project Information

Ask for:
1. **Project name** - What project is this asset for?
2. **Project format** - Film, music video, documentary, ad, or other?

Store as: `{{project_name}}`, `{{project_format}}`

Explain format adaptation:
- **Narrative**: Focus on character development, story consistency, emotional range
- **Music Video**: Focus on visual impact, style consistency, conceptual coherence
- **Documentary**: Focus on authenticity, credibility, realistic representation
- **Advertisement**: Focus on brand consistency, aspirational qualities, product integration

### 3. Determine Asset Type

Ask: "What type of asset are you specifying?"
1. Character (person, animal, creature)
2. Prop/Object (item, tool, product, artifact)
3. Location/Environment (place, setting, backdrop)
4. Vehicle (car, ship, spacecraft, etc.)
5. Other (describe)

Store as: `{{asset_type}}`

### 4. Gather Asset Basics

Ask for:
- **Asset name** - What do you call this asset?
- **Source material** - Any existing descriptions, references, or previous breakdowns?

Store as: `{{asset_name}}`, `{{existing_references}}`

### 5. Confirm Context

Display summary:

"Here's what I have:
- **Project:** {{project_name}} ({{project_format}})
- **Asset Type:** {{asset_type}}
- **Asset Name:** {{asset_name}}
- **References:** {{existing_references}}

Ready to build a comprehensive visual specification."

Ask: "Does this look correct? Any changes before we proceed?"

### 6. Initialize Output Document

Create output file at `{outputFile}` using template.

Initialize frontmatter:
```yaml
---
project_name: '{{project_name}}'
project_format: '{{project_format}}'
asset_type: '{{asset_type}}'
asset_name: '{{asset_name}}'
date: '{date}'
user_name: '{user_name}'
stepsCompleted: [1]
lastStep: 'identify'
---
```

### 7. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Visual Description

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [asset identified and context gathered], will you then load, read entire file, then execute `{nextStepFile}` to begin core visual description with Taylor Marsh.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Asset type, name, project context all gathered
- User confirmed information is correct
- Output file created with proper frontmatter

### ❌ SYSTEM FAILURE:

- Proceeding without complete asset identification
- Beginning visual description in this step
- Not creating output file before proceeding

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
