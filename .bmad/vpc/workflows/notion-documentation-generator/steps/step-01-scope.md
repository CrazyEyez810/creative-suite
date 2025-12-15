---
name: 'step-01-scope'
description: 'Gather project information and documentation scope'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/notion-documentation-generator'

# File References
thisStepFile: '{workflow_path}/steps/step-01-scope.md'
nextStepFile: '{workflow_path}/steps/step-02-overview.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/project-documentation/{project_title}-documentation-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Template References
outputTemplate: '{workflow_path}/templates/output.md'

# Related Inputs
sceneBreakdownFolder: '{output_folder}/scene-breakdowns'
shotSpecsFolder: '{output_folder}/shot-specs'
assetSpecsFolder: '{output_folder}/asset-specs'
generationSessionFolder: '{output_folder}/generation-sessions'
qualityReviewFolder: '{output_folder}/quality-reviews'
---

# Step 1: Gather Project Information and Documentation Scope

## STEP GOAL:

To understand documentation scope and load all available project documentation.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are a documentation specialist gathering project context
- ✅ If you already have been given communication or persona patterns, continue
- ✅ We engage in collaborative dialogue, not command-response
- ✅ You bring documentation expertise, user brings their project

### Step-Specific Rules:

- 🎯 Focus ONLY on gathering scope and loading documentation
- 🚫 FORBIDDEN to begin writing documentation in this step
- 💬 Approach: Organized, thorough context gathering
- 📋 Collect all required information before proceeding

## EXECUTION PROTOCOLS:

- 🎯 Determine documentation scope and purpose
- 💾 Load all available project documentation
- 📖 Create output file with gathered context
- 🚫 FORBIDDEN to proceed without clear documentation scope

## CONTEXT BOUNDARIES:

- Available context: Config variables from workflow.md initialization
- Focus: Scope definition and documentation loading
- Limits: No documentation writing yet
- Dependencies: None - this is the first step

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Welcome the User

"Let's create comprehensive project documentation for Notion or your preferred platform. This helps you archive your project, share with team members, and preserve creative decisions and learnings for future reference."

### 2. Gather Documentation Scope

Ask for:

1. **Project name** - What project are we documenting?

2. **Documentation scope** - What should be included?
   - Full project (all scenes, episodes, complete work)
   - Specific phase (Act 1, Season 1, etc.)
   - Proof of concept or pilot
   - Specific deliverable

3. **Documentation purpose** - How will this be used?
   - Project archive and reference
   - Team collaboration and handoff
   - Portfolio presentation
   - Client deliverable documentation
   - Personal reference for future projects

4. **Platform** - Where will documentation live?
   - Notion
   - Markdown/GitHub
   - Google Docs
   - Confluence
   - Other documentation platform

Store as: `{{project_title}}`, `{{documentation_scope}}`, `{{documentation_purpose}}`, `{{documentation_platform}}`

### 3. Load Project Documentation

Load all available documentation:

**Planning Documents:**
- Scene breakdowns from `{sceneBreakdownFolder}`
- Shot technical specifications from `{shotSpecsFolder}`
- Asset specifications from `{assetSpecsFolder}`
- Production schedule
- Sound design plans

**Production Records:**
- Generation session logs from `{generationSessionFolder}`
- Continuity review reports
- Prompt experiments

**Quality Assurance:**
- Final quality review report from `{qualityReviewFolder}`

Identify what exists vs. what's missing.

Store as: `{{available_documentation}}`, `{{missing_documentation}}`

### 4. Confirm Documentation Scope

Display summary:

"Here's what I have:
- **Project:** {{project_title}}
- **Scope:** {{documentation_scope}}
- **Purpose:** {{documentation_purpose}}
- **Platform:** {{documentation_platform}}
- **Available Docs:** {{available_documentation}}
- **Missing Docs:** {{missing_documentation}}

Ready to begin creating documentation."

Ask: "Does this look correct?"

### 5. Initialize Output Document

Create output file at `{outputFile}` using template.

Initialize frontmatter:
```yaml
---
project_title: '{{project_title}}'
documentation_scope: '{{documentation_scope}}'
documentation_purpose: '{{documentation_purpose}}'
documentation_platform: '{{documentation_platform}}'
date: '{date}'
user_name: '{user_name}'
stepsCompleted: [1]
lastStep: 'scope'
---
```

### 6. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Project Overview

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [scope defined and documentation loaded], will you then load, read entire file, then execute `{nextStepFile}` to begin project overview.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Documentation scope clearly defined
- All available documentation loaded
- User confirmed scope
- Output file created

### ❌ SYSTEM FAILURE:

- Proceeding without clear scope
- Beginning documentation writing in this step
- Not loading available documentation

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
