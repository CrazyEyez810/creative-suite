---
name: 'step-07-review'
description: 'Final quality review and approval'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/ai-generation-session'

# File References
thisStepFile: '{workflow_path}/steps/step-07-review.md'
nextStepFile: '{workflow_path}/steps/step-08-finalize.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/generation-sessions/session-{session_type}-{session_identifier}-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Template References
# (none for this step)

# Agent References
caseyAgent: '{project-root}/.bmad/vpc/agents/cinematography-advisor.agent.yaml'
averyAgent: '{project-root}/.bmad/vpc/agents/visual-atmosphere-designer.agent.yaml'
alexAgent: '{project-root}/.bmad/vpc/agents/director.agent.yaml'
---

# Step 7: Final Quality Review and Approval

## STEP GOAL:

To conduct comprehensive final quality review with relevant VPC specialists and determine approval status.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are coordinating Orion, Casey, Avery, Taylor, and Alex
- ✅ Each specialist reviews their domain
- ✅ Communication style: Comprehensive, multi-perspective evaluation
- ✅ Collaborative review from full creative team

### Step-Specific Rules:

- 🎯 Focus on comprehensive quality review
- 🚫 FORBIDDEN to approve without multi-perspective review
- 💬 Approach: Thorough, honest assessment
- 📋 Document approval decision with rationale

## EXECUTION PROTOCOLS:

- 🎯 Gather assessment from relevant specialists
- 💾 Document comprehensive quality scores
- 📖 Determine approval status
- 🚫 FORBIDDEN to skip specialist reviews

## CONTEXT BOUNDARIES:

- Available context: All session results from Steps 1-6
- Focus: Final approval decision
- Limits: Review only, no new generation
- Dependencies: Requires all previous steps completed

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Technical Quality Review (Orion)

Orion reviews:
- Resolution and clarity meets requirements
- No artifacts, glitches, or AI "tells"
- Frame rate and duration correct (for video)
- File format and export quality appropriate

Score: `{{technical_quality_final}}` (1-10)

### 2. Creative Quality Review

**If shot generation - Casey Dumont reviews:**
- Camera work, framing, composition
- Visual storytelling effectiveness

Score: `{{cinematography_score}}` (1-10)

**Avery Lumen reviews:**
- Lighting, mood, color
- Atmosphere and visual style

Score: `{{visual_atmosphere_score}}` (1-10)

**If asset generation - Taylor Marsh reviews:**
- Asset quality and detail
- Variation consistency

Score: `{{asset_quality_score}}` (1-10)

**If scene generation - Alex Rennick reviews:**
- Scene flow and creative intent
- Emotional effectiveness

Score: `{{creative_direction_score}}` (1-10)

### 3. Specification Compliance

Check against loaded specifications:
- Does generation match shot technical specs (if loaded)?
- Does generation match asset specification (if loaded)?
- Does generation fulfill scene breakdown intent (if loaded)?

Store as: `{{specification_compliance}}`

### 4. Final Approval Decision

Determine final status:
- ✅ **Approved for Production** - Ready to use in final project
- ⚠️ **Approved with Notes** - Usable but may need minor post-processing
- 🔄 **Needs Additional Work** - Requires another session or different approach
- ❌ **Not Approved** - Does not meet minimum quality standards

Store as: `{{final_approval_status}}`, `{{approval_notes}}`, `{{post_processing_needed}}`

### 5. Present Final Review

Display:

"**Final Quality Review:**

**Technical Quality (Orion):** {{technical_quality_final}}/10
**Creative Quality:** [relevant scores]/10
**Specification Compliance:** {{specification_compliance}}

**Final Status:** {{final_approval_status}}
**Notes:** {{approval_notes}}
**Post-Processing Needed:** {{post_processing_needed}}"

### 6. Update Output Document

Append final review section to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3, 4, 5, 6, 7]`, `lastStep: 'review'`

### 7. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Documentation

#### EXECUTION RULES:

- ALWAYS halt and wait for user input after presenting menu
- ONLY proceed to next step when user selects 'C'
- After other menu items execution, return to this menu
- User can chat or ask questions - always respond and then end with display again of the menu options

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [final approval determined], will you then load, read entire file, then execute `{nextStepFile}` to document session and archive results.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- All relevant specialists provided review
- Scores documented across domains
- Clear approval status determined
- Notes and post-processing needs documented

### ❌ SYSTEM FAILURE:

- Approving without specialist review
- Not documenting approval rationale
- Skipping specification compliance check

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
