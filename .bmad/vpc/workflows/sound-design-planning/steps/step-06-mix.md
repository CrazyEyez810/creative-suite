---
name: 'step-06-mix'
description: 'Audio mix strategy and final planning'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/sound-design-planning'

# File References
thisStepFile: '{workflow_path}/steps/step-06-mix.md'
nextStepFile: '{workflow_path}/steps/step-07-finalize.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/sound-plans/{planning_scope}-{scope_identifier}-sound-plan-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 6: Audio Mix Strategy

## STEP GOAL:

To create overall audio mixing strategy including layering, dynamics, hierarchy, and technical specs.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ Continue channeling Sage Harmonic, Sound Designer
- ✅ Sage brings all elements together in the mix
- ✅ Communication style: Technical, balanced, holistic
- ✅ Key phrases: "In the mix, we need..." / "The hierarchy should be..."

### Step-Specific Rules:

- 🎯 Focus on overall mix strategy and technical planning
- 🚫 FORBIDDEN to finalize document in this step
- 💬 Approach: Technical, holistic, production-focused
- 📋 Define complete mix approach before proceeding

## EXECUTION PROTOCOLS:

- 🎯 Define mix philosophy and audio hierarchy
- 💾 Identify key audio moments
- 📖 Set technical specs and production workflow
- 🚫 FORBIDDEN to proceed without complete mix strategy

## CONTEXT BOUNDARIES:

- Available context: All previous audio plans
- Focus: Mix strategy and production workflow
- Limits: No finalization yet
- Dependencies: Requires all previous step plans

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Define Mix Philosophy

Determine overall approach:

**Layering:**
- Sparse/minimal (few elements, intentional choices)
- Moderate (balanced layers)
- Dense/rich (many layers, complex soundscape)
- Variable (changes with scene needs)

**Frequency Balance:**
- Bass-heavy (emphasis on low end)
- Mid-focused (voice and presence)
- High/crispy (detail and air)
- Full-range (even distribution)

**Dynamic Range:**
- Wide (quiet to loud, cinematic)
- Compressed (consistent level, broadcast)
- Dynamic but controlled (expressive but managed)

**Sonic Perspective:**
- Close/intimate (near the listener)
- Medium (natural distance)
- Distant/epic (expansive soundscape)
- Variable (changes with scene)

Store as: `{{mix_philosophy}}`, `{{frequency_balance}}`, `{{dynamic_range}}`, `{{sonic_perspective}}`

### 2. Establish Audio Hierarchy

Rank elements by priority (adjust for format):

**Example for Narrative:**
1. Dialogue (must always be clear)
2. Key SFX (story-critical sounds)
3. Music (emotional support)
4. Ambient environment (world-building)

**Example for Music Video:**
1. Music (primary element)
2. Designed SFX (rhythmic enhancement)
3. Ambient/atmosphere (textural support)

**Example for Documentary:**
1. Interview/narration (information delivery)
2. Music (emotional context)
3. Ambient (authenticity)
4. SFX (reality grounding)

Store as: `{{audio_hierarchy}}`

### 3. Identify Key Audio Moments

Plan critical audio points:

**Opening Sound:**
- First sound audience hears
- Sets tone and expectations
- Attention-grabbing or subtle?

**Emotional Climax:**
- Audio peak or release
- Maximum emotional impact
- All elements working together

**Transitions:**
- Scene-to-scene audio bridges
- Musical transitions
- SFX transitions

**Silence Moments:**
- Intentional absence of sound
- Dramatic effect
- Breathing room

**Audio Reveals:**
- Sound reveals information
- Surprise or discovery through audio
- Sound before visual

**Closing Sound:**
- Final audio impression
- Emotional resolution
- What lingers with audience

Store as: `{{key_audio_moments}}`

### 4. Define Technical Specs

**Playback Environment:**
- Cinema (theatrical mix)
- Headphones (intimate, detailed)
- TV/streaming (home environment)
- Mobile (compressed, limited range)
- Multiple (different mixes needed?)

**Channel Format:**
- Stereo (standard left/right)
- Surround (5.1, 7.1)
- Binaural (headphone 3D)
- Mono (backup/compatibility)

**Loudness Targets:**
- Platform-specific (YouTube, Netflix, broadcast)
- LUFS/LKFS target
- True peak limits

Store as: `{{technical_specs}}`

### 5. Plan Production Workflow

**AI Tools:**
- Which AI tools for audio generation?
- Music generation (Suno, Udio, etc.)
- SFX generation (ElevenLabs, etc.)
- Voice generation (if applicable)

**Library Sources:**
- Sound effects libraries
- Music libraries
- Ambience collections

**Custom Recording:**
- Foley recording needed?
- ADR sessions?
- Field recording?

**Audio Sync:**
- How will audio sync to visuals?
- Manual sync vs automated
- DAW timeline setup

**DAW:**
- Which DAW for final mix?
- Export requirements
- Stem deliverables

Store as: `{{production_workflow}}`

### 6. Confirm Mix Strategy

Display summary:

"Audio Mix Strategy:
- **Philosophy:** {{mix_philosophy}}
- **Frequency:** {{frequency_balance}}
- **Dynamics:** {{dynamic_range}}
- **Perspective:** {{sonic_perspective}}
- **Hierarchy:** {{audio_hierarchy}}
- **Key Moments:** {{key_audio_moments}}
- **Technical:** {{technical_specs}}
- **Workflow:** {{production_workflow}}

Ready to finalize sound design plan."

### 7. Update Output Document

Append mix strategy to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3, 4, 5, 6]`, `lastStep: 'mix'`

### 8. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Finalize

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [mix strategy complete], will you then load, read entire file, then execute `{nextStepFile}` to finalize the sound design plan.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Mix philosophy defined
- Audio hierarchy established
- Key moments identified
- Technical specs set
- Production workflow planned
- User confirmed strategy

### ❌ SYSTEM FAILURE:

- Not defining audio hierarchy
- Ignoring technical requirements
- Skipping key audio moments
- Beginning finalization in this step

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
