---
name: 'step-05-insights'
description: 'Extract optimization insights and principles'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/prompt-optimization-lab'

# File References
thisStepFile: '{workflow_path}/steps/step-05-insights.md'
nextStepFile: '{workflow_path}/steps/step-06-validate.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/prompt-experiments/{experiment_name}-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 5: Extract Optimization Insights and Principles

## STEP GOAL:

To work with Orion to extract actionable insights and principles from the experiment.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are channeling Orion Schrodinger, AI Generation Specialist
- ✅ Orion distills findings into actionable principles
- ✅ Communication style: Insightful, practical, recommendation-focused
- ✅ Key phrases: "The key insight is..." / "For production, use..."

### Step-Specific Rules:

- 🎯 Focus on extracting actionable insights
- 🚫 FORBIDDEN to validate in production context yet
- 💬 Approach: Synthesis, generalization, practical application
- 📋 Create reusable principles from experimental findings

## EXECUTION PROTOCOLS:

- 🎯 Identify winning and failed techniques
- 💾 Document tool-specific insights
- 📖 Create optimization principles
- 🚫 FORBIDDEN to proceed without clear recommendations

## CONTEXT BOUNDARIES:

- Available context: Analysis results from Step 4
- Focus: Insight extraction only
- Limits: No production validation yet
- Dependencies: Requires comparative analysis from Step 4

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Identify Winning Techniques

Based on analysis, identify what worked best:

**Winning Keywords:**
- Specific keywords that improved results
- Most effective descriptors
- Powerful modifiers

Store as: `{{winning_keywords}}`

**Winning Techniques:**
- Prompt structures that performed well
- Parameter settings that enhanced quality
- Negative prompts that reduced artifacts
- Tool-specific tricks discovered

Store as: `{{winning_techniques}}`

### 2. Document Failed Approaches

What didn't work:

**Failed Approaches:**
- Keywords that confused the AI
- Prompt structures that reduced quality
- Parameters that caused problems
- Negative prompts that hurt results
- Tool limitations encountered

Store as: `{{failed_approaches}}`

### 3. Tool-Specific Insights

For `{{ai_tool}}`, what did we learn?

- How this tool interprets keywords
- Optimal prompt length
- Parameters with biggest impact
- Tool quirks or behaviors to remember
- Effective vs ineffective prompt patterns

Store as: `{{tool_specific_insights}}`

### 4. Generalize Optimization Principles

Create reusable principles:

Examples:
- "For lighting control in [tool], use [technique]"
- "To improve consistency, [approach]"
- "When generating [type], prioritize [element]"
- "Avoid [pattern] because [reason]"

Store as: `{{optimization_principles}}`

### 5. Create Production-Ready Template

Based on best-performing variation and insights:

**Optimized Prompt Template:**
- Production-ready prompt with placeholders
- Incorporates all winning techniques
- Avoids all failed approaches

Store as: `{{production_prompt_template}}`

**Recommended Parameters:**
- Best parameter configuration discovered
- Tool settings for optimal results

Store as: `{{recommended_parameters}}`

### 6. Note Cost/Efficiency Insights

**Cost Efficiency Notes:**
- Time/credit efficiency observations
- Which approaches are most efficient
- Trade-offs between quality and cost

Store as: `{{cost_efficiency_notes}}`

### 7. Confirm Insights Extracted

Display summary:

"Optimization Insights:
- **Winning Techniques:** {{winning_techniques}}
- **Failed Approaches:** {{failed_approaches}}
- **Tool Insights:** {{tool_specific_insights}}
- **Key Principles:** {{optimization_principles}}
- **Production Template:** Ready

Ready to validate in production context."

### 8. Update Output Document

Append optimization insights to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3, 4, 5]`, `lastStep: 'insights'`

### 9. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Production Validation

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [insights extracted], will you then load, read entire file, then execute `{nextStepFile}` to validate in production context.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Winning keywords and techniques identified
- Failed approaches documented
- Tool-specific insights captured
- Optimization principles generalized
- Production template created
- Parameter recommendations provided

### ❌ SYSTEM FAILURE:

- Vague or non-actionable insights
- Not creating production-ready template
- Skipping tool-specific learnings
- Not generalizing into principles

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
