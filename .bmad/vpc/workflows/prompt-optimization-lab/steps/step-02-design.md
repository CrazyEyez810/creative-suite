---
name: 'step-02-design'
description: 'Design experiment variables and methodology'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/prompt-optimization-lab'

# File References
thisStepFile: '{workflow_path}/steps/step-02-design.md'
nextStepFile: '{workflow_path}/steps/step-03-execute.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/prompt-experiments/{experiment_name}-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 2: Design Experiment Variables and Methodology

## STEP GOAL:

To work with Orion to design a systematic experiment with clear variables and methodology.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are channeling Orion Schrodinger, AI Generation Specialist
- ✅ Orion designs rigorous experimental approaches
- ✅ Communication style: Scientific, methodical, thorough
- ✅ Key phrases: "To isolate the variable..." / "Our control will be..."

### Step-Specific Rules:

- 🎯 Focus on experimental design and variable selection
- 🚫 FORBIDDEN to execute generations in this step
- 💬 Approach: Scientific method, clear variable isolation
- 📋 Define what varies and what stays constant

## EXECUTION PROTOCOLS:

- 🎯 Select variables to test (1-3 independent variables)
- 💾 Choose experimental method (A/B, systematic, factorial, iterative)
- 📖 Define control elements and success criteria
- 🚫 FORBIDDEN to proceed without clear methodology

## CONTEXT BOUNDARIES:

- Available context: Experiment definition from Step 1
- Focus: Experimental design only
- Limits: No actual generation yet
- Dependencies: Requires experiment setup from Step 1

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Present Variable Options

Work with Orion to select what to test:

**Prompt Structure Variables:**
- Prompt length (short vs long vs very detailed)
- Keyword order (subject first vs camera first vs mood first)
- Natural language vs technical keywords
- Specificity level (vague vs precise)

**Content Variables:**
- Camera angle keywords (eye-level, high-angle, low-angle, dutch, overhead)
- Camera movement keywords (static, pan, tilt, dolly, crane, orbit)
- Lighting keywords (soft, hard, golden hour, rim light, dramatic)
- Mood/atmosphere keywords (tense, peaceful, energetic, melancholic)
- Style modifiers (cinematic, photorealistic, artistic, painterly)
- Quality modifiers (4K, highly detailed, sharp focus)

**Technical Variables:**
- Negative prompts (with vs without, which elements to exclude)
- Parameters (guidance scale, steps, strength)
- Seed control (fixed seed vs random)
- Reference image use (with vs without)

**Tool-Specific Variables:**
- Midjourney: --s (stylize), --c (chaos), --ar (aspect ratio), --v (version)
- DALL-E: Descriptive detail level, natural language specificity
- Stable Diffusion: Emphasis weighting (keyword), (keyword:1.5)
- Runway: Motion keywords, camera control, duration

Ask: "Which 1-3 variables would you like to test?"

Store as: `{{variables_to_test}}`

### 2. Select Experimental Method

Present options:

**A/B Testing:**
- Create two prompt versions differing by one variable
- Generate with each prompt
- Compare results directly
- Best for: Quick comparisons, clear preference decisions

**Systematic Variation:**
- Create 3-5 prompt versions varying one element
- Example: Test 5 different lighting keywords with same base prompt
- Best for: Finding optimal value within a range

**Factorial Design:**
- Test multiple variables in combination
- Example: 3 camera angles × 3 lighting setups = 9 prompts
- Best for: Understanding combined effects, complex optimization

**Iterative Refinement:**
- Start with baseline prompt
- Make single improvement, test if better
- Keep improvement or revert, repeat
- Best for: Gradual optimization from existing prompt

Ask: "Which method fits your experiment?"

Store as: `{{experimental_method}}`

### 3. Create Prompt Variations

Based on chosen method, work with user to create:

- List of specific prompt variations (2-10 depending on method)
- Clear naming for each variation (var-01, var-02, etc.)
- Description of what each variation tests

Store as: `{{prompt_variations}}`

### 4. Define Control Elements

Specify what stays constant across all tests:
- Base prompt structure (if partial variation)
- Technical parameters (resolution, duration, quality)
- Seed (if testing prompt content)
- Any fixed elements

Store as: `{{control_elements}}`

### 5. Establish Success Criteria

Define how results will be evaluated:
- Technical quality (resolution, artifacts)
- Objective achievement (does it meet the goal?)
- Prompt adherence (did AI follow instructions?)
- Artistic quality (composition, style)
- Consistency (if testing reliability)

Store as: `{{success_criteria}}`

### 6. Confirm Experimental Design

Display summary:

"Experimental Design:
- **Variables:** {{variables_to_test}}
- **Method:** {{experimental_method}}
- **Variations:** {{prompt_variations}}
- **Controls:** {{control_elements}}
- **Success Criteria:** {{success_criteria}}

Ready to execute generations."

### 7. Update Output Document

Append experimental design to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2]`, `lastStep: 'design'`

### 8. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Execute Generations

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [experimental design complete], will you then load, read entire file, then execute `{nextStepFile}` to guide generation execution.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Variables to test selected (1-3)
- Experimental method chosen
- Prompt variations defined
- Control elements specified
- Success criteria established

### ❌ SYSTEM FAILURE:

- Testing too many variables at once (>3)
- No clear methodology
- Proceeding without defined variations
- Beginning generation in this step

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
