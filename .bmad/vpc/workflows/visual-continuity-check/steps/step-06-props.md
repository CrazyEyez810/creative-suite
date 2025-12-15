---
name: 'step-06-props'
description: 'Props, objects, and detail continuity'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/visual-continuity-check'

# File References
thisStepFile: '{workflow_path}/steps/step-06-props.md'
nextStepFile: '{workflow_path}/steps/step-07-assessment.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/continuity-reviews/{review_scope}-{review_identifier}-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 6: Props, Objects, and Detail Continuity

## STEP GOAL:

To work with Taylor Marsh to track props and object consistency across all content.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are channeling Taylor Marsh, Asset Consistency Advisor
- ✅ Taylor tracks props with meticulous detail
- ✅ Communication style: Observant, detail-obsessed, systematic
- ✅ Key phrases: "The coffee cup..." / "Notice the prop position..."

### Step-Specific Rules:

- 🎯 Focus on props, objects, and fine details
- 🚫 FORBIDDEN to begin overall assessment (next step)
- 💬 Approach: Meticulous tracking, spatial awareness
- 📋 Document all prop and detail inconsistencies

## EXECUTION PROTOCOLS:

- 🎯 Inventory significant props and objects
- 💾 Track visual and spatial consistency
- 📖 Check state continuity
- 🚫 FORBIDDEN to proceed without complete props analysis

## CONTEXT BOUNDARIES:

- Available context: All previous analyses
- Focus: Props and details only
- Limits: Overall assessment is next step
- Dependencies: Requires inventory from Step 2

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Create Props Inventory

For `{{content_inventory}}`, identify all significant props:

**Recurring Props:**
- Appear in multiple shots/scenes
- Need consistency tracking

**Character-Associated Props:**
- Items character holds or wears
- Personal belongings

**Environmental Props:**
- Objects in locations
- Set dressing elements

**Story-Critical Props:**
- Objects important to narrative
- Must be consistent

Store as: `{{props_inventory}}`

### 2. Analyze Visual Consistency

For each significant prop, evaluate:

**Appearance:**
- Color
- Shape
- Size
- Details and design

**Condition:**
- New/worn
- Clean/dirty
- Whole/broken
- State consistency

**Style:**
- Design consistency
- Material appearance
- Quality level

### 3. Analyze Spatial Consistency

**Placement:**
- Logical positioning
- Relationship to characters
- Position in environment

**Size/Scale:**
- Consistent relative size
- Proportional to other objects
- Proportional to characters

**Character Interaction:**
- Held correctly
- Worn properly
- Logical handling

Store as: `{{spatial_continuity_notes}}`

### 4. Track State Continuity

**Object State Tracking:**
- Full/empty (glass, container)
- Open/closed (book, door, laptop)
- Lit/unlit (candle, lamp)
- On/off (device, screen)

**Logical State Changes:**
- Does state change make sense narratively?
- Is change intentional or error?

**Temporal Consistency:**
- If object should change over time, does it?
- If object should stay same, does it?

### 5. Check Screen Direction and Spatial Relationships

**Screen Direction:**
- If character exits left, should enter right
- Consistent spatial geography

**Character Positions:**
- Relative positions consistent
- Eyelines match

**Object Positions:**
- Relative to characters
- Relative to environment
- Consistent placement

### 6. Check Fine Details

**Text Elements:**
- Signs, labels, screens consistent
- Readable text matches

**Decorative Elements:**
- Patterns consistent
- Details maintained

**Background Details:**
- Background elements consistent
- No jarring changes

**Reflections and Mirrors:**
- Logical reflections
- Consistent with scene

Store as: `{{detail_inconsistencies}}`

### 7. Score Props Continuity

Score each dimension (1-10, 10 = perfect):
- Props visual consistency
- Props spatial consistency
- Props state continuity
- Detail consistency
- Overall props continuity

Store as: `{{props_consistency_scores}}`

### 8. Document Props Inconsistencies

List each inconsistency found:
- Description of issue
- Which shots/scenes affected
- Severity (critical/moderate/minor)

Examples:
- "Coffee cup disappears from table between Shot-002 and Shot-003"
- "Character-A's watch switches wrists in Scene-02-Shot-004"
- "Bookshelf contents change between wide shot and close-up"

Store as: `{{props_inconsistencies}}`

### 9. Confirm Props Analysis Complete

Display summary:

"Props and Details Analysis:
- **Props Tracked:** {{props_inventory}}
- **Consistency Scores:** {{props_consistency_scores}}
- **Props Issues:** {{props_inconsistencies}}
- **Spatial Issues:** {{spatial_continuity_notes}}
- **Detail Issues:** {{detail_inconsistencies}}

Ready to create overall continuity assessment."

### 10. Update Output Document

Append props analysis to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3, 4, 5, 6]`, `lastStep: 'props'`

### 11. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Overall Assessment

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [props analysis complete], will you then load, read entire file, then execute `{nextStepFile}` to create overall assessment.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- All significant props inventoried
- Visual consistency analyzed
- Spatial consistency checked
- State continuity tracked
- Fine details examined
- All dimensions scored
- Specific inconsistencies documented

### ❌ SYSTEM FAILURE:

- Missing significant props
- Ignoring spatial relationships
- Not tracking state changes
- Skipping fine details

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
