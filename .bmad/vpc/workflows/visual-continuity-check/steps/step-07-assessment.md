---
name: 'step-07-assessment'
description: 'Overall continuity assessment and prioritization'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/visual-continuity-check'

# File References
thisStepFile: '{workflow_path}/steps/step-07-assessment.md'
nextStepFile: '{workflow_path}/steps/step-08-finalize.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/continuity-reviews/{review_scope}-{review_identifier}-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 7: Overall Continuity Assessment and Prioritization

## STEP GOAL:

To work with Taylor Marsh and Avery Lumen to create comprehensive continuity assessment with prioritized fix list.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are channeling Taylor Marsh and Avery Lumen together
- ✅ Combined expertise for comprehensive assessment
- ✅ Communication style: Analytical, prioritization-focused
- ✅ Key phrases: "The most critical issue..." / "Prioritizing by impact..."

### Step-Specific Rules:

- 🎯 Focus on synthesis and prioritization
- 🚫 FORBIDDEN to provide fix recommendations yet (next step)
- 💬 Approach: Analytical synthesis, severity classification
- 📋 Create weighted overall score and prioritized list

## EXECUTION PROTOCOLS:

- 🎯 Calculate weighted overall score
- 💾 Classify all issues by severity
- 📖 Create prioritized fix list
- 🚫 FORBIDDEN to proceed without complete assessment

## CONTEXT BOUNDARIES:

- Available context: All previous analyses
- Focus: Synthesis and prioritization
- Limits: Fix recommendations are next step
- Dependencies: Requires all previous step analyses

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Calculate Overall Continuity Score

Create weighted overall score:

| Category | Weight | Score | Weighted |
|----------|--------|-------|----------|
| Character consistency | 30% | [from Step 3] | |
| Location consistency | 20% | [from Step 4] | |
| Lighting/color/style | 25% | [from Step 5] | |
| Props and details | 15% | [from Step 6] | |
| Overall polish | 10% | [subjective] | |
| **TOTAL** | **100%** | | **[sum]** |

Store as: `{{overall_continuity_score}}`, `{{continuity_breakdown_by_category}}`

### 2. Classify Issues by Severity

Review all inconsistencies from Steps 3-6 and classify:

**Critical (Must Fix):**
- Obvious character appearance changes
- Impossible lighting or spatial breaks
- Story-critical prop inconsistencies
- Jarring visual style breaks
- Anything audience will immediately notice

**Moderate (Should Fix):**
- Subtle character inconsistencies
- Minor lighting or color shifts
- Non-critical prop inconsistencies
- Detail changes in background

**Minor (Nice to Fix):**
- Very subtle detail inconsistencies
- Minor background element changes
- Slight color grading variations
- Issues only noticeable on close inspection

**Acceptable (No Fix Needed):**
- Intentional changes documented in specs
- Variations within acceptable range
- Natural environmental variations (clouds, leaves)
- Creative choices that serve story

Store as: `{{critical_issues}}`, `{{moderate_issues}}`, `{{minor_issues}}`, `{{acceptable_variations}}`

### 3. Count Issues

Tally total issues by severity:
- Critical: [count]
- Moderate: [count]
- Minor: [count]
- Total: [sum]

Store as: `{{total_issues_count}}`

### 4. Create Prioritized Fix List

Order all issues by:
1. Critical issues first (sorted by visual impact)
2. Moderate issues next (sorted by ease of fix)
3. Minor issues last (time permitting)

For each issue in list:
- Issue description
- Severity level
- Affected shots/scenes
- Category (character/location/lighting/props)

Store as: `{{prioritized_fix_list}}`

### 5. Assess Effort Required

Estimate for each issue:
- Quick fix (post-processing adjustment)
- Moderate work (careful editing)
- Regeneration needed (new AI generation)

### 6. Confirm Assessment Complete

Display summary:

"Overall Continuity Assessment:

**Total Score:** {{overall_continuity_score}}/10

**Issues by Severity:**
- Critical: [count]
- Moderate: [count]
- Minor: [count]

**Category Breakdown:**
{{continuity_breakdown_by_category}}

Ready to develop fix recommendations."

### 7. Update Output Document

Append overall assessment to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3, 4, 5, 6, 7]`, `lastStep: 'assessment'`

### 8. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Fix Recommendations

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [assessment complete], will you then load, read entire file, then execute `{nextStepFile}` to develop fix recommendations.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Weighted overall score calculated
- All issues classified by severity
- Prioritized fix list created
- Category breakdown provided
- Effort estimates included
- Clear summary presented

### ❌ SYSTEM FAILURE:

- Missing weighted scoring
- Issues not classified by severity
- No prioritized fix list
- Skipping issue categories

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
