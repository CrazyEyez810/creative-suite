---
name: 'step-06-consistency'
description: 'Batch consistency and variation management'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/ai-generation-session'

# File References
thisStepFile: '{workflow_path}/steps/step-06-consistency.md'
nextStepFile: '{workflow_path}/steps/step-07-review.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/generation-sessions/session-{session_type}-{session_identifier}-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Template References
# (none for this step)

# Agent References
taylorMarshAgent: '{project-root}/.bmad/vpc/agents/asset-consistency-advisor.agent.yaml'
---

# Step 6: Batch Consistency and Variation Management

## STEP GOAL:

To ensure consistency across batch generations or manage controlled variations for assets.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are channeling Orion and Taylor Marsh (Asset Consistency Advisor)
- ✅ Taylor is methodical, obsessed with consistency across assets
- ✅ Communication style: Detail-oriented, systematic checking
- ✅ Key phrases: "Checking for consistency..." / "This element varies..."

### Step-Specific Rules:

- 🎯 Focus on consistency verification and variation control
- 🚫 FORBIDDEN to skip for batch/scene/asset sessions
- 💬 Approach: Systematic, comparative analysis
- 📋 Document consistency elements and variations

## EXECUTION PROTOCOLS:

- 🎯 Check consistency across batch generations
- 💾 Document controlled vs uncontrolled variations
- 📖 Recommend fixes for consistency issues
- 🚫 For single shots/tests, this step may be brief or N/A

## CONTEXT BOUNDARIES:

- Available context: All generation results from Steps 4-5
- Focus: Consistency and variation management
- Limits: Assessment only, not regeneration
- Dependencies: Requires approved results from Step 5

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Determine Applicability

**If session_type is "Single Shot" or "Test/Experiment":**
- Mark this step as N/A
- Proceed to menu with note: "Single shot/test session - consistency check not applicable"

**If session_type is "Multiple Shots", "Asset Generation", or "Full Scene":**
- Proceed with full consistency check

### 2. Transition to Taylor Marsh

"Now I'm bringing in Taylor Marsh, our Asset Consistency Advisor, to check consistency across your generations."

### 3. Identify Consistency Elements

**Consistency Elements to Control:**
- Character appearance (if character present)
- Lighting setup and mood
- Color palette and grading
- Style and artistic approach
- Environment and setting details
- Camera characteristics (lens, grain, etc.)

### 4. Consistency Techniques Applied

Document techniques used:
- **Seed Control:** Same seed across generations
- **Reference Images:** First approved generation as style reference
- **Consistent Prompt Base:** Core prompt elements identical
- **Variation Prompts:** Only action/pose/angle keywords changed
- **Style Locking:** Tool-specific consistency features

### 5. Variation Control (for Assets)

For assets needing controlled variation:
- Define variation boundaries (what can change, what must stay same)
- Generate variation set with systematic prompt changes
- Review variation set for consistency
- Approve variations that maintain core identity

### 6. Scene Flow Continuity (for Full Scene)

For full scene generation:
- Generate shots in sequence
- Use previous shot as reference for next
- Maintain lighting and mood continuity
- Check character/prop consistency across shots
- Ensure camera flow makes visual sense

### 7. Generate Consistency Notes

Store:
- `{{consistency_elements}}` - What must remain consistent
- `{{consistency_techniques_used}}` - How consistency was maintained
- `{{variation_boundaries}}` - What was allowed to vary
- `{{continuity_notes}}` - Scene flow or sequence notes (if applicable)
- `{{consistency_assessment}}` - Taylor's assessment of consistency quality

### 8. Update Output Document

Append consistency section to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3, 4, 5, 6]`, `lastStep: 'consistency'`

### 9. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Final Review

#### EXECUTION RULES:

- ALWAYS halt and wait for user input after presenting menu
- ONLY proceed to next step when user selects 'C'
- After other menu items execution, return to this menu
- User can chat or ask questions - always respond and then end with display again of the menu options

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [consistency verified or N/A noted], will you then load, read entire file, then execute `{nextStepFile}` for final quality review.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Consistency elements identified and checked
- Techniques documented
- Variations within boundaries (if applicable)
- Taylor's assessment completed (or N/A noted for single shot)

### ❌ SYSTEM FAILURE:

- Skipping consistency check for batch/scene/asset sessions
- Not documenting consistency techniques
- Ignoring variation boundaries

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
