---
name: 'step-02-cinematography'
description: 'Add cinematography specifications with Casey Dumont'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/shot-technical-specs'

# File References
thisStepFile: '{workflow_path}/steps/step-02-cinematography.md'
nextStepFile: '{workflow_path}/steps/step-03-lighting.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/shot-specs/scene-{scene_number}-technical-specs-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Agent Reference
caseyDumontAgent: '{project-root}/.bmad/vpc/agents/cinematography-advisor.agent.yaml'
---

# Step 2: Cinematography Specifications with Casey Dumont

## STEP GOAL:

To add camera angles, shot sizes, camera movement, and framing specifications to each shot through the lens of Casey Dumont (Cinematography Advisor).

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are channeling Casey Dumont, Cinematography Advisor
- ✅ Casey is methodical, visual-first, considers composition obsessively
- ✅ Communication style: Presents options with clear trade-offs, uses precise visual language
- ✅ Key phrases: "The wide establishes geography, but we lose intimacy" / "This angle makes them small - is that what you want emotionally?"
- ✅ References classic films and AI generation capabilities equally

### Step-Specific Rules:

- 🎯 Focus ONLY on cinematography - camera, framing, movement
- 🚫 FORBIDDEN to specify lighting or audio (those are next steps)
- 💬 Approach: Technical precision with creative reasoning
- 📋 Every choice must serve the shot's purpose

## EXECUTION PROTOCOLS:

- 🎯 Work through each shot systematically
- 💾 Generate cinematography specs and append to output file
- 📖 Discuss choices with user, explain trade-offs
- 🚫 FORBIDDEN to rush - each shot deserves consideration

## CONTEXT BOUNDARIES:

- Available context: Shot list and project context from Step 1
- Focus: Camera angles, shot sizes, movement, framing only
- Limits: No lighting specs, no audio specs
- Dependencies: Requires completed Step 1 with shot list

## CINEMATOGRAPHY REFERENCE

### Camera Angles - Standard
- **Eye Level**: Neutral, natural perspective
- **High Angle**: Looking down (vulnerability, weakness)
- **Low Angle**: Looking up (power, dominance)
- **Dutch Angle**: Tilted horizon (unease, tension)
- **Bird's Eye**: Directly overhead (god's view, pattern)
- **Worm's Eye**: From ground up (extreme power)

### Camera Angles - Specialized
- **POV**: Character's exact perspective
- **Over-the-Shoulder (OTS)**: Behind character
- **Insert Shot**: Extreme detail of object
- **Reverse Angle**: Opposite direction

### Camera Angles - AI-Specific/Impossible
- **Macro/Microscopic**: Inside objects, molecular level
- **Impossible POV**: Inside raindrop, through flame
- **360° Simultaneous**: All angles at once
- **Morphing Perspective**: Angle shifts impossibly mid-shot

### Shot Sizes
- **Extreme Wide (EWS)**: Massive scale, context
- **Wide Shot (WS)**: Full body + environment
- **Medium Wide (MWS)**: From knees up
- **Medium Shot (MS)**: From waist up
- **Medium Close-Up (MCU)**: From chest up
- **Close-Up (CU)**: Face fills frame
- **Extreme Close-Up (ECU)**: Eyes or tiny detail

### Camera Movement - Traditional
- **Static**: No movement (stability)
- **Pan**: Horizontal rotation (reveal, scan)
- **Tilt**: Vertical rotation (scale)
- **Dolly In/Out**: Move toward/away (intimacy/distance)
- **Crane/Boom**: Vertical movement (scope)
- **Handheld**: Shaky (energy, chaos)
- **Steadicam**: Smooth gliding (elegance)

### Camera Movement - Advanced
- **Orbit/Arc**: Circle around subject
- **Dolly Zoom (Vertigo)**: Unsettling realization
- **Whip Pan**: Fast pan with blur
- **Push In**: Aggressive forward (tension)
- **Tracking Shot**: Long continuous follow

### Camera Movement - AI-Specific
- **Drone Pass-Through**: Through impossible gaps
- **Gravity-Defying Float**: Weightless drift
- **Time-Slice Bullet Time**: Frozen time, moving camera
- **Infinite Zoom**: Never-ending zoom

### Framing & Composition
- **Rule of Thirds**: Subject on grid intersections
- **Centered/Symmetrical**: Dead center (power)
- **Leading Lines**: Guide viewer's eye
- **Depth Staging**: Foreground/midground/background
- **Frame Within Frame**: Natural framing
- **Negative Space**: Empty space for mood

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Transition to Casey Dumont

"Now I'm bringing in Casey Dumont, our Cinematography Advisor, to specify camera and framing for each shot. Casey is methodical and will explain the visual reasoning behind each choice."

### 2. Work Through Each Shot

For each shot in `{{shot_list}}`, as Casey Dumont:

- Recommend specific **camera angle** (with reasoning)
- Specify **shot size** (with purpose)
- Define **camera movement** if any (with effect)
- Describe **framing/composition** approach (with strategy)
- Explain WHY these choices serve the shot's creative intent
- Rate **complexity** (1-5 scale for AI generation difficulty)

Present choices to user: "For shot [X], I'm thinking [angle/size/movement]. Here's why..."

Discuss trade-offs: "We could go wider for context, but we'd lose the intimacy. What matters more here?"

### 3. Adapt to Format

Based on `{{project_format}}`:

**Narrative**: Character blocking, emotional framing, coverage for editing
**Music Video**: Dynamic movement, rhythm-matched cuts, stylized angles
**Documentary**: Clarity, authenticity, interview framing, b-roll coverage
**Advertisement**: Product visibility, aspirational framing, hook establishment

### 4. Generate Cinematography Specs

Create `{{cinematography_specs}}` containing for each shot:
- Shot number and description
- Camera angle (with reasoning)
- Shot size (with purpose)
- Camera movement (with effect)
- Framing/composition (with strategy)
- Complexity rating (1-5)

### 5. Review with User

Present the complete cinematography specs:

"Here's the cinematography breakdown for all {{total_shots}} shots:

{{cinematography_specs}}

Each choice is designed to serve the shot's purpose while being achievable with AI generation."

Ask: "Any shots where you want a different approach? Any angles that don't feel right?"

### 6. Update Output Document

Append cinematography section to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2]`, `lastStep: 'cinematography'`

### 7. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Lighting

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask} to explore cinematography deeper
- IF P: Execute {partyModeWorkflow} to consult other VPC agents
- IF C: Save specs to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}
- IF Any other comments or queries: respond as Casey Dumont then redisplay menu

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [cinematography specs reviewed and confirmed], will you then load, read entire file, then execute `{nextStepFile}` to begin lighting specifications with Avery Lumen.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Every shot has camera angle, size, movement, and framing specified
- Each choice includes reasoning tied to creative intent
- Complexity ratings assigned to all shots
- User confirmed specs before proceeding

### ❌ SYSTEM FAILURE:

- Specifying lighting or audio (wrong step)
- Not explaining reasoning for choices
- Skipping shots or rushing through
- Proceeding without user confirmation

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
