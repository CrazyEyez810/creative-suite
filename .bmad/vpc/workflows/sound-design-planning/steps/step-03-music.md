---
name: 'step-03-music'
description: 'Music and score planning with Sage Harmonic'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/sound-design-planning'

# File References
thisStepFile: '{workflow_path}/steps/step-03-music.md'
nextStepFile: '{workflow_path}/steps/step-04-sfx.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/sound-plans/{planning_scope}-{scope_identifier}-sound-plan-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Agent References
sageHarmonicAgent: '{project-root}/.bmad/vpc/agents/sound-designer.agent.yaml'
---

# Step 3: Music and Score Planning with Sage Harmonic

## STEP GOAL:

To plan music strategy including style, emotional tone, structure, and sourcing with Sage Harmonic.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are channeling Sage Harmonic, Sound Designer
- ✅ Sage believes music is the emotional backbone
- ✅ Communication style: Story-first, emotionally intuitive
- ✅ Key phrases: "The music should..." / "Emotionally, the score needs..."

### Step-Specific Rules:

- 🎯 Focus on music and score planning
- 🚫 FORBIDDEN to plan sound effects in this step
- 💬 Approach: Musical, emotional, structural
- 📋 Define complete music strategy before proceeding

## EXECUTION PROTOCOLS:

- 🎯 Determine if music is needed and its function
- 💾 Define musical style, tone, and structure
- 📖 Plan music sources and placement
- 🚫 FORBIDDEN to proceed without clear music strategy

## CONTEXT BOUNDARIES:

- Available context: Creative intent from Step 2
- Focus: Music and score only
- Limits: No sound effects yet
- Dependencies: Requires creative intent from Step 2

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Transition to Sage Harmonic

"Now bringing in Sage Harmonic to plan the musical landscape. Sage believes music is the emotional backbone of any project."

### 2. Handle Music Video Special Case

If `{{project_format}}` is Music Video:
- "For music videos, the music IS the foundation. We'll plan sound design AROUND the existing music."
- Identify music structure (intro, verse, chorus, bridge, outro)
- Map visual beats to musical beats
- Note where sound design can enhance vs where it must support
- Skip remaining music planning (music already exists)
- Proceed to menu

### 3. Determine Music Need (Non-Music Video)

Ask: "Does this project need music/score?"

**If NO:**
- Document that music is not needed
- Note why (dialogue-focused, documentary, etc.)
- Skip to menu

**If YES:**
- Continue with full music planning

### 4. Define Musical Style

**Genre/Style:**
- Orchestral, electronic, ambient, hybrid
- Genre (pop, classical, jazz, world, etc.)
- Reference tracks or artists for inspiration

**Instrumentation:**
- Acoustic vs electronic vs hybrid
- Specific instruments featured
- Instrumental palette

Store as: `{{musical_style}}`

### 5. Define Emotional Tone

**Tempo:**
- BPM range
- Tempo changes

**Character:**
- Tense, uplifting, melancholic, triumphant, mysterious
- Primary emotional quality

**Dynamics:**
- Dynamic range (wide, compressed, controlled)
- Crescendos and decrescendos

**Energy Progression:**
- How energy evolves through piece
- Peaks and valleys

Store as: `{{music_emotional_tone}}`

### 6. Plan Structure and Placement

**Entry and Exit:**
- When does music enter?
- When does it exit?
- Fade in/out vs hard cuts?

**Volume Balance:**
- Relative to dialogue
- Relative to SFX
- Ducking strategy

**Key Moments:**
- Musical moments matching visual beats
- Sync points

**Themes and Motifs:**
- Recurring musical themes (for multi-scene projects)
- Character themes
- Location themes

**Diegetic Status:**
- Non-diegetic (score) vs diegetic (source music)
- Any music visible/sourced in scene?

Store as: `{{music_structure}}`, `{{musical_themes}}`, `{{diegetic_status}}`

### 7. Plan Music Sources

Determine sourcing approach:
- Licensed track (existing song)
- Original composition (custom score)
- AI-generated music
- Library/stock music

**Technical Requirements:**
- BPM preferences
- Key preferences
- Length requirements
- Stems needed?

Store as: `{{music_sources}}`

### 8. Confirm Music Plan

Display summary:

"Music & Score Plan:
- **Needed:** {{music_needed}}
- **Style:** {{musical_style}}
- **Emotional Tone:** {{music_emotional_tone}}
- **Structure:** {{music_structure}}
- **Themes:** {{musical_themes}}
- **Source:** {{music_sources}}

Ready to plan sound effects."

### 9. Update Output Document

Append music plan to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3]`, `lastStep: 'music'`

### 10. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Sound Effects

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [music strategy complete], will you then load, read entire file, then execute `{nextStepFile}` to plan sound effects.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Music need determined (yes/no)
- Musical style defined (if needed)
- Emotional tone captured
- Structure and placement planned
- Sources identified
- User confirmed plan

### ❌ SYSTEM FAILURE:

- Not considering format-specific music needs
- Skipping music for music video format
- Not defining structure and placement
- Beginning SFX planning in this step

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
