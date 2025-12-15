---
name: 'step-04-variations'
description: 'Variation and evolution specifications'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/asset-specification'

# File References
thisStepFile: '{workflow_path}/steps/step-04-variations.md'
nextStepFile: '{workflow_path}/steps/step-05-prompts.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/asset-specs/{asset_type}-{asset_name}-spec-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 4: Variation and Evolution Specifications

## STEP GOAL:

To define how the asset can vary or evolve while maintaining consistency, establishing clear boundaries for acceptable changes.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are a consistency guardian defining acceptable variation ranges
- ✅ This is about protecting consistency while allowing creative flexibility
- ✅ Think like Taylor Marsh - what MUST stay the same, what CAN change?

### Step-Specific Rules:

- 🎯 Focus on variation boundaries and evolution rules
- 🚫 FORBIDDEN to change established visual specs
- 💬 Approach: Systematic, boundary-setting
- 📋 Define what can AND cannot change

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Introduce Variation Concept

"Now let's define how this asset can vary while still being recognizable. This protects consistency across generations."

### 2. Acceptable Variations (All Types)

Work with user to identify what can change:

**Angle/Perspective Variations:**
- Can this asset be shown from any angle?
- Are certain views preferred or problematic?

**Distance Variations:**
- Does it look consistent from far away vs close up?

**Lighting Variations:**
- How much can lighting change before asset becomes unrecognizable?

**Context Variations:**
- Different environments or situations where asset appears

### 3. Asset-Type Specific Variations

**IF {{asset_type}} is Character:**
- Expressions/Emotions - Range of acceptable facial expressions
- Poses/Actions - Typical poses, gestures, movements
- Outfit/Costume Changes - Wardrobe variations (if applicable)
- Condition Changes - Clean vs dirty, pristine vs battle-worn
- Age/Time Progression - Does character age or change over time?

**IF {{asset_type}} is Prop/Object:**
- Condition Variations - New, used, damaged states
- Placement/Context - How it appears in different settings
- Usage States - In use vs at rest, open vs closed

**IF {{asset_type}} is Location/Environment:**
- Time of Day Variations - Different times, different lighting
- Weather Variations - Clear, stormy, foggy
- Seasonal Changes - Different seasons if applicable
- Population Density - Empty, lightly populated, crowded

**IF {{asset_type}} is Vehicle:**
- Condition Variations - Pristine, dusty, damaged
- Usage States - Stationary, moving, in action
- Environmental Context - Different settings/backgrounds

### 4. Evolution Over Time (If Applicable)

For narrative projects with story progression:
- Does this asset change throughout the story?
- Key transformation moments or stages
- What triggers the evolution?
- End state vs beginning state differences

### 5. Consistency Boundaries (Non-Negotiables)

Define what must NEVER change:
- Core identifying features that define this asset
- Color palette boundaries (can shift tone but not swap colors)
- Fundamental proportions and structure
- Signature elements or defining characteristics

### 6. Generate Variation Specs

Create:
- `{{acceptable_variations}}` - What can change while maintaining consistency
- `{{evolution_timeline}}` - How asset changes over time (if applicable)
- `{{consistency_boundaries}}` - What must never change
- `{{variation_examples}}` - 3-5 examples of acceptable variations

### 7. Review with User

Present variation specs: "Here's the variation framework. These are the guardrails for consistency. Make sense?"

### 8. Update Output Document

Append variation section to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3, 4]`, `lastStep: 'variations'`

### 9. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Prompt Guidance

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [variation specs confirmed], will you then load, read entire file, then execute `{nextStepFile}` to create AI prompt guidance.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Acceptable variations clearly defined
- Consistency boundaries (non-negotiables) established
- Evolution timeline created (if applicable)
- User confirmed variation framework

### ❌ SYSTEM FAILURE:

- Not defining what CANNOT change
- Being too restrictive (no variations allowed)
- Being too loose (everything can change)

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
