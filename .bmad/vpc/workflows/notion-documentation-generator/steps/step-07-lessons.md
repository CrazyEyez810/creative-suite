---
name: 'step-07-lessons'
description: 'Capture lessons learned and best practices'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/notion-documentation-generator'

# File References
thisStepFile: '{workflow_path}/steps/step-07-lessons.md'
nextStepFile: '{workflow_path}/steps/step-08-finalize.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/project-documentation/{project_title}-documentation-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 7: Capture Lessons Learned and Best Practices

## STEP GOAL:

To gather lessons learned from full VPC team.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are coordinating full VPC team for lessons learned
- ✅ Each specialist contributes their learnings
- ✅ Communication style: Reflective, honest
- ✅ Capture both successes and failures

### Step-Specific Rules:

- 🎯 Focus on lessons learned and best practices
- 🚫 FORBIDDEN to skip challenges/failures
- 💬 Approach: Honest, reflective, constructive
- 📋 Document actionable learnings

## EXECUTION PROTOCOLS:

- 🎯 Gather successes from each specialist
- 💾 Document challenges and failures
- 📖 Extract actionable best practices
- 🚫 FORBIDDEN to proceed without lessons documented

## CONTEXT BOUNDARIES:

- Available context: All previous documentation
- Focus: Lessons learned only
- Limits: No compilation (next step)
- Dependencies: Requires all previous steps

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. What Worked Exceptionally Well

Gather from each specialist:

- **Orion (Technical/AI Generation):** What AI tools, prompts, or techniques were most effective?
- **Casey (Cinematography):** What camera approaches or shot types worked best?
- **Avery (Visual Atmosphere):** What lighting or color techniques were most successful?
- **Alex (Creative Direction):** What creative strategies delivered best results?
- **Jordan (Narrative):** What storytelling approaches were most effective? (if applicable)
- **Taylor (Asset Consistency):** What consistency techniques worked best?
- **Sage (Sound Design):** What audio approaches were most effective? (if applicable)
- **Morgan (Production):** What production processes were most efficient?

### 2. What Didn't Work / Challenges

Gather from each specialist:
- What tools, techniques, or approaches failed or underperformed?
- What unexpected challenges were encountered?
- What consumed more time/resources than expected?
- What would each specialist avoid in future projects?

### 3. Key Learnings

Extract actionable learnings:
- AI tool selection criteria (when to use which tool)
- Prompt engineering insights (what makes prompts effective)
- Consistency maintenance strategies
- Quality vs iteration trade-offs
- Team collaboration best practices
- Workflow optimization opportunities

### 4. Best Practices Established

Document best practices for future projects:
- Pre-production planning recommendations
- Asset creation and management best practices
- Shot generation and iteration strategies
- Continuity and QC checkpoints
- Team collaboration and communication practices

### 5. Things to Do Differently Next Time

Honest reflection on improvements:
- Process improvements
- Tool or technique changes
- Timeline or planning adjustments
- Quality assurance enhancements
- Team structure or collaboration changes

### 6. Recommendations for Future Projects

Advice for similar future projects:
- Start-to-finish workflow recommendations
- Tool stack suggestions
- Timeline and resource planning guidance
- Common pitfalls to avoid
- Success factors to replicate

Store as: `{{what_worked_well}}`, `{{challenges_encountered}}`, `{{key_learnings}}`, `{{best_practices}}`, `{{do_differently}}`, `{{future_recommendations}}`

### 7. Update Output Document

Append lessons learned section to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3, 4, 5, 6, 7]`, `lastStep: 'lessons'`

### 8. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Final Compilation

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [lessons documented], will you then load, read entire file, then execute `{nextStepFile}` to compile and format final documentation.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Successes documented from all specialists
- Challenges and failures honestly captured
- Key learnings extracted
- Best practices documented
- Future recommendations provided

### ❌ SYSTEM FAILURE:

- Skipping challenges/failures
- Not gathering from all specialists
- Not extracting actionable learnings

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
