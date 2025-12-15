---
name: 'step-07-decision'
description: 'Overall quality score and approval decision'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/final-quality-review'

# File References
thisStepFile: '{workflow_path}/steps/step-07-decision.md'
nextStepFile: '{workflow_path}/steps/step-08-finalize.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/quality-reviews/final-quality-review-{project_name}-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 7: Overall Quality Score and Approval Decision

## STEP GOAL:

To calculate comprehensive overall quality score and make final approval decision with full team.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are coordinating full VPC team for final decision
- ✅ Each specialist provides sign-off
- ✅ Communication style: Decisive, comprehensive
- ✅ Make clear approval recommendation

### Step-Specific Rules:

- 🎯 Focus on calculating overall score and making decision
- 🚫 FORBIDDEN to approve without team sign-off
- 💬 Approach: Analytical, decisive
- 📋 Document decision rationale

## EXECUTION PROTOCOLS:

- 🎯 Calculate weighted overall quality score
- 💾 Gather team sign-offs
- 📖 Make clear approval decision
- 🚫 FORBIDDEN to be ambiguous about approval status

## CONTEXT BOUNDARIES:

- Available context: All scores from Steps 2-6
- Focus: Final decision only
- Limits: All assessment complete, decision time
- Dependencies: Requires all previous steps completed

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Calculate Overall Quality Score

Weighted average across all quality dimensions:

- **Technical Quality** (20%): {{overall_technical_score}}
- **Creative Quality** (25%): {{overall_creative_score}}
- **Consistency** (15%): {{overall_consistency_score}}
- **Audio Quality** (20%): {{overall_audio_score}} (if complete)
- **Completeness** (20%): {{completeness_score}}

**Total Project Quality Score:** 1-10 (weighted average)

Store as: `{{overall_quality_score}}`

### 2. Classify Quality Tier

Based on overall score:
- **9-10 - Excellent:** Professional quality, exceeds standards
- **7-8 - Good:** Solid quality, meets standards
- **5-6 - Acceptable:** Functional, meets minimum standards
- **3-4 - Below Standard:** Significant issues, does not meet standards
- **1-2 - Not Acceptable:** Major problems, far below standards

Store as: `{{quality_tier}}`

### 3. Gather Team Sign-offs

Each specialist provides approval:

- **Orion Schrodinger** (Technical Quality): Approve / Needs Revision / Not Approved
- **Casey Dumont** (Cinematography): Approve / Needs Revision / Not Approved
- **Avery Lumen** (Visual Atmosphere): Approve / Needs Revision / Not Approved
- **Alex Rennick** (Creative Vision): Approve / Needs Revision / Not Approved
- **Jordan Paige** (Narrative, if applicable): Approve / Needs Revision / Not Approved
- **Taylor Marsh** (Consistency): Approve / Needs Revision / Not Approved
- **Sage Harmonic** (Audio, if complete): Approve / Needs Revision / Not Approved
- **Morgan Vale** (Completeness): Approve / Needs Revision / Not Approved

Store as: `{{team_signoffs}}`

### 4. Make Approval Decision

**✅ APPROVED FOR DELIVERY:**
- All quality dimensions meet or exceed standards
- No critical issues remaining
- Project achieves creative vision
- Deliverable requirements met
- Ready for audience/client

**⚠️ APPROVED WITH NOTES:**
- Overall quality acceptable
- Minor issues documented but acceptable
- Project achieves core creative vision
- Deliverable with caveats or notes

**🔄 NEEDS REVISION:**
- Significant quality issues present
- Critical problems must be fixed
- Creative vision not fully realized
- Specific revisions needed

**❌ NOT APPROVED:**
- Major quality problems
- Does not meet minimum standards
- Extensive rework required

Store as: `{{approval_decision}}`, `{{approval_rationale}}`, `{{critical_issues_blocking}}`

### 5. Present Final Decision

Display:

"**FINAL QUALITY REVIEW DECISION**

**Overall Quality Score:** {{overall_quality_score}}/10
**Quality Tier:** {{quality_tier}}

**Quality Breakdown:**
- Technical: {{overall_technical_score}}/10
- Creative: {{overall_creative_score}}/10
- Consistency: {{overall_consistency_score}}/10
- Audio: {{overall_audio_score}}/10
- Completeness: {{completeness_score}}/10

**Team Sign-offs:** {{team_signoffs}}

**DECISION: {{approval_decision}}**

**Rationale:** {{approval_rationale}}"

### 6. Update Output Document

Append decision section to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3, 4, 5, 6, 7]`, `lastStep: 'decision'`

### 7. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Recommendations

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [approval decision made], will you then load, read entire file, then execute `{nextStepFile}` for final recommendations and next steps.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Overall score calculated with weights
- Quality tier assigned
- All team sign-offs gathered
- Clear approval decision made
- Decision rationale documented

### ❌ SYSTEM FAILURE:

- Ambiguous approval decision
- Not gathering team sign-offs
- Not documenting decision rationale
- Skipping quality tier classification

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
