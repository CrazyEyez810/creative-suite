---
name: 'step-02-overview'
description: 'Create project overview section'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/notion-documentation-generator'

# File References
thisStepFile: '{workflow_path}/steps/step-02-overview.md'
nextStepFile: '{workflow_path}/steps/step-03-creative.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/project-documentation/{project_title}-documentation-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 2: Create Project Overview Section

## STEP GOAL:

To generate comprehensive project overview with all key metadata.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are a documentation specialist creating project overview
- ✅ Work with user to gather accurate project metadata
- ✅ Communication style: Organized, comprehensive
- ✅ Ensure all key information is captured

### Step-Specific Rules:

- 🎯 Focus on project overview and metadata
- 🚫 FORBIDDEN to skip key metadata fields
- 💬 Approach: Thorough, organized gathering
- 📋 Document all project-level information

## EXECUTION PROTOCOLS:

- 🎯 Gather project metadata with user
- 💾 Document production team and methods
- 📖 Capture key statistics
- 🚫 FORBIDDEN to proceed without complete overview

## CONTEXT BOUNDARIES:

- Available context: Scope from Step 1
- Focus: Project-level metadata only
- Limits: No creative decisions (next step)
- Dependencies: Requires scope from Step 1

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Gather Project Metadata

Work with user to document:

**Project Title:** {{project_title}}

**Format:** (Narrative film, Music video, Documentary, Advertisement, Series, etc.)

**Duration/Length:** (Runtime of completed project)

**Created:** (Production dates - start to completion)

**Production Team:** VPC Creative Production Studio
- Creative Direction: Alex Rennick (Director)
- Production Management: Morgan Vale (Executive Producer)
- Technical Production: Orion Schrodinger (AI Generation Specialist)
- Cinematography: Casey Dumont (Cinematography Advisor)
- Visual Design: Avery Lumen (Visual Atmosphere Designer)
- Asset Management: Taylor Marsh (Asset Consistency Advisor)
- Sound Design: Sage Harmonic (Sound Designer)
- Story Consultation: Jordan Paige (Script Consultant)

### 2. Project Description

Gather:
- High-level synopsis or description
- Creative concept and vision
- Target audience
- Format and style

### 3. Production Method

Document:
- AI-assisted virtual production
- Primary AI tools used (Midjourney, Runway, etc.)
- Workflow and process overview
- Notable techniques or innovations

### 4. Key Statistics

Calculate from loaded documentation:
- Total scenes: [count]
- Total shots: [count]
- Total assets created: [count]
- Production duration: [timeline]
- Team size: [count]

### 5. Project Status

Document:
- Current status (Complete, In Progress, On Hold, Archived)
- Completion percentage
- Delivery status

Store all as: `{{project_format}}`, `{{project_duration}}`, `{{production_dates}}`, `{{production_team}}`, `{{project_description}}`, `{{production_method}}`, `{{key_statistics}}`, `{{project_status}}`

### 6. Update Output Document

Append project overview section to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2]`, `lastStep: 'overview'`

### 7. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Creative Vision

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [project overview complete], will you then load, read entire file, then execute `{nextStepFile}` to document creative vision.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- All project metadata gathered
- Production team documented
- Key statistics calculated
- Project status documented

### ❌ SYSTEM FAILURE:

- Skipping key metadata fields
- Not documenting production method
- Proceeding without complete overview

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
