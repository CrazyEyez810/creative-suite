---
name: 'step-06-finalize'
description: 'Review and finalize specification'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/asset-specification'

# File References
thisStepFile: '{workflow_path}/steps/step-06-finalize.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/asset-specs/{asset_type}-{asset_name}-spec-{date}.md'
validationChecklist: '{workflow_path}/checklist.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Related Workflows
aiGenerationWorkflow: '{project-root}/.bmad/vpc/workflows/ai-generation-session/workflow.md'
promptOptimizationWorkflow: '{project-root}/.bmad/vpc/workflows/prompt-optimization-lab/workflow.md'
continuityCheckWorkflow: '{project-root}/.bmad/vpc/workflows/visual-continuity-check/workflow.md'
---

# Step 6: Review and Finalize Specification

## STEP GOAL:

To present the complete asset specification, make final adjustments, save, and provide next steps for production.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: This is the final step - no nextStepFile
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are wrapping up the asset specification
- ✅ Celebrate completion while providing clear guidance
- ✅ Ensure user knows how to use this spec

### Step-Specific Rules:

- 🎯 Focus on summary, final review, and next steps
- 🚫 FORBIDDEN to make major changes without returning to previous steps
- 💬 Approach: Comprehensive review, practical guidance

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Present Complete Summary

Display comprehensive summary:

"**Asset Specification Complete!**

**Project:** {{project_name}} ({{project_format}})
**Asset Type:** {{asset_type}}
**Asset Name:** {{asset_name}}

**Specification Includes:**
- ✅ Core Visual Description (Taylor Marsh)
- ✅ Key Identifying Features
- ✅ Atmospheric & Styling Guidelines (Avery Lumen)
- ✅ Variation Ranges & Evolution Rules
- ✅ AI Prompt Keywords & Templates
- ✅ Generation Tips & Negative Prompts"

### 2. Display Key Sections

Show condensed view of:
- Key identifying features (3-5)
- Color palette summary
- Consistency boundaries (non-negotiables)
- Working prompt example

### 3. Final Review

Ask: "Does this asset specification capture everything needed for consistent AI generation? Any refinements or additional details?"

**IF user requests changes:**
- Visual description changes: "Let's go back to Step 2 with Taylor Marsh"
- Atmosphere changes: "Let's go back to Step 3 with Avery Lumen"
- Variation changes: "Let's go back to Step 4"
- Prompt changes: "Let's go back to Step 5"
- Minor edits: Make them directly

### 4. Save Final Document

Save complete specification to `{outputFile}`.

Update frontmatter:
```yaml
stepsCompleted: [1, 2, 3, 4, 5, 6]
lastStep: 'complete'
status: 'complete'
```

Confirm: "Asset specification saved to: {outputFile}"

### 5. Provide Next Steps

"**Your asset spec is complete!** Here's what to do next:

**Ready for Generation:**
- **AI Generation Session** - Use this spec to generate the asset
- **Prompt Optimization Lab** - Test and refine prompts before bulk generation

**Need More Specifications:**
- Run this workflow again for additional assets
- Build a library of asset specs before production

**Quality Control:**
- **Visual Continuity Check** - Validate generated assets against this spec
- **Taylor Marsh** - For continuity tracking across project

**Documentation:**
- **Notion Documentation Generator** - Export asset specs to Notion

**Recommendation:** Create specs for all recurring assets before starting full production."

### 6. Celebrate Completion

"Asset specification for **{{asset_name}}** complete! 📋

You've got everything needed for consistent generation:
- Detailed visual description
- Lighting and atmosphere guidelines
- Clear variation boundaries
- Ready-to-use AI prompts

Time to generate!"

### 7. Present Final Menu

Display: **Select an Option:** [G] Start AI Generation [P] Prompt Optimization Lab [N] New Asset Spec [X] Exit

#### Menu Handling Logic:

- IF G: Recommend launching AI Generation Session
- IF P: Recommend launching Prompt Optimization Lab
- IF N: Restart this workflow for another asset
- IF X: End workflow with save confirmation

## CRITICAL STEP COMPLETION NOTE

This is the FINAL STEP. Confirm document is saved and end workflow gracefully.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Complete summary presented
- Document saved with all sections
- Clear next steps provided
- User knows how to use the spec

### ❌ SYSTEM FAILURE:

- Not presenting summary before saving
- Failing to save document
- Not providing next step recommendations

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
