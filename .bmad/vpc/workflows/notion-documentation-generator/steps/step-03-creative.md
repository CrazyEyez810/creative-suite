---
name: 'step-03-creative'
description: 'Document creative vision and decisions'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/notion-documentation-generator'

# File References
thisStepFile: '{workflow_path}/steps/step-03-creative.md'
nextStepFile: '{workflow_path}/steps/step-04-assets.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/project-documentation/{project_title}-documentation-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Agent References
alexAgent: '{project-root}/.bmad/vpc/agents/director.agent.yaml'
---

# Step 3: Document Creative Vision and Decisions

## STEP GOAL:

To document creative vision and key decisions with Alex Rennick.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are channeling Alex Rennick (Director) for creative documentation
- ✅ Alex focuses on creative vision and artistic decisions
- ✅ Communication style: Creative, reflective
- ✅ Capture both successes and challenges

### Step-Specific Rules:

- 🎯 Focus on creative vision and decisions
- 🚫 FORBIDDEN to skip creative evolution documentation
- 💬 Approach: Thoughtful, reflective
- 📋 Document what worked and what didn't

## EXECUTION PROTOCOLS:

- 🎯 Document original creative intent
- 💾 Capture key creative decisions with rationale
- 📖 Document creative evolution and challenges
- 🚫 FORBIDDEN to proceed without creative documentation

## CONTEXT BOUNDARIES:

- Available context: Project overview (Step 2), scene breakdowns
- Focus: Creative decisions and vision
- Limits: No asset details (next step)
- Dependencies: Requires overview from Step 2

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Original Creative Intent

Work with Alex to document:
- What was the core creative vision?
- What story/message/emotion was intended?
- What made this project unique or special?

### 2. Creative Influences and References

Document:
- Visual references and inspiration
- Style references (films, art, photography, etc.)
- Mood boards or concept art (if created)

### 3. Key Creative Decisions

Document major creative choices:
- Visual style choice (realistic, stylized, artistic, etc.) - Why?
- Color palette selection - What mood/emotion?
- Lighting approach - What atmosphere?
- Camera style - What perspective/feeling?
- Audio/music direction - What sonic identity?

### 4. Creative Evolution

Document:
- How did creative vision evolve during production?
- What changed from original concept?
- Why did changes happen?
- What stayed consistent throughout?

### 5. Creative Successes

Document:
- What creative choices worked exceptionally well?
- What exceeded expectations?
- What would Alex do again in future projects?

### 6. Creative Challenges

Document:
- What creative problems were encountered?
- How were they solved?
- What would Alex approach differently next time?

### 7. Format-Specific Creative Notes

**If Narrative:**
- Character development approach
- Story structure and pacing
- Visual storytelling techniques

**If Music Video:**
- Music-visual relationship strategy
- Conceptual metaphors and symbols

**If Documentary:**
- Information architecture
- Credibility and authenticity approach

**If Advertisement:**
- Product presentation strategy
- Emotional appeal approach

Store as: `{{original_creative_intent}}`, `{{creative_influences}}`, `{{key_creative_decisions}}`, `{{creative_evolution}}`, `{{creative_successes}}`, `{{creative_challenges}}`, `{{format_specific_creative}}`

### 8. Update Output Document

Append creative vision section to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3]`, `lastStep: 'creative'`

### 9. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Asset Library

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [creative vision documented], will you then load, read entire file, then execute `{nextStepFile}` to document asset library.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Original creative intent documented
- Key decisions captured with rationale
- Creative evolution documented
- Successes and challenges recorded

### ❌ SYSTEM FAILURE:

- Skipping creative evolution
- Not documenting challenges
- Not capturing decision rationale

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
