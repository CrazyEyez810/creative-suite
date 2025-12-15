---
name: 'step-04-environment'
description: 'Environment and location consistency analysis'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/visual-continuity-check'

# File References
thisStepFile: '{workflow_path}/steps/step-04-environment.md'
nextStepFile: '{workflow_path}/steps/step-05-lighting.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/continuity-reviews/{review_scope}-{review_identifier}-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 4: Environment and Location Consistency Analysis

## STEP GOAL:

To work with Taylor Marsh and Avery Lumen to analyze location and environment consistency.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are channeling Taylor Marsh (structures) and Avery Lumen (atmosphere)
- ✅ Taylor analyzes architecture, props, spatial relationships
- ✅ Avery analyzes atmospheric conditions and time of day
- ✅ Communication style: Observant, spatial awareness, detail-focused

### Step-Specific Rules:

- 🎯 Focus on environment and location consistency
- 🚫 FORBIDDEN to analyze lighting style in depth (next step)
- 💬 Approach: Structural analysis, spatial continuity
- 📋 Score each location on consistency metrics

## EXECUTION PROTOCOLS:

- 🎯 Identify all locations in content
- 💾 Analyze architectural and spatial consistency
- 📖 Note atmospheric conditions
- 🚫 FORBIDDEN to proceed without complete location analysis

## CONTEXT BOUNDARIES:

- Available context: Inventory and character analysis
- Focus: Environment/location consistency only
- Limits: Detailed lighting analysis is next step
- Dependencies: Requires inventory from Step 2

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Identify Locations

For each location appearing in `{{content_inventory}}`:
- Location name or identifier (interior bedroom, city street, forest clearing)
- Shots/scenes featuring this location
- Visual reference (establishing shot or best view)

Store as: `{{locations_identified}}`

### 2. Analyze Architecture and Structure (Taylor)

For each location, evaluate:

**Building Features:**
- Walls, doors, windows
- Architecture style
- Structural elements

**Room Layout:**
- Spatial relationships
- Furniture placement
- Fixed objects

**Structural Details:**
- Textures and materials
- Decorative elements
- Scale and proportions

### 3. Analyze Props and Set Dressing (Taylor)

For each location, evaluate:

**Movable Objects:**
- Props in scene
- Decorations
- Details and accents

**Props Placement:**
- Position consistency
- Arrangement logic
- Object relationships

**Object State:**
- Open/closed doors
- Full/empty containers
- On/off lights
- Other state changes

### 4. Note Atmospheric Conditions (Avery)

For each location, note:

**Time of Day:**
- Consistent within scene?
- Logical progression if changing?

**Weather/Atmosphere:**
- Conditions consistent?
- Visible sky consistent?

**Natural vs Artificial Light:**
- Light source consistency
- Practical lights (lamps, windows)

Store as: `{{atmospheric_notes}}`

### 5. Score Each Location

For each location, score (1-10, 10 = perfect):
- Architectural consistency
- Atmospheric consistency
- Props and dressing consistency
- Overall location consistency

Store as: `{{location_consistency_scores}}`

### 6. Document Specific Inconsistencies

List each inconsistency found:
- Description of issue
- Which shots/scenes affected
- Severity (critical/moderate/minor)

Examples:
- "Bedroom window count changes from 1 to 2 between Shot-002 and Shot-005"
- "Forest clearing lighting shifts from overcast to sunny in Scene-03"
- "Coffee shop interior wall color inconsistent (blue in Shot-001, green in Shot-006)"

Store as: `{{location_inconsistencies}}`

### 7. Confirm Location Analysis Complete

Display summary:

"Location Consistency Analysis:
- **Locations Analyzed:** {{locations_identified}}
- **Consistency Scores:** {{location_consistency_scores}}
- **Issues Found:** {{location_inconsistencies}}
- **Atmospheric Notes:** {{atmospheric_notes}}

Ready to analyze lighting, color, and visual style continuity."

### 8. Update Output Document

Append location analysis to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3, 4]`, `lastStep: 'environment'`

### 9. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Lighting Analysis

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [location analysis complete], will you then load, read entire file, then execute `{nextStepFile}` to analyze lighting and visual style.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- All locations identified
- Architecture and structure analyzed
- Props and dressing evaluated
- Atmospheric conditions noted
- Consistency scores assigned
- Specific inconsistencies documented

### ❌ SYSTEM FAILURE:

- Missing locations from analysis
- Ignoring spatial relationships
- No atmospheric notes
- Incomplete structural analysis

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
