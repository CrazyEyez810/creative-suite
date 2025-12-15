---
name: 'step-08-finalize'
description: 'Fix recommendations and action plan'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/visual-continuity-check'

# File References
thisStepFile: '{workflow_path}/steps/step-08-finalize.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/continuity-reviews/{review_scope}-{review_identifier}-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Related Workflows
aiGenerationWorkflow: '{project-root}/.bmad/vpc/workflows/ai-generation-session/workflow.md'
promptOptimizationWorkflow: '{project-root}/.bmad/vpc/workflows/prompt-optimization-lab/workflow.md'
---

# Step 8: Fix Recommendations and Action Plan

## STEP GOAL:

To work with Taylor Marsh, Avery Lumen, and Orion Schrodinger to develop fix strategies and action plan.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: This is the final step - no nextStepFile
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ Taylor provides consistency fix approaches
- ✅ Avery provides post-processing guidance
- ✅ Orion provides regeneration prompt optimization
- ✅ Communication style: Solution-oriented, practical, actionable

### Step-Specific Rules:

- 🎯 Focus on actionable fix recommendations
- 🚫 FORBIDDEN to end without clear action plan
- 💬 Approach: Practical solutions, clear next steps
- 📋 Provide specific guidance for each issue type

## EXECUTION PROTOCOLS:

- 🎯 Develop fix strategy for each issue
- 💾 Create action plan with timeline
- 📖 Save complete continuity report
- 🚫 FORBIDDEN to end without saving report

## CONTEXT BOUNDARIES:

- Available context: All previous steps and prioritized list
- Focus: Fix recommendations and action planning
- Limits: No new analysis
- Dependencies: Requires assessment from Step 7

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Develop Fix Strategies

For each issue in `{{prioritized_fix_list}}`, recommend approach:

**Regeneration Fixes (Orion):**
- Issue requires re-generating shot/asset
- Optimized prompt to fix issue
- Seed control or reference image recommendations
- Specific prompt adjustments for consistency
- Parameter tweaks

**Post-Processing Fixes (Avery/Taylor):**
- Issue can be fixed in post-production
- Color grading adjustments (Avery)
- Compositing or masking solutions
- Image editing recommendations
- Tools needed (Photoshop, After Effects, etc.)

**Shot Replacement:**
- Issue unfixable in current shot
- Use alternative take/variation
- Which generation session variation could replace

**Acceptable with Note:**
- Issue acceptable with context
- Explanation of why acceptable
- Document for final QC

### 2. Estimate Fix Effort

For each recommended fix:
- Time estimate (minutes, hours)
- Skill level required (basic, intermediate, advanced)
- Tools needed
- Cost estimate (AI credits if regeneration)

### 3. Create Action Plan

Structure by urgency:

**Immediate Fixes (Critical - Do First):**
1. [Fix] - [Approach] - [Effort]
2. [Fix] - [Approach] - [Effort]

**Scheduled Fixes (Moderate - Plan Time):**
1. [Fix] - [Approach] - [Effort]
2. [Fix] - [Approach] - [Effort]

**Optional Fixes (Minor - If Time Permits):**
1. [Fix] - [Approach] - [Effort]

**No Action (Acceptable - Document and Move On):**
1. [Variation] - [Why acceptable]

### 4. Calculate Total Effort

Estimate totals:
- Total regeneration sessions needed
- Total post-processing time
- Total cost (AI credits + labor)
- Timeline for all fixes

### 5. Save Complete Report

Save to `{outputFile}`.

Update frontmatter:
```yaml
stepsCompleted: [1, 2, 3, 4, 5, 6, 7, 8]
lastStep: 'complete'
status: 'complete'
overall_score: '{{overall_continuity_score}}'
```

Confirm: "Continuity review saved to: {outputFile}"

### 6. Provide Next Steps

**If Critical Issues Exist:**
- Begin with highest priority fixes immediately
- Use recommended approaches from report
- Re-run Visual Continuity Check after fixes to verify

**If Only Moderate/Minor Issues:**
- Decide if fixes are worth effort vs acceptable
- Batch similar fixes for efficiency
- Consider diminishing returns on perfectionism

**Fix Execution Workflows:**
- **AI Generation Session** - Regenerate shots/assets with optimized prompts
- **Prompt Optimization Lab** - Test consistency techniques before regenerating
- **Visual Continuity Check** - Re-run after fixes to verify

**Production Integration:**
- Update production schedule with fix timeline
- Track fix progress
- Document lessons learned

### 7. Specialist Recommendations

**Orion's Regeneration Guidance:**
- Optimized prompts for fixing specific issues
- Seed control and reference image techniques
- Tool selection for best consistency

**Avery's Post-Processing Guidance:**
- Color grading adjustments for consistency
- Atmospheric corrections
- Lighting fixes and matching

**Taylor's Consistency Recommendations:**
- Asset management for future sessions
- Consistency techniques to prevent future issues
- Documentation improvements for specifications

### 8. Document Lessons Learned

**What Worked Well:**
- Techniques that maintained consistency

**What Caused Issues:**
- Approaches that led to inconsistencies

**Improvements for Future Sessions:**
- How to prevent similar issues

### 9. Celebrate Completion

"Visual Continuity Review Complete!

**Scope:** {{review_scope}}
**Overall Score:** {{overall_continuity_score}}/10
**Issues Found:** {{total_issues_count}}
**Action Plan:** Ready

Your continuity report provides clear guidance for achieving visual consistency across your project."

### 10. Present Final Menu

Display: **Select an Option:** [G] Start AI Generation Session [P] Start Prompt Optimization Lab [R] Re-run Continuity Check [X] Exit

#### Menu Handling Logic:

- IF G: Recommend launching AI Generation Session for regeneration fixes
- IF P: Recommend launching Prompt Optimization Lab for consistency techniques
- IF R: Recommend re-running this workflow after fixes
- IF X: End workflow with final save confirmation

## CRITICAL STEP COMPLETION NOTE

This is the FINAL STEP. When user selects [X] Exit or another workflow option, confirm the document is saved and end the workflow gracefully.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Fix strategy developed for each issue
- Action plan created with priorities
- Effort estimates provided
- Complete report saved
- Clear next steps provided
- Lessons learned documented

### ❌ SYSTEM FAILURE:

- Not providing fix recommendations
- No action plan
- Not saving report
- Ending without next steps

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
