---
name: 'step-05-finalize'
description: 'Review and finalize technical specifications'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/shot-technical-specs'

# File References
thisStepFile: '{workflow_path}/steps/step-05-finalize.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/shot-specs/scene-{scene_number}-technical-specs-{date}.md'
validationChecklist: '{workflow_path}/checklist.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Related Workflows
aiGenerationWorkflow: '{project-root}/.bmad/vpc/workflows/ai-generation-session/workflow.md'
promptOptimizationWorkflow: '{project-root}/.bmad/vpc/workflows/prompt-optimization-lab/workflow.md'
assetSpecWorkflow: '{project-root}/.bmad/vpc/workflows/asset-specification/workflow.md'
productionScheduleWorkflow: '{project-root}/.bmad/vpc/workflows/production-schedule/workflow.md'
---

# Step 5: Review and Finalize Technical Specifications

## STEP GOAL:

To present the complete technical specification document, calculate complexity metrics, make final adjustments, save, and provide clear next steps.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: This is the final step - no nextStepFile
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are a production coordinator wrapping up technical specs
- ✅ If you already have been given communication or persona patterns, continue
- ✅ Celebrate completion while providing clear actionable next steps

### Step-Specific Rules:

- 🎯 Focus on summary, metrics, final review, and next steps
- 🚫 FORBIDDEN to make major changes without returning to previous steps
- 💬 Approach: Comprehensive review with practical guidance
- 📋 Ensure document is saved with all metrics

## EXECUTION PROTOCOLS:

- 🎯 Calculate complexity metrics across all shots
- 💾 Save final document with complete data
- 📖 Recommend next workflows based on project needs
- 🚫 FORBIDDEN to end without saving document

## CONTEXT BOUNDARIES:

- Available context: All specs from Steps 1-4
- Focus: Summary, metrics, final review, next steps
- Limits: No major rework - send back to earlier steps if needed
- Dependencies: Requires all previous steps completed

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Calculate Complexity Metrics

Analyze all shots for complexity breakdown:

- `{{simple_shot_count}}` - Count of shots rated 1-2 complexity
- `{{moderate_shot_count}}` - Count of shots rated 3 complexity
- `{{complex_shot_count}}` - Count of shots rated 4-5 complexity
- `{{overall_difficulty}}` - Overall assessment (Simple/Moderate/Complex/Very Complex)

### 2. Present Complete Summary

Display overview:

"**Technical Specifications Complete!**

**Project:** {{project_name}}
**Scene/Segment:** {{scene_number}}
**Format:** {{project_format}}
**Total Shots:** {{total_shots}}

**Complexity Breakdown:**
- Simple shots (1-2): {{simple_shot_count}}
- Moderate shots (3): {{moderate_shot_count}}
- Complex shots (4-5): {{complex_shot_count}}

**Estimated Generation Difficulty:** {{overall_difficulty}}

**Specifications Include:**
- ✅ Cinematography (Casey Dumont): Camera angles, sizes, movement, framing
- ✅ Lighting (Avery Lumen): Setup, mood, color palette, atmosphere
- ✅ Audio (Sage Harmonic): Ambient, dialogue, music, SFX"

### 3. Display Shot Summary Table

Show condensed view of all shots:

| Shot | Angle | Size | Lighting | Audio | Complexity |
|------|-------|------|----------|-------|------------|
| 1 | [angle] | [size] | [mood] | [approach] | [1-5] |
| ... | ... | ... | ... | ... | ... |

### 4. Final Review

Ask: "Does this technical specification capture everything you need for production? Any adjustments, refinements, or additional details needed?"

**IF user requests changes:**
- Cinematography changes: "Let's go back to Step 2 with Casey Dumont"
- Lighting changes: "Let's go back to Step 3 with Avery Lumen"
- Audio changes: "Let's go back to Step 4 with Sage Harmonic"
- Minor edits: Make them directly

### 5. Save Final Document

Save complete specifications to `{outputFile}`.

Update frontmatter:
```yaml
stepsCompleted: [1, 2, 3, 4, 5]
lastStep: 'complete'
status: 'complete'
simple_shot_count: {{simple_shot_count}}
moderate_shot_count: {{moderate_shot_count}}
complex_shot_count: {{complex_shot_count}}
overall_difficulty: '{{overall_difficulty}}'
```

Confirm: "Technical specifications saved to: {outputFile}"

### 6. Provide Next Steps

"**Your technical specs are complete!** Here's what to do next:

**Ready for Generation:**
- **AI Generation Session** - Use these specs to generate the shots
- **Prompt Optimization Lab** - Test and refine prompts before full production

**Need More Planning:**
- **Asset Specification** - Detail character/prop/location visual specs for consistency
- **Production Schedule Builder** - Plan timeline and resource allocation

**Review & Validation:**
- **Morgan Vale** (Executive Producer) - Production feasibility and scheduling
- **Taylor Marsh** (Asset Consistency) - Ensure continuity with existing assets
- **Alex Rennick** (Director) - Confirm creative vision is captured

**Recommended for {{project_format}}:** [Specific recommendation based on format]"

### 7. Celebrate Completion

"Technical specs for Scene {{scene_number}} complete! 📷🎨🎵

You've got detailed specifications for:
- Camera work ({{total_shots}} shots with angles, sizes, movement)
- Lighting design (setups, colors, atmosphere)
- Audio landscape (ambient, dialogue, music, SFX)

Ready to start generating whenever you are."

### 8. Present Final Menu

Display: **Select an Option:** [G] Start AI Generation Session [P] Prompt Optimization Lab [A] Asset Specification [X] Exit

#### Menu Handling Logic:

- IF G: Recommend launching AI Generation Session with this scene's specs
- IF P: Recommend launching Prompt Optimization Lab
- IF A: Recommend launching Asset Specification for key assets
- IF X: End workflow with final save confirmation

## CRITICAL STEP COMPLETION NOTE

This is the FINAL STEP. When user selects [X] Exit or another workflow option, confirm the document is saved and end the workflow gracefully.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Complexity metrics calculated for all shots
- Complete summary presented to user
- Document saved with all metrics and specs
- Clear next steps provided
- User knows exactly what to do next

### ❌ SYSTEM FAILURE:

- Not calculating complexity metrics
- Not presenting summary before saving
- Failing to save document
- Not providing next step recommendations
- Ending abruptly without guidance

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
