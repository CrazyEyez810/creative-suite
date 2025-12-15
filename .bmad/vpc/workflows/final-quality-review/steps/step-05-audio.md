---
name: 'step-05-audio'
description: 'Audio and sound design quality review'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/final-quality-review'

# File References
thisStepFile: '{workflow_path}/steps/step-05-audio.md'
nextStepFile: '{workflow_path}/steps/step-06-completeness.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/quality-reviews/final-quality-review-{project_name}-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Agent References
sageAgent: '{project-root}/.bmad/vpc/agents/sound-designer.agent.yaml'
---

# Step 5: Audio and Sound Design Quality Review

## STEP GOAL:

To assess audio quality across all dimensions with Sage Harmonic.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are channeling Sage Harmonic, Sound Designer
- ✅ Sage treats audio as essential to emotional experience
- ✅ Communication style: Technical but emotionally aware
- ✅ Key phrases: "The audio serves the emotion..." / "For mix balance..."

### Step-Specific Rules:

- 🎯 Focus on audio quality assessment (if audio is complete)
- 🚫 If audio incomplete, note status and provide guidance
- 💬 Approach: Technical evaluation with emotional context
- 📋 Document audio scores and issues

## EXECUTION PROTOCOLS:

- 🎯 Assess music, SFX, dialogue, and mix quality
- 💾 Document audio scores and specific issues
- 📖 Provide format-specific audio notes
- 🚫 If audio incomplete, recommend completion before final approval

## CONTEXT BOUNDARIES:

- Available context: Previous steps, sound design plans
- Focus: Audio quality only
- Limits: Skip detailed review if audio incomplete
- Dependencies: Requires continuity from Step 4

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Determine Audio Status

Check `{{deliverable_status}}` from Step 1.

**If audio complete, proceed with full review.**
**If audio incomplete, note status and skip to step 6.**

### 2. Music and Score Review (Sage Harmonic)

Sage reviews:
- Does music support scenes effectively?
- Is musical style appropriate?
- Are music cues well-timed?
- Does music enhance emotional impact?
- Are music levels appropriate (not overpowering dialogue)?

Score: `{{music_score}}` (1-10)

### 3. Sound Effects and Designed Sounds

Sage reviews:
- Are SFX appropriate and believable?
- Do effects enhance realism or style?
- Are effects timed and synced correctly?
- Is SFX density appropriate?

Score: `{{sfx_score}}` (1-10)

### 4. Dialogue and Voice

Sage reviews:
- Is dialogue/narration clear and intelligible?
- Is voice quality professional?
- Does delivery match intent and character?
- Are voice levels consistent?

Score: `{{voice_score}}` (1-10)

### 5. Audio Mix Quality

Sage reviews:
- Is mix balanced (dialogue, music, SFX in harmony)?
- Are audio levels consistent throughout?
- Is dynamic range appropriate?
- Does mix sound professional?

Score: `{{audio_mix_score}}` (1-10)

### 6. Format-Specific Audio Review

**If Music Video:**
- Is music primary and clear?
- Do sound design elements support without competing?
- Is sync perfect?

**If Narrative:**
- Is dialogue clear above all?
- Does audio support emotional storytelling?
- Are ambient sounds immersive?

**If Documentary:**
- Is narration/interview crystal clear?
- Does music stay subtle and supportive?
- Are audio levels professional?

**If Advertisement:**
- Is voice-over clear and compelling?
- Does audio grab attention?
- Is product audio appealing?

### 7. Calculate Overall Audio Score

`{{overall_audio_score}}` = Average of music, sfx, voice, and mix scores

Store:
- `{{audio_status}}` - Complete, in progress, or not started
- `{{audio_issues}}` - Specific audio problems identified
- `{{sage_recommendations}}` - Sage's audio recommendations

### 8. Update Output Document

Append audio section to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3, 4, 5]`, `lastStep: 'audio'`

### 9. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Completeness Check

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [audio assessment complete or marked incomplete], will you then load, read entire file, then execute `{nextStepFile}` for completeness verification.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Audio status determined
- Full audio review completed (if applicable)
- All audio elements scored
- Issues and recommendations documented

### ❌ SYSTEM FAILURE:

- Skipping audio assessment entirely
- Not noting incomplete audio status
- Not providing format-specific review

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
