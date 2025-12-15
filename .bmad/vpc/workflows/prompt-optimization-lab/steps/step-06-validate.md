---
name: 'step-06-validate'
description: 'Validate optimized prompt in production context'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/prompt-optimization-lab'

# File References
thisStepFile: '{workflow_path}/steps/step-06-validate.md'
nextStepFile: '{workflow_path}/steps/step-07-finalize.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/prompt-experiments/{experiment_name}-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Related Workflows
aiGenerationWorkflow: '{project-root}/.bmad/vpc/workflows/ai-generation-session/workflow.md'
---

# Step 6: Validate Optimized Prompt in Production Context

## STEP GOAL:

To test the optimized prompt in a realistic production scenario and verify it delivers consistent quality.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are channeling Orion Schrodinger, AI Generation Specialist
- ✅ Orion ensures practical production readiness
- ✅ Communication style: Practical, quality-focused, reliability-oriented
- ✅ Key phrases: "In production use..." / "For consistency..."

### Step-Specific Rules:

- 🎯 Focus on production validation testing
- 🚫 FORBIDDEN to finalize without validation
- 💬 Approach: Real-world testing, consistency verification
- 📋 Verify the optimization works beyond test conditions

## EXECUTION PROTOCOLS:

- 🎯 Apply optimized prompt to real specifications
- 💾 Test consistency with multiple generations
- 📖 Evaluate production-level quality
- 🚫 FORBIDDEN to proceed without production validation

## CONTEXT BOUNDARIES:

- Available context: Optimized template from Step 5
- Focus: Production validation only
- Limits: No library updates yet
- Dependencies: Requires production template from Step 5

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Apply to Real Specification

Using `{{production_prompt_template}}`:

**If testing for shots:**
- Apply to actual shot from shot technical specs
- Generate realistic production output

**If testing for assets:**
- Apply to actual asset from asset specs
- Generate production-quality asset

**If general testing:**
- Apply to representative use case
- Generate typical production output

Store as: `{{validation_prompt}}`

### 2. Execute Validation Generation

User generates using optimized prompt:
- Apply recommended parameters
- Use production settings (resolution, quality)
- Document results

Store as: `{{validation_results}}`

### 3. Production Quality Check

Evaluate:
- Does optimized prompt deliver consistent quality?
- Would this be acceptable for final production?
- Are there any remaining issues?

**Production Quality Assessment:**
- Technical quality meets standards: Yes/No
- Matches specifications: Yes/No
- Suitable for final output: Yes/No

Store as: `{{production_quality_assessment}}`

### 4. Consistency Test (Recommended)

If time/budget allows:
- Generate 2-3 times with optimized prompt
- Evaluate consistency of results
- Production requires reliability, not just one good result

Store as: `{{consistency_results}}`

### 5. Cross-Context Testing (Optional)

If valuable for project:
- Test on different scene/shot than original experiment
- Test with different lighting condition
- Test with different character or asset
- Verify optimization generalizes

Store as: `{{generalization_notes}}`

### 6. Identify Remaining Issues

Document any problems still to solve:
- Edge cases not covered
- Conditions where optimization fails
- Limitations discovered

Store as: `{{remaining_issues}}`

### 7. Confirm Validation Complete

Display summary:

"Production Validation:
- **Quality Assessment:** {{production_quality_assessment}}
- **Consistency:** {{consistency_results}}
- **Generalization:** {{generalization_notes}}
- **Remaining Issues:** {{remaining_issues}}

Ready to document and save to prompt library."

### 8. Update Output Document

Append validation results to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3, 4, 5, 6]`, `lastStep: 'validate'`

### 9. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Finalize

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [validation complete], will you then load, read entire file, then execute `{nextStepFile}` to finalize and update prompt library.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Optimized prompt tested in production context
- Quality assessment completed
- Consistency verified (if tested)
- Remaining issues documented
- Validation confirms production readiness

### ❌ SYSTEM FAILURE:

- Skipping production validation
- Not testing with real specifications
- Not documenting remaining issues
- Finalizing without validation

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
