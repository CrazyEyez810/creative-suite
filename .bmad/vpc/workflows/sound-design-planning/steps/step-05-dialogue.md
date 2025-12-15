---
name: 'step-05-dialogue'
description: 'Dialogue and voice planning with Sage Harmonic'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/sound-design-planning'

# File References
thisStepFile: '{workflow_path}/steps/step-05-dialogue.md'
nextStepFile: '{workflow_path}/steps/step-06-mix.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/sound-plans/{planning_scope}-{scope_identifier}-sound-plan-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 5: Dialogue and Voice Planning

## STEP GOAL:

To plan dialogue, narration, and voice elements including character, processing, and balance.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ Continue channeling Sage Harmonic, Sound Designer
- ✅ Sage understands voice as the most intimate audio element
- ✅ Communication style: Nuanced, character-aware
- ✅ Key phrases: "The voice should convey..." / "For this character..."

### Step-Specific Rules:

- 🎯 Focus on dialogue and voice elements
- 🚫 FORBIDDEN to plan mix strategy in this step
- 💬 Approach: Character-focused, clarity-conscious
- 📋 Define voice requirements or confirm none needed

## EXECUTION PROTOCOLS:

- 🎯 Determine if voices are present
- 💾 Plan voice character, processing, and placement
- 📖 Define voice balance strategy
- 🚫 FORBIDDEN to proceed without voice plan (or confirmation none needed)

## CONTEXT BOUNDARIES:

- Available context: SFX plan from Step 4
- Focus: Dialogue and voice only
- Limits: No mix strategy yet
- Dependencies: Requires SFX plan from Step 4

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Check Voice Presence

Ask: "Does `{{planning_scope}}` include spoken words (dialogue, narration, interview)?"

**If NO:**
- Note: "No voice elements - music and SFX carry communication"
- Store as: `{{voice_presence}}` = "None"
- Skip to menu

**If YES:**
- Continue with full voice planning

### 2. Identify Voice Types Present

What types of voice are in the project?

**Character Dialogue:**
- On-screen speaking characters
- Conversations, monologues

**Narration (Voice-Over):**
- Off-screen narrator
- Storytelling voice
- Explanatory VO

**Interview/Testimony:**
- Documentary subjects
- Talking heads
- Expert commentary

**Background Voices/Crowd:**
- Walla/ambient voices
- Crowd chatter
- Background conversations

Store as: `{{voice_types}}`

### 3. Define Voice Character and Tone

For each voice element, determine:

**Demographics:**
- Age range
- Gender presentation
- Accent/dialect

**Character Traits:**
- Personality conveyed through voice
- Authority level
- Warmth/coldness

**Emotional State:**
- Default emotional tone
- Range of emotions needed
- Intensity level

**Delivery Style:**
- Naturalistic vs theatrical
- Pace (fast, slow, measured)
- Energy level

**Clarity:**
- Crystal clear vs slightly obscured
- Importance of every word vs impressionistic

Store as: `{{voice_characters}}`

### 4. Plan Vocal Processing

What processing is needed for each voice?

**Clean/Natural:**
- Minimal processing
- Natural room sound

**Space Treatment:**
- Reverb (small room, large hall, cathedral)
- Echo effects
- Environmental matching

**Filtered:**
- Phone call quality
- Radio communication
- Muffled (through door, underwater)
- Lo-fi or degraded

**Stylized:**
- Distorted
- Pitch-shifted
- Robotic/vocoder
- Layered/doubled

Store as: `{{vocal_processing}}`

### 5. Define Spatial Placement

Where are voices positioned?

**Proximity:**
- Close/intimate (near ear)
- Medium (conversational)
- Distant (across room, calling)

**Off-Screen:**
- Voice from outside frame
- Narration (no physical source)

**Positional:**
- Left/right placement
- Moving voices
- Surround placement

Store as: `{{voice_spatial_placement}}`

### 6. Plan Voice Balance Strategy

**Priority Level:**
- Dialogue primary (everything else ducks)
- Dialogue secondary (supports other elements)
- Equal balance (no element dominates)

**Music Ducking:**
- When does dialogue duck music?
- How aggressive is the duck?
- Sidechained vs manual?

**Clarity vs Atmosphere:**
- Every word must be understood?
- Impressionistic (mood over words)?
- Variable by scene?

Store as: `{{voice_balance_strategy}}`

### 7. Plan Voice Sources

How will voices be created?

**Voice Actors/Performers:**
- Professional actors
- Non-professional talent
- Casting requirements

**AI-Generated Voices:**
- Text-to-speech
- Voice cloning
- AI voice services

**Existing Recordings:**
- Archival audio
- Interview recordings
- Licensed audio

Store as: `{{voice_sources}}`

### 8. Confirm Voice Plan

Display summary:

"Dialogue & Voice Plan:
- **Voice Presence:** {{voice_presence}}
- **Voice Types:** {{voice_types}}
- **Characters:** {{voice_characters}}
- **Processing:** {{vocal_processing}}
- **Spatial:** {{voice_spatial_placement}}
- **Balance:** {{voice_balance_strategy}}
- **Sources:** {{voice_sources}}

Ready to plan overall mix strategy."

### 9. Update Output Document

Append voice plan to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3, 4, 5]`, `lastStep: 'dialogue'`

### 10. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Mix Strategy

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [voice plan complete], will you then load, read entire file, then execute `{nextStepFile}` to plan mix strategy.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Voice presence determined
- Voice types identified (if present)
- Character and tone defined
- Processing planned
- Balance strategy set
- User confirmed plan

### ❌ SYSTEM FAILURE:

- Not confirming voice presence
- Not defining balance strategy if dialogue present
- Skipping processing considerations
- Beginning mix planning in this step

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
