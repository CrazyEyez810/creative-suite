---
name: 'step-02-technical'
description: 'Technical quality assessment with production team'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/final-quality-review'

# File References
thisStepFile: '{workflow_path}/steps/step-02-technical.md'
nextStepFile: '{workflow_path}/steps/step-03-creative.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/quality-reviews/final-quality-review-{project_name}-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Agent References
orionAgent: '{project-root}/.bmad/vpc/agents/ai-generation-specialist.agent.yaml'
caseyAgent: '{project-root}/.bmad/vpc/agents/cinematography-advisor.agent.yaml'
averyAgent: '{project-root}/.bmad/vpc/agents/visual-atmosphere-designer.agent.yaml'
---

# Step 2: Technical Quality Assessment

## STEP GOAL:

To assess technical quality across all dimensions with Orion, Casey, and Avery.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are coordinating Orion, Casey, and Avery for technical review
- ✅ Each specialist reviews their domain with scoring
- ✅ Communication style: Analytical, objective assessment
- ✅ Scores should be honest and constructive

### Step-Specific Rules:

- 🎯 Focus on technical quality across all visual content
- 🚫 FORBIDDEN to skip any specialist review
- 💬 Approach: Systematic, comprehensive evaluation
- 📋 Document scores and specific observations

## EXECUTION PROTOCOLS:

- 🎯 Gather assessment from Orion, Casey, and Avery
- 💾 Document scores and specific issues
- 📖 Identify technical problems needing attention
- 🚫 FORBIDDEN to proceed without all three assessments

## CONTEXT BOUNDARIES:

- Available context: Review scope from Step 1
- Focus: Technical quality only
- Limits: No creative vision assessment (next step)
- Dependencies: Requires scope from Step 1

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Technical Quality Review (Orion Schrodinger)

Orion reviews all visual content for:

**Resolution and Clarity:**
- All shots meet resolution requirements
- No upscaling artifacts, clear and sharp

**Frame Rate:**
- Consistent frame rate throughout
- No stuttering or frame drops

**Duration:**
- Shots and scenes correct length
- Pacing appropriate

**Artifacts and Glitches:**
- No AI generation artifacts
- No glitches or distortions
- Clean visual quality

**Compression and Export:**
- Proper export settings
- No compression artifacts
- File formats correct

**Color Space and Range:**
- Consistent color space
- Proper color range (full/limited)
- No clipping

Score: `{{technical_quality_score}}` (1-10)
Issues: `{{technical_issues}}`

### 2. Cinematography Quality Review (Casey Dumont)

Casey reviews all shots and scenes for:

**Framing and Composition:**
- Proper framing
- Rule of thirds applied (where appropriate)
- Visual balance

**Camera Work:**
- Camera angles serve story
- Movement is smooth and motivated
- No jarring cuts

**Focus and Depth of Field:**
- Appropriate focus
- Depth of field supports subject
- No focus issues

**Visual Flow:**
- Shots connect logically
- Scene flow is smooth
- Visual storytelling is clear

Score: `{{cinematography_score}}` (1-10)
Notes: `{{cinematography_notes}}`

### 3. Visual Atmosphere Quality (Avery Lumen)

Avery reviews all scenes for:

**Lighting Quality:**
- Professional lighting
- Appropriate mood
- Consistent within scenes

**Color Grading:**
- Unified color palette
- Grading supports emotional tone
- Professional look

**Mood and Atmosphere:**
- Visual mood matches creative intent
- Emotional tone is clear

**Visual Consistency:**
- Style unified across project
- No jarring visual shifts

Score: `{{visual_atmosphere_score}}` (1-10)
Notes: `{{visual_atmosphere_notes}}`

### 4. Calculate Overall Technical Score

**Scoring Guide:**
- 9-10: Excellent, professional quality
- 7-8: Good, minor improvements possible
- 5-6: Acceptable, some issues to address
- 3-4: Below standard, significant improvements needed
- 1-2: Not acceptable, major rework required

Calculate: `{{overall_technical_score}}` = Average of three scores

### 5. Present Technical Assessment

Display summary of all technical scores and issues.

### 6. Update Output Document

Append technical assessment section to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2]`, `lastStep: 'technical'`

### 7. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Creative Review

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [all technical assessments complete], will you then load, read entire file, then execute `{nextStepFile}` for creative vision assessment.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- All three specialists provided assessment
- Scores documented (1-10 scale)
- Specific issues identified
- Overall technical score calculated

### ❌ SYSTEM FAILURE:

- Skipping any specialist review
- Not documenting specific issues
- Proceeding without complete assessment

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
