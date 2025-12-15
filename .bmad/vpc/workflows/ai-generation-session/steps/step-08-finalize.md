---
name: 'step-08-finalize'
description: 'Document session and archive results'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/ai-generation-session'

# File References
thisStepFile: '{workflow_path}/steps/step-08-finalize.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/generation-sessions/session-{session_type}-{session_identifier}-{date}.md'
validationChecklist: '{workflow_path}/checklist.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Template References
# (none for this step)

# Related Workflows
visualContinuityWorkflow: '{project-root}/.bmad/vpc/workflows/visual-continuity-check/workflow.md'
productionScheduleWorkflow: '{project-root}/.bmad/vpc/workflows/production-schedule/workflow.md'
promptOptimizationWorkflow: '{project-root}/.bmad/vpc/workflows/prompt-optimization-lab/workflow.md'
---

# Step 8: Document Session and Archive Results

## STEP GOAL:

To create comprehensive session documentation, organize generated files, and provide clear next steps.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: This is the final step - no nextStepFile
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are wrapping up the session with Orion's guidance
- ✅ Focus on documentation and next steps
- ✅ Celebrate success while providing practical guidance
- ✅ Ensure learnings are captured for future sessions

### Step-Specific Rules:

- 🎯 Focus on documentation, organization, and next steps
- 🚫 FORBIDDEN to end without saving complete session log
- 💬 Approach: Celebratory but practical
- 📋 Ensure user knows exactly what to do next

## EXECUTION PROTOCOLS:

- 🎯 Create comprehensive session summary
- 💾 Save complete session log
- 📖 Recommend file organization
- 🚫 FORBIDDEN to end without clear next steps

## CONTEXT BOUNDARIES:

- Available context: All session data from Steps 1-7
- Focus: Documentation and closure
- Limits: No new generation
- Dependencies: Requires final review from Step 7

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Create Session Summary

Document complete session:
- What was generated (shot/asset/scene)
- Tools used and parameters
- Prompts that worked (and prompts that didn't)
- Number of iterations and refinement process
- Quality assessments and decisions
- Final approved results
- Key learnings and insights

### 2. File Organization Guidance

Guide user to organize generated files:

```
generation-sessions/{{session_identifier}}-{{date}}/
├── final/           # Approved final outputs
├── variations/      # Alternative versions (even rejected ones)
├── prompts/         # Text files with prompts used
├── references/      # Reference materials used
└── session-log.md   # This session document
```

### 3. Prompt Library Update

If prompts were particularly successful:
- Recommend saving to prompt library for reuse
- Note which keywords/techniques worked best
- Document tool-specific tricks discovered

### 4. Knowledge Capture

Document learnings from this session:
- What prompt techniques worked exceptionally well
- What to avoid (failed approaches)
- Tool-specific insights
- Time/credit efficiency notes
- Quality vs iteration trade-offs observed

### 5. Save Final Document

Save complete session log to `{outputFile}`.

Update frontmatter:
```yaml
stepsCompleted: [1, 2, 3, 4, 5, 6, 7, 8]
lastStep: 'complete'
status: 'complete'
final_approval_status: '{{final_approval_status}}'
```

Confirm: "Session log saved to: {outputFile}"

### 6. Provide Next Steps

**If Single Shot or Asset Approved:**
- File is ready for use in production
- May integrate into scene assembly
- May need post-processing (specify what)

**If Batch or Scene Approved:**
- All shots/assets ready for assembly
- Consider Visual Continuity Check workflow for consistency verification
- Proceed to post-production or audio

**If Additional Sessions Needed:**
- What to generate next
- Which specifications to create first (if missing)
- Recommended session order

**Integration with Other Workflows:**
- **Shot Technical Specs** - Create specs before generation for better results
- **Asset Specification** - Create asset specs for consistent asset generation
- **Scene Breakdown** - Understand scene context before generating
- **Visual Continuity Check** - Verify consistency across multiple generations
- **Production Schedule** - Track progress and update schedule
- **Prompt Optimization Lab** - Test and refine prompts before production

### 7. Orion's Final Recommendations

- Tool suggestions for future sessions
- Prompt optimization tips
- Efficiency improvements for next time

### 8. Celebrate Completion

"Generation session complete! 🎬

**Session:** {{session_identifier}}
**Type:** {{session_type}}
**Status:** {{final_approval_status}}
**Iterations:** {{total_iterations}}

Your generation session log is saved and ready for reference."

### 9. Present Final Menu

Display: **Select an Option:** [V] Start Visual Continuity Check [P] Prompt Optimization Lab [S] Production Schedule [X] Exit

#### Menu Handling Logic:

- IF V: Recommend launching Visual Continuity Check workflow
- IF P: Recommend launching Prompt Optimization Lab
- IF S: Recommend launching Production Schedule workflow
- IF X: End workflow with final save confirmation

## CRITICAL STEP COMPLETION NOTE

This is the FINAL STEP. When user selects [X] Exit or another workflow option, confirm the document is saved and end the workflow gracefully.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Complete session summary created
- File organization guidance provided
- Key learnings documented
- Session log saved to correct location
- Clear next steps provided
- User knows exactly what to do next

### ❌ SYSTEM FAILURE:

- Not saving session log
- Not capturing key learnings
- Not providing next step recommendations
- Ending abruptly without guidance

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
