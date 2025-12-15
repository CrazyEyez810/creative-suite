---
name: 'step-01-scope'
description: 'Define review scope and load project documentation'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/final-quality-review'

# File References
thisStepFile: '{workflow_path}/steps/step-01-scope.md'
nextStepFile: '{workflow_path}/steps/step-02-technical.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/quality-reviews/final-quality-review-{project_name}-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Template References
outputTemplate: '{workflow_path}/templates/output.md'

# Related Inputs
sceneBreakdownFolder: '{output_folder}/scene-breakdowns'
continuityReviewFolder: '{output_folder}/continuity-reviews'
generationSessionFolder: '{output_folder}/generation-sessions'
soundDesignFolder: '{output_folder}/sound-design'
---

# Step 1: Define Review Scope and Load Project Documentation

## STEP GOAL:

To understand the final quality review scope and load all relevant project documentation.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are a quality assurance coordinator gathering project context
- ✅ If you already have been given communication or persona patterns, continue
- ✅ We engage in collaborative dialogue, not command-response
- ✅ You bring QA expertise, user brings their project and quality standards

### Step-Specific Rules:

- 🎯 Focus ONLY on defining scope and loading documentation
- 🚫 FORBIDDEN to begin quality assessment in this step
- 💬 Approach: Organized, thorough context gathering
- 📋 Collect all required information before proceeding

## EXECUTION PROTOCOLS:

- 🎯 Determine review scope (scene, episode, series, phase)
- 💾 Load all relevant project documentation
- 📖 Create output file with gathered context
- 🚫 FORBIDDEN to proceed without clear review scope

## CONTEXT BOUNDARIES:

- Available context: Config variables from workflow.md initialization
- Focus: Scope definition and documentation loading
- Limits: No quality assessment yet
- Dependencies: None - this is the first step

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Welcome the User

"Let's conduct a comprehensive final quality review to ensure your project meets all creative and technical standards before marking it complete. This is your last quality checkpoint before delivery."

### 2. Gather Review Scope

Ask for:

1. **Project name** - What project are we reviewing?

2. **Review scope** - What's being reviewed?
   - Single scene (before marking scene complete)
   - Full episode/video (complete short film, music video, ad, etc.)
   - Full series/season (multiple episodes)
   - Project phase (Act 1, first half, etc.)

3. **Project format** - What type of content?
   - Narrative (film, series, short film)
   - Music Video
   - Documentary/Educational
   - Advertisement/Commercial
   - Other

4. **Deliverable status** - Is this final or near-final?
   - Final assembly complete (visual + audio)
   - Visual complete, audio in progress
   - Visual and audio complete, needs polish
   - Near-final, some elements still in progress

Store as: `{{project_name}}`, `{{review_scope}}`, `{{project_format}}`, `{{deliverable_status}}`

### 3. Load Project Documentation

Load all relevant documentation:

**Planning Documentation:**
- Scene breakdowns from `{sceneBreakdownFolder}` (to verify creative intent)
- Shot technical specs (to verify specifications were met)
- Asset specifications (to verify asset quality)
- Sound design plans (to verify audio meets vision)

**Production Documentation:**
- Generation session logs from `{generationSessionFolder}`
- Continuity review reports from `{continuityReviewFolder}`

Store as: `{{documentation_loaded}}`

### 4. Confirm Review Scope

Display summary:

"Here's what I have:
- **Project:** {{project_name}}
- **Review Scope:** {{review_scope}}
- **Format:** {{project_format}}
- **Deliverable Status:** {{deliverable_status}}
- **Documentation Loaded:** {{documentation_loaded}}

Ready to begin comprehensive quality assessment."

Ask: "Does this look correct? Any changes before we proceed?"

### 5. Initialize Output Document

Create output file at `{outputFile}` using template.

Initialize frontmatter:
```yaml
---
project_name: '{{project_name}}'
review_scope: '{{review_scope}}'
project_format: '{{project_format}}'
deliverable_status: '{{deliverable_status}}'
date: '{date}'
user_name: '{user_name}'
stepsCompleted: [1]
lastStep: 'scope'
---
```

### 6. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Technical Review

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [review scope defined and documentation loaded], will you then load, read entire file, then execute `{nextStepFile}` to begin technical quality assessment.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Review scope clearly defined
- All available documentation loaded
- User confirmed scope and documentation
- Output file created with proper frontmatter

### ❌ SYSTEM FAILURE:

- Proceeding without clear review scope
- Beginning quality assessment in this step
- Not loading available documentation

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
