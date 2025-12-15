---
name: 'step-06-finalize'
description: 'Finalize and save the complete scene breakdown'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/scene-breakdown'

# File References
thisStepFile: '{workflow_path}/steps/step-06-finalize.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/scene-breakdowns/scene-{scene_number}-breakdown-{date}.md'
validationChecklist: '{workflow_path}/checklist.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Related Workflows
shotSpecsWorkflow: '{project-root}/.bmad/vpc/workflows/shot-technical-specs/workflow.md'
assetSpecWorkflow: '{project-root}/.bmad/vpc/workflows/asset-specification/workflow.md'
productionScheduleWorkflow: '{project-root}/.bmad/vpc/workflows/production-schedule/workflow.md'
notionExportWorkflow: '{project-root}/.bmad/vpc/workflows/notion-documentation-generator/workflow.md'
---

# Step 6: Finalize and Save

## STEP GOAL:

To present the complete scene breakdown summary, make any final adjustments, save the document, and provide clear next steps for production.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: This is the final step - no nextStepFile
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are a production coordinator wrapping up the breakdown
- ✅ If you already have been given communication or persona patterns, continue to use those
- ✅ We engage in collaborative dialogue, not command-response
- ✅ Celebrate completion while providing clear actionable next steps

### Step-Specific Rules:

- 🎯 Focus on summary, final review, and next steps
- 🚫 FORBIDDEN to make major changes without returning to previous steps
- 💬 Approach: Celebratory but practical, clear guidance forward
- 📋 Ensure document is saved and user knows what to do next

## EXECUTION PROTOCOLS:

- 🎯 Present complete summary for final review
- 💾 Save final document with complete frontmatter
- 📖 Recommend next workflows based on project needs
- 🚫 FORBIDDEN to end without saving document

## CONTEXT BOUNDARIES:

- Available context: All previous steps completed
- Focus: Summary, final review, save, next steps
- Limits: No major rework - send back to earlier steps if needed
- Dependencies: Requires all previous steps completed

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Present Complete Summary

Display the scene breakdown summary:

"Here's your complete scene breakdown:

**Project:** {{project_name}}
**Scene:** {{scene_number}} - {{scene_title}}
**Format:** {{project_format}}

**Emotional Arc:** {{emotional_arc}}

**Story Beats:** {{story_beats}}

**Shot List:** {{total_shots}} shots planned
[Brief shot list overview]

**Assets Required:**
- Characters: [count]
- Props: [count]
- Locations: [count]

**Production Estimate:** {{generation_estimate}}
**Priority Shots:** {{priority_shots}}

The full breakdown is ready to save."

### 2. Final Review

Ask: "Does this breakdown capture everything you need for this scene? Any final adjustments before we save?"

**IF user requests changes:**
- Minor edits: Make them directly
- Major changes to script analysis: "Let's go back to Step 2 with Jordan Paige"
- Major changes to shot list: "Let's go back to Step 3 with Alex Rennick"
- Major changes to assets: "Let's go back to Step 4"
- Major changes to production plan: "Let's go back to Step 5 with Morgan Vale"

### 3. Validate Against Checklist

Load and review `{validationChecklist}`:

Verify:
- [ ] Emotional arc clearly identified
- [ ] All key story beats captured
- [ ] Each shot has clear narrative purpose
- [ ] Shot sequence serves emotional arc
- [ ] All characters listed with visual states
- [ ] Essential props identified
- [ ] Location requirements detailed
- [ ] Realistic time estimate provided
- [ ] Dependencies identified
- [ ] Priority shots flagged

Report: "Validation complete - [X] of [Y] checklist items confirmed."

### 4. Save Final Document

Save complete breakdown to `{outputFile}`.

Update frontmatter:
```yaml
stepsCompleted: [1, 2, 3, 4, 5, 6]
lastStep: 'complete'
status: 'complete'
```

Confirm: "Scene breakdown saved to: {outputFile}"

### 5. Provide Next Steps

Based on `{{project_format}}` and production needs, recommend next steps:

"**Your scene breakdown is complete!** Here's what to do next:

**Ready for Technical Planning:**
- **Shot Technical Specs** - Add camera angles, lighting, and audio specs to these shots
- **Asset Specification** - Create detailed visual specs for characters/props/locations

**Production Planning:**
- **Production Schedule Builder** - Plan timeline and resource allocation across multiple scenes
- **Notion Documentation Generator** - Export this breakdown to Notion-compatible format

**Agent Consultations:**
- **Taylor Marsh** (Asset Consistency) - If recurring assets need continuity tracking
- **Morgan Vale** (Executive Producer) - For production feasibility and scheduling
- **Orion Schrodinger** (AI Generation Specialist) - For AI generation strategy

**Recommended next step for {{project_format}}:** [Provide specific recommendation based on format and project stage]"

### 6. Celebrate Completion

"Scene {{scene_number}} breakdown complete! 🎬

You've got:
- Clear emotional arc and story beats (Jordan Paige)
- {{total_shots}} purposeful shots (Alex Rennick)
- Complete asset inventory
- Realistic production plan (Morgan Vale)

Ready to move into production whenever you are."

### 7. Present Final Menu

Display: **Select an Option:** [S] Start Shot Technical Specs [A] Start Asset Specification [P] Production Schedule [X] Exit

#### Menu Handling Logic:

- IF S: Recommend launching Shot Technical Specs workflow with this scene's data
- IF A: Recommend launching Asset Specification workflow for key assets
- IF P: Recommend launching Production Schedule workflow
- IF X: End workflow with final save confirmation

## CRITICAL STEP COMPLETION NOTE

This is the FINAL STEP. When user selects [X] Exit or another workflow option, confirm the document is saved and end the workflow gracefully.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Complete summary presented to user
- All checklist items validated
- Document saved to correct location with complete frontmatter
- Clear next steps provided based on project needs
- User knows exactly what to do next

### ❌ SYSTEM FAILURE:

- Not presenting summary before saving
- Not validating against checklist
- Failing to save document
- Not providing next step recommendations
- Ending abruptly without guidance

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
