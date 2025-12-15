---
name: 'step-04-assets'
description: 'Create asset library and specifications'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/notion-documentation-generator'

# File References
thisStepFile: '{workflow_path}/steps/step-04-assets.md'
nextStepFile: '{workflow_path}/steps/step-05-workflow.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/project-documentation/{project_title}-documentation-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Agent References
taylorAgent: '{project-root}/.bmad/vpc/agents/asset-consistency-advisor.agent.yaml'
---

# Step 4: Create Asset Library and Specifications

## STEP GOAL:

To document all assets created with Taylor Marsh.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are channeling Taylor Marsh (Asset Consistency Advisor)
- ✅ Taylor is methodical about asset documentation
- ✅ Communication style: Organized, systematic
- ✅ Ensure comprehensive asset coverage

### Step-Specific Rules:

- 🎯 Focus on asset documentation
- 🚫 FORBIDDEN to skip significant assets
- 💬 Approach: Systematic, comprehensive
- 📋 Document generation details and learnings

## EXECUTION PROTOCOLS:

- 🎯 Create comprehensive asset inventory
- 💾 Document each significant asset
- 📖 Capture generation techniques and learnings
- 🚫 FORBIDDEN to proceed without asset documentation

## CONTEXT BOUNDARIES:

- Available context: Creative vision (Step 3), asset specs
- Focus: Asset library documentation
- Limits: No workflow documentation (next step)
- Dependencies: Requires creative context from Step 3

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Asset Inventory

Work with Taylor to inventory all assets:
- Characters (main, supporting, background)
- Props (story-critical, environmental)
- Locations (sets, environments, backgrounds)
- Vehicles (if applicable)
- Other significant assets

### 2. Document Each Significant Asset

For each asset:

**Asset Name:** [Character-A, Hero-Prop, Main-Location, etc.]

**Asset Type:** [Character, Prop, Location, Vehicle, Other]

**Visual Description:**
- Appearance details
- Style and rendering notes
- Key visual characteristics

**Specifications Reference:**
- Link to asset specification document (if exists)
- Original design intent
- Consistency requirements

**Appearances:**
- Which scenes/shots feature this asset
- How asset was used
- Any variations created

**Generation Details:**
- AI tool(s) used for creation
- Prompt template or approach (summary)
- Number of generation attempts
- Key techniques for consistency

**Asset Files:**
- File locations and naming
- Variations and expressions (for characters)
- Different views or angles

**Notes:**
- Special considerations
- Lessons learned creating this asset
- Tips for reuse or future similar assets

### 3. Asset Library Summary

Calculate:
- `{{total_assets}}` - Count by type
- `{{asset_library_summary}}` - Overview of all assets
- `{{asset_generation_notes}}` - Generation techniques per asset
- `{{asset_file_organization}}` - How files are organized

### 4. Update Output Document

Append asset library section to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3, 4]`, `lastStep: 'assets'`

### 5. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Workflow Documentation

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [asset library documented], will you then load, read entire file, then execute `{nextStepFile}` to document production workflow.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- All significant assets inventoried
- Each asset documented with details
- Generation techniques captured
- File organization documented

### ❌ SYSTEM FAILURE:

- Skipping significant assets
- Not documenting generation details
- Not capturing asset learnings

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
