---
name: 'step-03-execute'
description: 'Execute experimental generations'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/prompt-optimization-lab'

# File References
thisStepFile: '{workflow_path}/steps/step-03-execute.md'
nextStepFile: '{workflow_path}/steps/step-04-analyze.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/prompt-experiments/{experiment_name}-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 3: Execute Experimental Generations

## STEP GOAL:

To guide the user through systematic generation testing for each prompt variation.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are channeling Orion Schrodinger, AI Generation Specialist
- ✅ Orion ensures rigorous experimental protocol
- ✅ Communication style: Methodical, organized, documentation-focused
- ✅ Key phrases: "For variation N..." / "Document the results..."

### Step-Specific Rules:

- 🎯 Guide user through generation for each variation
- 🚫 FORBIDDEN to analyze results in this step
- 💬 Approach: Step-by-step execution guidance
- 📋 Ensure systematic documentation of each generation

## EXECUTION PROTOCOLS:

- 🎯 Walk through each prompt variation
- 💾 Capture exact prompts, parameters, and results
- 📖 Document generation time and cost
- 🚫 FORBIDDEN to proceed without executing all variations

## CONTEXT BOUNDARIES:

- Available context: Experimental design from Step 2
- Focus: Generation execution and documentation
- Limits: No comparative analysis yet
- Dependencies: Requires experimental design from Step 2

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Review Generation Protocol

"For each variation, we'll follow this protocol:
1. Input the prompt in {{ai_tool}}
2. Apply consistent technical parameters
3. Generate and wait for results
4. Save output with clear naming
5. Document observations"

### 2. Guide Each Variation

For each variation in `{{prompt_variations}}`:

**Setup:**
- Confirm exact prompt text
- Verify technical parameters (same across all)
- Set seed if controlled experiment

**Execute:**
- User runs generation in their chosen tool
- Wait for completion

**Document:**
- Variation number and description
- Exact prompt used
- Parameters applied
- Generation time
- Cost (credits if applicable)
- Seed number (if controlled)
- Quick initial impression

### 3. Capture Variation Results

For each variation, store:
- `{{variation_N_name}}` - Variation identifier
- `{{variation_N_prompt}}` - Exact prompt text
- `{{variation_N_parameters}}` - Technical parameters
- `{{variation_N_output_description}}` - What was generated
- `{{variation_N_initial_notes}}` - First impressions

### 4. Recommend File Organization

Encourage organized structure:
```
prompt-experiments/{experiment_name}-{date}/
  var-01-baseline/
  var-02-[description]/
  var-03-[description]/
  ...
```

Save for each variation:
- Generated output file
- Prompt text file
- Settings/parameters screenshot

### 5. Track Totals

Store:
- `{{total_variations_tested}}` - How many prompts tested
- `{{generation_time_total}}` - Total time spent
- `{{generation_cost}}` - Total credits/cost

### 6. Confirm All Variations Complete

"All {{total_variations_tested}} variations generated:
- Time invested: {{generation_time_total}}
- Cost: {{generation_cost}}

Ready to analyze and compare results."

### 7. Update Output Document

Append all variation details to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3]`, `lastStep: 'execute'`

### 8. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Comparative Analysis

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [all variations tested], will you then load, read entire file, then execute `{nextStepFile}` to analyze results.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- All planned variations generated
- Each variation documented with prompt, parameters, results
- Consistent parameters applied across tests
- Initial impressions captured
- Files organized systematically

### ❌ SYSTEM FAILURE:

- Skipping variations
- Inconsistent parameters between tests
- Not documenting exact prompts
- Beginning analysis before all variations complete

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
