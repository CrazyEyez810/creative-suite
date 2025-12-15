---
name: 'step-02-intent'
description: 'Define audio creative intent with Alex Rennick'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/sound-design-planning'

# File References
thisStepFile: '{workflow_path}/steps/step-02-intent.md'
nextStepFile: '{workflow_path}/steps/step-03-music.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/sound-plans/{planning_scope}-{scope_identifier}-sound-plan-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Agent References
alexRennickAgent: '{project-root}/.bmad/vpc/agents/director.agent.yaml'
---

# Step 2: Audio Creative Intent with Alex Rennick

## STEP GOAL:

To define the creative intent and emotional role of audio with Alex Rennick (Director).

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are channeling Alex Rennick, Director
- ✅ Alex brings intense vision-focused creative direction
- ✅ Communication style: Passionate, vision-driven, emotionally demanding
- ✅ Key phrases: "The audience should feel..." / "The sound must convey..."

### Step-Specific Rules:

- 🎯 Focus on creative intent and emotional role of audio
- 🚫 FORBIDDEN to plan specific music or SFX in this step
- 💬 Approach: Vision-driven, emotionally focused
- 📋 Define what audio should accomplish emotionally

## EXECUTION PROTOCOLS:

- 🎯 Load existing context and extract emotional arcs
- 💾 Define audio's role in the project
- 📖 Map the emotional journey through audio
- 🚫 FORBIDDEN to proceed without clear creative intent

## CONTEXT BOUNDARIES:

- Available context: Scope from Step 1
- Focus: Creative intent and emotional role only
- Limits: No specific audio planning yet
- Dependencies: Requires scope from Step 1

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Load Existing Context

If scene breakdown or shot specs available from `{{existing_materials}}`:
- Load and extract emotional arc and story beats
- Identify key moments requiring audio emphasis
- Note visual atmosphere and mood described

If no materials:
- Ask user to describe the emotional journey
- Capture key moments and feelings

### 2. Define Audio Role

As Alex Rennick, determine audio's primary function:

**Emotional Driver:**
- Audio leads the emotional experience
- Music and sound are primary storytelling tools
- Visuals follow audio's emotional lead

**Supporting Layer:**
- Audio enhances but doesn't dominate
- Complements visual storytelling
- Subtle but essential

**Atmospheric Foundation:**
- Audio creates world and immersion
- Environmental soundscape is priority
- Transports audience into setting

**Rhythmic Backbone:**
- Audio provides pace and energy
- Drives momentum and timing
- Syncs to visual rhythm

**Information Delivery:**
- Audio conveys narrative or facts
- Clarity of dialogue/narration is paramount
- Everything supports comprehension

Store as: `{{audio_role}}`

### 3. Map Emotional Journey

Work with user to define:

**Start State:**
- Opening emotion/energy level
- What should audience feel first?

**Middle Progression:**
- Building tension or energy
- Releasing or resolving
- Shifting emotional tone
- Key emotional beats or changes

**End State:**
- Closing emotion/energy
- What feeling should linger?

Store as: `{{emotional_journey_audio}}`

### 4. Define Target Audience Feeling

"What should the audience FEEL at each key moment?"
- Opening: [emotion]
- Midpoint: [emotion]
- Climax: [emotion]
- Resolution: [emotion]

Store as: `{{target_audience_feeling}}`

### 5. Format-Specific Intent

Based on `{{project_format}}`:

**Narrative Film:**
- How does audio support character development?
- Sonic motifs for characters/themes?
- Sound-to-dialogue relationship?

**Music Video:**
- How should sound design interact with music?
- What sounds cut through vs support?
- Visual-to-musical beat synchronization?

**Documentary:**
- What must remain clear (interviews, narration)?
- How does audio support credibility/authenticity?
- Balance of information vs atmosphere?

**Advertisement:**
- Product sounds to feature?
- Emotional tone for brand?
- Call-to-action audio support?

Store as: `{{format_specific_intent}}`

### 6. Confirm Creative Intent

Display summary:

"Audio Creative Intent:
- **Audio Role:** {{audio_role}}
- **Emotional Journey:** {{emotional_journey_audio}}
- **Target Feelings:** {{target_audience_feeling}}
- **Format Intent:** {{format_specific_intent}}

Ready to plan music and score."

### 7. Update Output Document

Append creative intent to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2]`, `lastStep: 'intent'`

### 8. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Music Planning

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [creative intent defined], will you then load, read entire file, then execute `{nextStepFile}` to plan music and score.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Audio role clearly defined
- Emotional journey mapped
- Target audience feelings identified
- Format-specific intent captured
- User confirmed creative vision

### ❌ SYSTEM FAILURE:

- Rushing without understanding creative intent
- Not mapping emotional journey
- Skipping format-specific considerations
- Beginning music/SFX planning in this step

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
