---
name: 'step-04-sfx'
description: 'Sound effects and designed sounds with Sage Harmonic'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/sound-design-planning'

# File References
thisStepFile: '{workflow_path}/steps/step-04-sfx.md'
nextStepFile: '{workflow_path}/steps/step-05-dialogue.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/sound-plans/{planning_scope}-{scope_identifier}-sound-plan-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 4: Sound Effects and Designed Sounds

## STEP GOAL:

To plan all sound effects including action sounds, ambience, emphasis sounds, and designed elements.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ Continue channeling Sage Harmonic, Sound Designer
- ✅ Sage creates immersive sonic worlds
- ✅ Communication style: Creative, textural, detail-oriented
- ✅ Key phrases: "The sound of..." / "We need layers of..."

### Step-Specific Rules:

- 🎯 Focus on sound effects and designed audio
- 🚫 FORBIDDEN to plan dialogue in this step
- 💬 Approach: Layered, textural, purposeful
- 📋 Cover all relevant SFX categories

## EXECUTION PROTOCOLS:

- 🎯 Plan action, ambience, and emphasis sounds
- 💾 Define sound design philosophy
- 📖 Identify sources and timing needs
- 🚫 FORBIDDEN to proceed without complete SFX plan

## CONTEXT BOUNDARIES:

- Available context: Music plan from Step 3
- Focus: Sound effects only
- Limits: No dialogue planning yet
- Dependencies: Requires music strategy from Step 3

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Plan Action Sounds (Direct Interactions)

Identify and plan sounds for:

**Footsteps:**
- Surface types (wood, concrete, carpet, grass)
- Pace (walking, running, shuffling)
- Weight (light, heavy, barefoot)

**Door Interactions:**
- Opens, closes, slams
- Door types (wood, metal, glass)
- Locks, handles, hinges

**Object Handling:**
- Picking up, putting down
- Textures (glass, paper, metal)
- Weight and size

**Character Actions:**
- Sitting, standing, jumping
- Fighting, running, falling
- Specific character activities

**Movement Sounds:**
- Clothing rustle
- Gear and accessories
- Body movement

Store as: `{{action_sounds_list}}`

### 2. Plan Environmental/Ambient Sounds

**Location-Specific Ambience:**
- Indoor vs outdoor
- Specific location character (city, forest, office)
- Room tone and acoustics

**Background Layers:**
- Distant sounds
- Consistent presence
- Subtle environmental elements

**Atmospheric Presence:**
- Air, silence quality
- Tension ambience
- Mood-setting backgrounds

**Weather Sounds:**
- Rain, wind, thunder
- Temperature feeling (cold wind, hot stillness)

Store as: `{{environmental_ambience}}`

### 3. Plan Emphasis/Designed Sounds

**Whooshes:**
- Transitions between scenes/shots
- Camera movement emphasis
- Action emphasis

**Impacts:**
- Realistic hits and collisions
- Exaggerated for effect
- Low-end punch

**Risers:**
- Tension building
- Pre-reveal builds
- Energy increases

**Stingers:**
- Punctuation moments
- Reveals and surprises
- Scene endings

**Low-Frequency Elements:**
- Rumbles for power/dread
- Sub bass for weight
- Felt more than heard

Store as: `{{emphasis_designed_sounds}}`

### 4. Plan Fantasy/Unnatural Sounds (if applicable)

If project includes:

**Sci-Fi Elements:**
- Technology sounds
- Futuristic ambience
- Energy and machinery

**Magic/Supernatural:**
- Spell effects
- Otherworldly presence
- Mystical elements

**Creature Sounds:**
- Non-human vocalizations
- Creature movement
- Alien or monster presence

**Impossible Physics:**
- Time manipulation
- Reality distortion
- Abstract concepts as sound

Store as: `{{fantasy_sounds}}`

### 5. Define Sound Design Philosophy

Based on `{{project_format}}`:

**Narrative Film:**
- Realistic, heightened, stylized, or surreal?
- Hyperreal details or natural presence?

**Music Video:**
- Rhythmic (synced to beat)
- Textural (supporting mood)
- Conceptual (abstract sounds)
- Minimal (mostly music)

**Documentary:**
- Authentic (real-world sounds)
- Subtle (not distracting)
- Supportive (enhances story)

**Advertisement:**
- Polished (high production value)
- Product-focused (feature product sounds)
- Attention-grabbing (bold choices)

Store as: `{{sfx_philosophy}}`

### 6. Plan SFX Timing and Sources

**Sync Requirements:**
- Which effects sync precisely to visuals?
- Tolerance for sync (tight vs loose)

**Density:**
- Sparse (minimal, intentional)
- Moderate (balanced layers)
- Dense (rich, complex)
- Variable (changes with scene)

**Sources:**
- Sound library
- Custom foley recording
- AI-generated sounds
- Synthesized/designed

Store as: `{{sfx_sync_notes}}`, `{{sfx_sources}}`

### 7. Confirm SFX Plan

Display summary:

"Sound Effects Plan:
- **Action Sounds:** {{action_sounds_list}}
- **Ambience:** {{environmental_ambience}}
- **Emphasis/Designed:** {{emphasis_designed_sounds}}
- **Fantasy:** {{fantasy_sounds}}
- **Philosophy:** {{sfx_philosophy}}
- **Sources:** {{sfx_sources}}

Ready to plan dialogue and voice."

### 8. Update Output Document

Append SFX plan to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3, 4]`, `lastStep: 'sfx'`

### 9. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Dialogue

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [SFX plan complete], will you then load, read entire file, then execute `{nextStepFile}` to plan dialogue and voice.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- All relevant SFX categories covered
- Ambience and atmosphere planned
- Emphasis sounds identified
- Philosophy defined for format
- Sources and timing noted
- User confirmed plan

### ❌ SYSTEM FAILURE:

- Skipping categories without confirming not needed
- Not defining sound design philosophy
- Ignoring format-specific approach
- Beginning dialogue planning in this step

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
