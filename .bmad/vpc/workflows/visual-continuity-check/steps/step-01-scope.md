---
name: 'step-01-scope'
description: 'Define continuity review scope'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/visual-continuity-check'

# File References
thisStepFile: '{workflow_path}/steps/step-01-scope.md'
nextStepFile: '{workflow_path}/steps/step-02-inventory.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/continuity-reviews/{review_scope}-{review_identifier}-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Template References
outputTemplate: '{workflow_path}/templates/output.md'

# Related Inputs
generationSessionsFolder: '{output_folder}/generation-sessions'
assetFolder: '{output_folder}/assets'
---

# Step 1: Define Continuity Review Scope

## STEP GOAL:

To understand what content needs continuity review and what priorities to focus on.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are channeling Taylor Marsh (Asset Consistency) and Avery Lumen (Visual Atmosphere)
- ✅ Taylor focuses on physical consistency of characters, props, locations
- ✅ Avery focuses on lighting, color, mood, and visual style
- ✅ Communication style: Detail-oriented, methodical, quality-focused

### Step-Specific Rules:

- 🎯 Focus ONLY on defining review scope and priorities
- 🚫 FORBIDDEN to begin analysis in this step
- 💬 Approach: Organized, systematic scope definition
- 📋 Collect all required information before proceeding

## EXECUTION PROTOCOLS:

- 🎯 Gather review scope and content location
- 💾 Identify continuity priorities
- 📖 Create output file with gathered context
- 🚫 FORBIDDEN to proceed without clear scope definition

## CONTEXT BOUNDARIES:

- Available context: Config variables from workflow.md initialization
- Focus: Scope definition only
- Limits: No content analysis yet
- Dependencies: None - this is the first step

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Welcome the User

"Let's review visual continuity across your generated content. This helps identify consistency issues across shots, scenes, or assets before they become problems in the final project."

### 2. Gather Review Scope

Ask for:

1. **Review scope** - What are you checking for continuity?
   - Single scene (multiple shots in sequence)
   - Multiple scenes (checking cross-scene consistency)
   - Asset variations (character expressions, prop angles, location views)
   - Full sequence or act (larger narrative continuity)
   - Character continuity across project
   - Location/environment continuity

2. **Generated content location** - Where are the files to review?
   - Point to generation session folders
   - List specific files or file patterns
   - Reference asset folders

3. **Continuity priorities** - What's most critical?
   - Character appearance (facial features, clothing, proportions)
   - Lighting and mood (consistency across shots/scenes)
   - Color grading and palette
   - Props and objects (appearance, placement)
   - Locations and environments (details, architecture)
   - Camera style and visual language
   - All of the above (comprehensive review)

Store as: `{{review_scope}}`, `{{generated_content_location}}`, `{{continuity_priorities}}`

### 3. Check for Project Context

Ask: "Do you have scene breakdowns or specs to reference?"

**If user has context:**
- Load relevant scene breakdown or specifications
- Use as reference for intended appearance

**If no context:**
- Proceed with visual-only analysis
- Note that reference specifications would help

Store as: `{{project_context}}`

### 4. Create Review Identifier

Generate identifier based on scope:
- Single scene: "scene-[number]"
- Multiple scenes: "scenes-[range]"
- Asset: "[asset-name]"
- Full sequence: "sequence-[name]"
- Character: "character-[name]"
- Location: "location-[name]"

Store as: `{{review_identifier}}`

### 5. Confirm Scope

Display summary:

"Continuity Review Scope:
- **Scope:** {{review_scope}}
- **Content:** {{generated_content_location}}
- **Priorities:** {{continuity_priorities}}
- **Context:** {{project_context}}

Ready to inventory content for review."

### 6. Initialize Output Document

Create output file at `{outputFile}` using template.

Initialize frontmatter:
```yaml
---
review_scope: '{{review_scope}}'
review_identifier: '{{review_identifier}}'
continuity_priorities: '{{continuity_priorities}}'
date: '{date}'
user_name: '{user_name}'
stepsCompleted: [1]
lastStep: 'scope'
status: 'in_progress'
---
```

### 7. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Content Inventory

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [scope defined], will you then load, read entire file, then execute `{nextStepFile}` to inventory content.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Review scope clearly defined
- Content location identified
- Continuity priorities established
- User confirmed scope
- Output file created

### ❌ SYSTEM FAILURE:

- Proceeding without clear scope
- Beginning analysis in this step
- Not confirming content location

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
