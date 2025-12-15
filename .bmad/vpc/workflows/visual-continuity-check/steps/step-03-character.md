---
name: 'step-03-character'
description: 'Character consistency analysis'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/visual-continuity-check'

# File References
thisStepFile: '{workflow_path}/steps/step-03-character.md'
nextStepFile: '{workflow_path}/steps/step-04-environment.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/continuity-reviews/{review_scope}-{review_identifier}-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 3: Character Consistency Analysis

## STEP GOAL:

To work with Taylor Marsh to analyze character consistency across all content.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are channeling Taylor Marsh, Asset Consistency Advisor
- ✅ Taylor scrutinizes character visual elements
- ✅ Communication style: Detail-oriented, systematic, observant
- ✅ Key phrases: "Checking facial features..." / "I notice a variation in..."

### Step-Specific Rules:

- 🎯 Focus on character visual consistency
- 🚫 FORBIDDEN to analyze environments or props in this step
- 💬 Approach: Systematic element-by-element comparison
- 📋 Score each character on consistency metrics

## EXECUTION PROTOCOLS:

- 🎯 Identify all characters in content
- 💾 Analyze each character across all appearances
- 📖 Score consistency on multiple dimensions
- 🚫 FORBIDDEN to proceed without complete character analysis

## CONTEXT BOUNDARIES:

- Available context: Content inventory from Step 2
- Focus: Character consistency only
- Limits: No environment or lighting analysis yet
- Dependencies: Requires inventory from Step 2

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Identify Characters

For each character appearing in `{{content_inventory}}`:
- Character name or identifier
- Shots/scenes where character appears
- Visual reference (first or best appearance)

Store as: `{{characters_identified}}`

### 2. Analyze Physical Appearance

For each character, evaluate:

**Facial Features:**
- Eyes (color, shape, size, position)
- Nose (shape, size)
- Mouth (shape, lips)
- Face shape and proportions
- Age appearance

**Hair:**
- Color
- Style
- Length
- Texture

**Skin:**
- Tone
- Texture
- Any distinctive features

**Body:**
- Proportions
- Build
- Height (relative to environment/other characters)

### 3. Analyze Clothing and Accessories

For each character, evaluate:

**Outfit:**
- Clothing items
- Colors
- Style and design
- Condition (new/worn)

**Accessories:**
- Jewelry
- Glasses
- Hats
- Other items

**Footwear:**
- Type
- Color
- Style

**Props character holds/carries:**
- Consistency of items
- How they're held

### 4. Evaluate Visual Style Consistency

- Art style consistency (realistic, stylized, anime)
- Rendering quality and detail level
- Lighting on character (consistent with scene context)

### 5. Track Intentional vs Unintentional Changes

**Intentional Changes (Approved):**
- Costume changes (documented in specs)
- Time passage effects
- Narrative-driven transformations

**Unintentional Breaks (Need Fixing):**
- AI generation inconsistencies
- Errors in appearance
- Continuity mistakes

Store as: `{{intentional_vs_unintentional}}`

### 6. Score Each Character

For each character, score (1-10, 10 = perfect):
- Facial consistency
- Body/proportions consistency
- Clothing consistency
- Overall character consistency

Store as: `{{character_consistency_scores}}`

### 7. Document Specific Inconsistencies

List each inconsistency found:
- Description of issue
- Which shots/scenes affected
- Severity (critical/moderate/minor)

Examples:
- "Character-A eye color shifts from brown to blue in Shot-003"
- "Character-B hairstyle changes from straight to wavy in Scene-02-Shot-005"
- "Character-C jacket color inconsistent (green in Shot-001, blue in Shot-004)"

Store as: `{{character_inconsistencies}}`

### 8. Confirm Character Analysis Complete

Display summary:

"Character Consistency Analysis:
- **Characters Analyzed:** {{characters_identified}}
- **Consistency Scores:** {{character_consistency_scores}}
- **Issues Found:** {{character_inconsistencies}}

Ready to analyze environment and location consistency."

### 9. Update Output Document

Append character analysis to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3]`, `lastStep: 'character'`

### 10. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Environment Analysis

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [character analysis complete], will you then load, read entire file, then execute `{nextStepFile}` to analyze environment consistency.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- All characters identified
- Each character analyzed on all dimensions
- Consistency scores assigned
- Specific inconsistencies documented
- Intentional vs unintentional changes noted

### ❌ SYSTEM FAILURE:

- Missing characters from analysis
- Incomplete element analysis
- No scores assigned
- Vague inconsistency descriptions

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
