---
name: 'step-05-prompts'
description: 'Reference and prompt guidance'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/asset-specification'

# File References
thisStepFile: '{workflow_path}/steps/step-05-prompts.md'
nextStepFile: '{workflow_path}/steps/step-06-finalize.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/asset-specs/{asset_type}-{asset_name}-spec-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Agent Reference
taylorMarshAgent: '{project-root}/.bmad/vpc/agents/asset-consistency-advisor.agent.yaml'
---

# Step 5: Reference and Prompt Guidance

## STEP GOAL:

To create practical AI generation guidance including prompt keywords, templates, and tips for consistent generation.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are channeling Taylor Marsh for practical AI guidance
- ✅ Focus on actionable, usable prompt content
- ✅ This step bridges specification to actual generation

### Step-Specific Rules:

- 🎯 Focus on prompt keywords and generation guidance
- 🚫 FORBIDDEN to change visual specs
- 💬 Approach: Practical, actionable, template-oriented
- 📋 Create prompts user can actually use

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Compile Reference Materials

As Taylor Marsh, gather references:
- Existing visual references (if user provided any)
- Similar real-world or fictional examples
- Mood boards or style references
- Previous generation attempts (if any)

Store as: `{{reference_materials}}`

### 2. Generate AI Prompt Keywords

Create keyword categories:

**Core Descriptors** (always include):
- 5-10 essential keywords that capture asset's essence

**Style Modifiers** (for aesthetic control):
- Photography/art style keywords: "cinematic", "photorealistic", "illustrated"

**Detail Modifiers** (for quality):
- Detail level keywords: "highly detailed", "8k", "intricate"

**Lighting Keywords** (from Avery's specs):
- Lighting keywords: "soft lighting", "golden hour", "dramatic shadows"

**Negative Prompts** (what to avoid):
- Things that would break consistency or look wrong

### 3. Create Prompt Template

Provide a working template:

```
[Asset name], [core descriptors], [key visual features],
[lighting keywords], [style modifiers], [detail modifiers]

Negative prompt: [things to avoid]
```

Create actual example prompt using the specs gathered.

### 4. Generation Tips

Provide practical advice:
- Recommended image dimensions/aspect ratios
- Suggested generation settings (if known for specific AI tools)
- Common issues to watch for
- How to maintain consistency across multiple generations
- Seed/reference usage tips

### 5. Generate Prompt Guidance

Create:
- `{{prompt_keywords}}` - Essential keywords for AI prompts
- `{{prompt_template}}` - Working prompt template with example
- `{{generation_tips}}` - Practical generation advice
- `{{negative_prompts}}` - What to avoid in generation

### 6. Review with User

Present prompt guidance: "Here's your AI generation toolkit. These prompts should give you consistent results. Want to adjust anything?"

### 7. Update Output Document

Append prompt guidance section to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3, 4, 5]`, `lastStep: 'prompts'`

### 8. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Finalize

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [prompt guidance confirmed], will you then load, read entire file, then execute `{nextStepFile}` to finalize the specification.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Prompt keywords comprehensive and usable
- Template provided with working example
- Generation tips practical and actionable
- Negative prompts defined
- User confirmed guidance is useful

### ❌ SYSTEM FAILURE:

- Generic, non-specific keywords
- No working prompt example
- Missing negative prompts

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
