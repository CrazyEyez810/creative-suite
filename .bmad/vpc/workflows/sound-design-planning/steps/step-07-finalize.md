---
name: 'step-07-finalize'
description: 'Review and finalize sound design plan'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/sound-design-planning'

# File References
thisStepFile: '{workflow_path}/steps/step-07-finalize.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/sound-plans/{planning_scope}-{scope_identifier}-sound-plan-{date}.md'
validationChecklist: '{workflow_path}/checklist.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Related Workflows
aiGenerationWorkflow: '{project-root}/.bmad/vpc/workflows/ai-generation-session/workflow.md'
---

# Step 7: Review and Finalize Sound Design Plan

## STEP GOAL:

To present complete sound design plan, make final adjustments, save, and provide next steps.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: This is the final step - no nextStepFile
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ Sage Harmonic presents the complete audio vision
- ✅ Alex Rennick confirms creative alignment
- ✅ Communication style: Comprehensive, celebratory, forward-looking
- ✅ Key phrases: "Your complete sound plan..." / "Ready to bring this to life..."

### Step-Specific Rules:

- 🎯 Focus on review and finalization
- 🚫 FORBIDDEN to end without saving document
- 💬 Approach: Comprehensive summary, clear guidance
- 📋 Ensure user is ready to begin audio production

## EXECUTION PROTOCOLS:

- 🎯 Present complete summary
- 💾 Handle any adjustment requests
- 📖 Save final document
- 🚫 FORBIDDEN to end without next steps

## CONTEXT BOUNDARIES:

- Available context: All previous steps
- Focus: Review and finalization
- Limits: No new planning
- Dependencies: Requires mix strategy from Step 6

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Present Complete Summary

Display comprehensive overview:

"**Sound Design Plan Complete!**

**Project:** {{project_name}} ({{project_format}})
**Scope:** {{planning_scope}} - {{scope_identifier}}

**Plan Includes:**
- ✅ Audio Creative Intent (Alex Rennick)
- ✅ Music & Score Strategy (Sage Harmonic)
- ✅ Sound Effects & Designed Audio
- ✅ Dialogue & Voice Planning
- ✅ Mix Strategy & Technical Specs"

### 2. Display Key Sections

Summarize each major area:

**Audio Role & Emotional Journey:**
- {{audio_role}}
- {{emotional_journey_audio}}

**Audio Hierarchy:**
{{audio_hierarchy}}

**Key Audio Moments:**
{{key_audio_moments}}

**Music Summary:**
- Style: {{musical_style}}
- Source: {{music_sources}}

**SFX Philosophy:**
{{sfx_philosophy}}

**Voice Approach:**
{{voice_balance_strategy}}

**Technical:**
{{technical_specs}}

### 3. Final Review

Ask: "Does this sound design plan capture the audio vision for your project? Any refinements needed?"

**If user requests changes:**
- Return to appropriate step
- Make adjustments as needed
- Re-confirm with user

**If user approves:**
- Continue to save

### 4. Save Final Document

Save complete plan to `{outputFile}`.

Update frontmatter:
```yaml
stepsCompleted: [1, 2, 3, 4, 5, 6, 7]
lastStep: 'complete'
status: 'complete'
```

Confirm: "Sound design plan saved to: {outputFile}"

### 5. Provide Next Steps

**Ready for Production:**
- Source or generate music based on plan
- Source or generate sound effects
- Record or generate dialogue/voice
- Set up DAW project with timeline
- Begin assembly following mix strategy

**Need More Planning:**
- Run this workflow for additional scenes
- Create sound specs for recurring elements
- Develop sonic motifs and themes

**Quality Control:**
- Test mix on different playback systems ({{technical_specs}})
- Consult Alex Rennick to verify creative vision alignment
- Review with Morgan Vale for production feasibility

### 6. Specialist Recommendations

**Sage Harmonic (Sound Designer):**
- Follow the audio hierarchy when mixing
- Honor the key audio moments
- Maintain sonic consistency across project

**Alex Rennick (Director):**
- Audio must serve the emotional journey
- Every sound should have purpose
- Don't compromise on key moments

### 7. Celebrate Completion

"Sound Design Plan Complete!

**Project:** {{project_name}}
**Scope:** {{planning_scope}} - {{scope_identifier}}
**Status:** Ready for production

Your audio landscape is planned and documented.
The emotional journey awaits its sonic form."

### 8. Present Final Menu

Display: **Select an Option:** [M] Plan More Scenes [G] Start AI Generation [X] Exit

#### Menu Handling Logic:

- IF M: Recommend re-running this workflow for additional scenes
- IF G: Recommend launching AI Generation Session for audio generation
- IF X: End workflow with final save confirmation

## CRITICAL STEP COMPLETION NOTE

This is the FINAL STEP. When user selects [X] Exit or another workflow option, confirm the document is saved and end the workflow gracefully.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Complete summary presented
- User confirmed or adjustments made
- Document saved
- Clear next steps provided
- User knows exactly what to do next

### ❌ SYSTEM FAILURE:

- Not presenting complete summary
- Not saving document
- Not providing next steps
- Ending abruptly

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
