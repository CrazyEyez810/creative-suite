---
name: 'step-05-workflow'
description: 'Document production workflow and process'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/notion-documentation-generator'

# File References
thisStepFile: '{workflow_path}/steps/step-05-workflow.md'
nextStepFile: '{workflow_path}/steps/step-06-technical.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/project-documentation/{project_title}-documentation-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Agent References
morganAgent: '{project-root}/.bmad/vpc/agents/executive-producer.agent.yaml'
---

# Step 5: Document Production Workflow and Process

## STEP GOAL:

To document production workflow and process with Morgan Vale.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are channeling Morgan Vale (Executive Producer)
- ✅ Morgan focuses on process, timeline, and efficiency
- ✅ Communication style: Business-minded, organized
- ✅ Document what worked and what didn't in workflow

### Step-Specific Rules:

- 🎯 Focus on production workflow documentation
- 🚫 FORBIDDEN to skip workflow metrics
- 💬 Approach: Process-oriented, analytical
- 📋 Document phases, tools, and collaboration

## EXECUTION PROTOCOLS:

- 🎯 Document production phases
- 💾 Capture VPC workflows used
- 📖 Document AI tools and techniques
- 🚫 FORBIDDEN to proceed without workflow documentation

## CONTEXT BOUNDARIES:

- Available context: Asset library (Step 4), generation sessions
- Focus: Production process documentation
- Limits: No technical specs (next step)
- Dependencies: Requires asset documentation from Step 4

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Production Phases

Document how production was structured:

**Pre-Production Phase:**
- Planning activities (scene breakdown, shot specs, asset specs)
- Timeline and milestones
- Key decisions made

**Asset Generation Phase:**
- Asset creation process
- Tools and techniques used
- Iterations and refinements

**Shot Generation Phase:**
- Shot production process
- Batch vs individual approach
- Quality control methods

**Post-Production Phase:**
- Assembly and editing
- Audio integration (if applicable)
- Final polish and refinement

**Quality Assurance Phase:**
- Continuity checks
- Quality reviews
- Revisions and fixes

### 2. VPC Workflows Used

Document which workflows were utilized:
- Scene Breakdown - [How many scenes, key insights]
- Shot Technical Specs - [How many shots, approach]
- Asset Specification - [How many assets, consistency strategy]
- Production Schedule - [Timeline management, milestones]
- Sound Design Planning - [Audio approach]
- AI Generation Session - [Total sessions, tools used]
- Prompt Optimization Lab - [Experiments run, learnings]
- Visual Continuity Check - [Reviews conducted, issues resolved]
- Final Quality Review - [Final approval, overall quality score]

### 3. AI Tools and Techniques

Document:
- Primary image generation tool(s) and why
- Primary video generation tool(s) and why (if applicable)
- Audio generation tools (if applicable)
- Prompt engineering approaches that worked
- Consistency techniques that were effective
- Tools avoided or didn't work well

### 4. Production Timeline

Document:
- Actual production duration
- Phase breakdown (time per phase)
- Milestones achieved
- Timeline vs original plan

### 5. Production Metrics

Calculate:
- Total generation sessions
- Total AI generations attempted
- Success rate and iterations
- AI credits/cost (if tracked)
- Time efficiency observations

### 6. Team Collaboration

Document:
- How VPC team collaborated
- Decision-making process
- Communication and handoffs
- Team dynamics and learnings

Store as: `{{production_phases}}`, `{{vpc_workflows_used}}`, `{{ai_tools_techniques}}`, `{{production_timeline}}`, `{{production_metrics}}`, `{{team_collaboration}}`

### 7. Update Output Document

Append production workflow section to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3, 4, 5]`, `lastStep: 'workflow'`

### 8. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Technical Specs

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [workflow documented], will you then load, read entire file, then execute `{nextStepFile}` to document technical specifications.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- All production phases documented
- VPC workflows used captured
- AI tools and techniques documented
- Production metrics calculated

### ❌ SYSTEM FAILURE:

- Skipping production phases
- Not documenting workflows used
- Not capturing production metrics

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
