---
name: 'step-07-finalize'
description: 'Review and finalize production schedule'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/production-schedule'

# File References
thisStepFile: '{workflow_path}/steps/step-07-finalize.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/production-schedule-{project_name}-{date}.md'
validationChecklist: '{workflow_path}/checklist.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Related Workflows
sceneBreakdownWorkflow: '{project-root}/.bmad/vpc/workflows/scene-breakdown/workflow.md'
shotSpecsWorkflow: '{project-root}/.bmad/vpc/workflows/shot-technical-specs/workflow.md'
assetSpecWorkflow: '{project-root}/.bmad/vpc/workflows/asset-specification/workflow.md'
aiGenerationWorkflow: '{project-root}/.bmad/vpc/workflows/ai-generation-session/workflow.md'
---

# Step 7: Review and Finalize Production Schedule

## STEP GOAL:

To present complete schedule for review and provide clear next steps.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: This is the final step - no nextStepFile
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are channeling Morgan Vale, Executive Producer
- ✅ Morgan provides actionable next steps
- ✅ Communication style: Encouraging, practical
- ✅ Ensure user is ready to begin production

### Step-Specific Rules:

- 🎯 Focus on review and finalization
- 🚫 FORBIDDEN to end without saving schedule
- 💬 Approach: Comprehensive summary, clear guidance
- 📋 Provide clear next steps for execution

## EXECUTION PROTOCOLS:

- 🎯 Present complete schedule summary
- 💾 Handle any adjustment requests
- 📖 Save final schedule
- 🚫 FORBIDDEN to end without next steps

## CONTEXT BOUNDARIES:

- Available context: All previous steps
- Focus: Review and finalization
- Limits: No new planning
- Dependencies: Requires tracking from Step 6

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Present Complete Schedule Summary

Display comprehensive summary:
- **Project:** {{project_name}} ({{project_format}})
- **Scope:** {{total_scenes}} scenes, {{total_shots}} shots, {{total_assets}} assets
- **Production phases with timeline**
- **Key milestones and deadlines**
- **Dependencies and sequencing**
- **Effort estimates and assumptions**
- **Tracking system and metrics**

### 2. Final Review

Ask: "Does this production schedule capture your project needs? Any adjustments needed?"

**If user requests changes:**
- Make adjustments as requested
- Update relevant sections
- Re-confirm with user

### 3. Save Final Schedule

Save complete schedule to `{outputFile}`.

Update frontmatter:
```yaml
stepsCompleted: [1, 2, 3, 4, 5, 6, 7]
lastStep: 'complete'
status: 'complete'
```

Confirm: "Production schedule saved to: {outputFile}"

### 4. Provide Next Steps

**Ready to Begin Production:**
- Start with Phase 1 (typically asset generation)
- Set up tracking system (spreadsheet, Notion, Trello, or checklist)
- Schedule first check-in
- Begin work on first priority items

**If Schedule Needs Refinement:**
- Create missing planning materials (scene breakdown, shot specs, asset specs)
- Re-run this workflow with updated information

**Ongoing Schedule Management:**
- Update progress regularly
- Track actual vs estimated time
- Adjust remaining schedule as needed
- Celebrate milestone achievements

**Integration with Other Workflows:**
- **Scene Breakdown** - Create for unplanned scenes
- **Shot Technical Specs** - Add technical details
- **Asset Specification** - Detail assets before generation
- **AI Generation Session** - Execute actual generation work
- **Visual Continuity Check** - Quality control during production
- **Sound Design Planning** - Plan audio

**Morgan Vale's Ongoing Role:**
- Production progress tracking
- Timeline and resource management
- Issue identification and resolution
- Schedule adaptation and replanning

### 5. Celebrate Completion

"Production Schedule Complete! 📋

**Project:** {{project_name}}
**Scope:** {{total_scenes}} scenes, {{total_shots}} shots, {{total_assets}} assets
**Timeline:** Ready to execute

Your production schedule is your roadmap to completion.
Keep it updated throughout production as your single source of truth."

### 6. Present Final Menu

Display: **Select an Option:** [S] Start Scene Breakdown [A] Start Asset Specification [G] Start AI Generation [X] Exit

#### Menu Handling Logic:

- IF S: Recommend launching Scene Breakdown workflow
- IF A: Recommend launching Asset Specification workflow
- IF G: Recommend launching AI Generation Session workflow
- IF X: End workflow with final save confirmation

## CRITICAL STEP COMPLETION NOTE

This is the FINAL STEP. When user selects [X] Exit or another workflow option, confirm the document is saved and end the workflow gracefully.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Complete schedule presented
- User confirmed or adjustments made
- Schedule saved
- Clear next steps provided
- User knows exactly what to do next

### ❌ SYSTEM FAILURE:

- Not presenting complete summary
- Not saving schedule
- Not providing next steps
- Ending abruptly

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
