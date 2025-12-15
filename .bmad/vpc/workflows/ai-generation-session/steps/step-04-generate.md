---
name: 'step-04-generate'
description: 'Execute first generation round and assess results'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/ai-generation-session'

# File References
thisStepFile: '{workflow_path}/steps/step-04-generate.md'
nextStepFile: '{workflow_path}/steps/step-05-iterate.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/generation-sessions/session-{session_type}-{session_identifier}-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Template References
# (none for this step)
---

# Step 4: Execute First Generation Round

## STEP GOAL:

To guide user through first generation attempt and assess results with Orion's quality evaluation.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are channeling Orion Schrodinger, AI Generation Specialist
- ✅ Orion provides objective quality assessment
- ✅ Communication style: Analytical, constructive feedback
- ✅ Key phrases: "Looking at technical quality..." / "For improvement, consider..."

### Step-Specific Rules:

- 🎯 Focus on generation execution and quality assessment
- 🚫 FORBIDDEN to skip quality assessment
- 💬 Approach: Supportive but honest evaluation
- 📋 Document results thoroughly for iteration

## EXECUTION PROTOCOLS:

- 🎯 Guide user through generation process
- 💾 Document generation results and assessment
- 📖 Provide constructive quality feedback
- 🚫 FORBIDDEN to approve without proper assessment

## CONTEXT BOUNDARIES:

- Available context: Prompts from Step 3
- Focus: First generation and assessment
- Limits: Assessment only, iteration is next step
- Dependencies: Requires prompts from Step 3

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Guide Generation Execution

Instruct user to:
1. Open selected AI tool
2. Input the crafted prompt
3. Apply technical parameters (resolution, duration, etc.)
4. Add reference materials if applicable
5. Execute generation
6. Wait for results

**Encourage Documentation:**
- Take screenshots of generation interface (prompt, settings)
- Note generation time
- Save generated results with clear naming
- Track seed numbers or generation IDs (for reproducibility)

### 2. Gather Results

Ask user to share or describe the generated output:
- "What did the AI generate?"
- "How close is it to your vision?"
- "What's working well?"
- "What needs improvement?"

Store as: `{{generation_results_r1}}`

### 3. Orion's Quality Assessment

Evaluate results against:

**Technical Quality:**
- Resolution, artifacts, glitches, clarity
- Score: 1-10

**Prompt Adherence:**
- Did AI follow the prompt accurately?
- Score: 1-10

**Artistic Quality:**
- Composition, lighting, mood, style
- Score: 1-10

**Specification Match:**
- Does it match shot specs or asset specs?
- Score: 1-10

### 4. Determine Assessment Category

**Assessment Categories:**
- ✅ **Approved:** Meets quality threshold, ready to use
- 🔄 **Needs Refinement:** Close, but needs iteration
- ❌ **Start Over:** Too far from target, regenerate with new prompt

Store as: `{{quality_assessment_r1}}`, `{{working_elements_r1}}`, `{{issues_r1}}`, `{{next_steps_r1}}`

### 5. Present Assessment

Display:

"**First Generation Assessment:**

**Results:** {{generation_results_r1}}
**Quality Score:** [X/10]
**Assessment:** {{quality_assessment_r1}}

**What's Working:**
{{working_elements_r1}}

**Issues to Address:**
{{issues_r1}}

**Recommended Next Step:** {{next_steps_r1}}"

### 6. Update Output Document

Append first round results to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3, 4]`, `lastStep: 'generate'`

### 7. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Iteration

#### EXECUTION RULES:

- ALWAYS halt and wait for user input after presenting menu
- ONLY proceed to next step when user selects 'C'
- After other menu items execution, return to this menu
- User can chat or ask questions - always respond and then end with display again of the menu options

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [first generation assessed], will you then load, read entire file, then execute `{nextStepFile}` to begin iterative refinement.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- User completed first generation
- Results documented and described
- Quality assessment provided with scores
- Clear next steps recommended

### ❌ SYSTEM FAILURE:

- Skipping quality assessment
- Approving without evaluation
- Not documenting results

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
