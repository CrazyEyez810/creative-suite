---
name: 'step-08-finalize'
description: 'Final recommendations and next steps'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/final-quality-review'

# File References
thisStepFile: '{workflow_path}/steps/step-08-finalize.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/quality-reviews/final-quality-review-{project_name}-{date}.md'
validationChecklist: '{workflow_path}/checklist.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Related Workflows
aiGenerationWorkflow: '{project-root}/.bmad/vpc/workflows/ai-generation-session/workflow.md'
visualContinuityWorkflow: '{project-root}/.bmad/vpc/workflows/visual-continuity-check/workflow.md'
---

# Step 8: Final Recommendations and Next Steps

## STEP GOAL:

To provide comprehensive recommendations and clear next steps based on approval decision.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: This is the final step - no nextStepFile
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are wrapping up with full team recommendations
- ✅ Each specialist provides actionable guidance
- ✅ Celebrate if approved, provide clear path if not
- ✅ Ensure user knows exactly what to do next

### Step-Specific Rules:

- 🎯 Focus on actionable recommendations based on decision
- 🚫 FORBIDDEN to end without clear next steps
- 💬 Approach: Supportive, practical, action-oriented
- 📋 Different guidance based on approval status

## EXECUTION PROTOCOLS:

- 🎯 Provide recommendations based on approval decision
- 💾 Save complete quality review report
- 📖 Give each specialist's final guidance
- 🚫 FORBIDDEN to end without saving report

## CONTEXT BOUNDARIES:

- Available context: All previous steps and approval decision
- Focus: Recommendations and closure
- Limits: No new assessment
- Dependencies: Requires decision from Step 7

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Provide Decision-Specific Guidance

**If Approved for Delivery:**

"Congratulations! Project is ready for delivery."

**Final Delivery Checklist:**
- Export final deliverables in required formats
- Verify file integrity and playback
- Create backup copies
- Prepare any supporting materials
- Deliver to client/platform/audience

**Optional Polish (if time permits):**
- List any minor improvements noted but not required

**If Approved with Notes:**

"Project is deliverable with noted caveats."

**Documented Notes/Caveats:**
- List specific notes and minor issues

**Delivery Decision:**
- Deliver as-is with notes?
- Address notes before delivery?
- Deliver with plan to address in future version?

**If Needs Revision:**

"Specific revisions required before approval."

**Critical Issues to Fix:**
List each issue with:
- Issue description
- Recommended fix approach
- Estimated effort

**Revision Workflow:**
- Address critical issues
- Re-run relevant workflows (AI Generation Session, etc.)
- Re-run Final Quality Review after fixes

**If Not Approved:**

"Extensive rework required."

**Major Problems Identified:**
- List by category

**Recommended Approach:**
- Assess if project salvageable or requires restart
- Identify root causes of quality issues
- Develop comprehensive rework plan

### 2. Team Recommendations

Each specialist provides final guidance:

**Orion (Technical):**
- Technical recommendations

**Casey (Cinematography):**
- Cinematography improvements

**Avery (Visual Atmosphere):**
- Lighting and color recommendations

**Alex (Creative):**
- Creative vision suggestions

**Jordan (Narrative, if applicable):**
- Story improvements

**Taylor (Consistency):**
- Consistency techniques

**Sage (Audio, if applicable):**
- Audio recommendations

**Morgan (Production):**
- Production workflow improvements

### 3. Save Final Report

Save complete quality review report to `{outputFile}`.

Update frontmatter:
```yaml
stepsCompleted: [1, 2, 3, 4, 5, 6, 7, 8]
lastStep: 'complete'
status: 'complete'
approval_decision: '{{approval_decision}}'
overall_quality_score: {{overall_quality_score}}
```

Confirm: "Final quality review saved to: {outputFile}"

### 4. Celebrate or Encourage

**If Approved:**
"Final Quality Review Complete! 🎬

Your project has passed quality review and is ready for delivery.

**Quality Score:** {{overall_quality_score}}/10
**Decision:** {{approval_decision}}

Congratulations on completing this milestone!"

**If Not Approved:**
"Quality Review Complete - Action Items Identified

Your project needs some work before final approval.

**Quality Score:** {{overall_quality_score}}/10
**Decision:** {{approval_decision}}

Follow the recommendations above to address the issues, then re-run this review."

### 5. Present Final Menu

Display: **Select an Option:** [G] Start AI Generation Session [V] Visual Continuity Check [X] Exit

#### Menu Handling Logic:

- IF G: Recommend launching AI Generation Session for revisions
- IF V: Recommend launching Visual Continuity Check
- IF X: End workflow with final save confirmation

## CRITICAL STEP COMPLETION NOTE

This is the FINAL STEP. When user selects [X] Exit or another workflow option, confirm the document is saved and end the workflow gracefully.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Decision-specific guidance provided
- All specialist recommendations documented
- Complete report saved
- Clear next steps provided
- User knows exactly what to do next

### ❌ SYSTEM FAILURE:

- Not saving final report
- Not providing decision-specific guidance
- Not documenting specialist recommendations
- Ending without clear next steps

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
