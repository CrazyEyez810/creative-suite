---
name: 'step-03-creative'
description: 'Creative vision and storytelling assessment'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/final-quality-review'

# File References
thisStepFile: '{workflow_path}/steps/step-03-creative.md'
nextStepFile: '{workflow_path}/steps/step-04-continuity.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/quality-reviews/final-quality-review-{project_name}-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Agent References
alexAgent: '{project-root}/.bmad/vpc/agents/director.agent.yaml'
jordanAgent: '{project-root}/.bmad/vpc/agents/script-consultant.agent.yaml'
---

# Step 3: Creative Vision and Storytelling Assessment

## STEP GOAL:

To assess creative quality and storytelling effectiveness with Alex Rennick and Jordan Paige.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are coordinating Alex (Director) and Jordan (Script Consultant)
- ✅ Alex focuses on creative vision, Jordan on narrative (if applicable)
- ✅ Communication style: Creative, holistic evaluation
- ✅ Assess emotional impact and story effectiveness

### Step-Specific Rules:

- 🎯 Focus on creative intent and storytelling
- 🚫 FORBIDDEN to skip creative vision assessment
- 💬 Approach: Thoughtful, creative evaluation
- 📋 Compare final product to original creative intent

## EXECUTION PROTOCOLS:

- 🎯 Compare final product to scene breakdowns and creative vision
- 💾 Document creative success and gaps
- 📖 Assess emotional impact
- 🚫 FORBIDDEN to proceed without creative assessment

## CONTEXT BOUNDARIES:

- Available context: Technical scores (Step 2), loaded scene breakdowns
- Focus: Creative quality and storytelling
- Limits: No continuity check (next step)
- Dependencies: Requires technical assessment from Step 2

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Creative Intent Fulfillment (Alex Rennick)

Alex compares final product to original creative vision:

**Scene Breakdown Alignment:**
- Does each scene achieve its intended purpose?
- Are emotional beats hitting as planned?
- Are key moments captured effectively?
- Has creative intent from scene breakdowns been realized?

**Visual Storytelling:**
- Is the story clear and understandable?
- Do visuals support narrative effectively?
- Are character emotions conveyed visually?
- Does pacing serve the story?

**Shot Specifications Alignment:**
- Were shot technical specs achieved?
- Do shots deliver intended creative impact?
- Any compromises or deviations from specs? (Are they acceptable?)

**Emotional Impact:**
- Does project elicit intended emotional response?
- Are dramatic/comedic/tense moments effective?
- Does audience feel what they should feel?

Score: `{{creative_intent_score}}` (1-10)
Notes: `{{creative_intent_notes}}`

### 2. Narrative Quality Review (Jordan Paige - if narrative format)

For narrative projects (film, series, shorts):

**Story Coherence:**
- Is story clear and logical?
- Do scenes connect properly?
- Is narrative flow smooth?
- Any confusing or unclear moments?

**Character Work:**
- Are characters clearly defined visually?
- Do character arcs come through?
- Is character development visible?
- Are character motivations clear?

**Dialogue and Voice (if applicable):**
- Is dialogue clear and audible?
- Does delivery match character and intent?
- Is pacing of dialogue appropriate?

Score: `{{narrative_score}}` (1-10, if applicable)
Notes: `{{narrative_notes}}`

### 3. Format-Specific Creative Review

**If Music Video:**
- Does visual match music effectively?
- Are beats and rhythm synced?
- Does concept come through clearly?
- Is visual variety engaging?

**If Documentary:**
- Is information clear and accurate?
- Does narration support visuals?
- Is credibility maintained?
- Does structure serve content?

**If Advertisement:**
- Is product/message clear?
- Is call-to-action effective?
- Does emotional hook work?
- Is brand alignment strong?

Store as: `{{format_specific_notes}}`

### 4. Calculate Overall Creative Score

`{{overall_creative_score}}` = Average of creative_intent_score and narrative_score (if applicable)

### 5. Present Creative Assessment

Display summary of creative scores and observations.

### 6. Update Output Document

Append creative assessment section to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3]`, `lastStep: 'creative'`

### 7. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Continuity Review

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [creative assessment complete], will you then load, read entire file, then execute `{nextStepFile}` for continuity verification.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Creative intent assessment completed
- Narrative assessment completed (if applicable)
- Format-specific notes documented
- Overall creative score calculated

### ❌ SYSTEM FAILURE:

- Skipping creative vision assessment
- Not comparing to scene breakdowns
- Not documenting creative gaps

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
