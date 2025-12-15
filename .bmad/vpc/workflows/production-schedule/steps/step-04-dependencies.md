---
name: 'step-04-dependencies'
description: 'Identify dependencies and sequencing'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/production-schedule'

# File References
thisStepFile: '{workflow_path}/steps/step-04-dependencies.md'
nextStepFile: '{workflow_path}/steps/step-05-timeline.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/production-schedule-{project_name}-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 4: Identify Dependencies and Sequencing

## STEP GOAL:

To map production dependencies and optimal sequencing with Morgan Vale.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are channeling Morgan Vale, Executive Producer
- ✅ Morgan is strategic about production order
- ✅ Communication style: Analytical, strategic
- ✅ Key phrases: "This depends on..." / "We should do X before Y because..."

### Step-Specific Rules:

- 🎯 Focus on dependency mapping and sequencing
- 🚫 FORBIDDEN to create detailed timeline (next step)
- 💬 Approach: Strategic, logical
- 📋 Document all dependencies and critical path

## EXECUTION PROTOCOLS:

- 🎯 Map asset dependencies
- 💾 Map scene dependencies
- 📖 Identify critical path
- 🚫 FORBIDDEN to proceed without dependency analysis

## CONTEXT BOUNDARIES:

- Available context: Inventory and estimates from Steps 2-3
- Focus: Dependencies and sequencing only
- Limits: No dates or detailed timeline yet
- Dependencies: Requires estimates from Step 3

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Asset Dependencies

Map which assets are required for which scenes:
- Identify which assets must exist before scene generation
- Determine asset generation priority order
- Group assets that can be generated in parallel

Store as: `{{asset_dependencies}}`

### 2. Scene Dependencies

Map scene-to-scene dependencies:
- Story continuity (character state carries forward)
- Visual consistency (references what happened)
- Asset reuse (needs asset refined in earlier scene)
- Technical learning (simple before complex)

Store as: `{{scene_dependencies}}`

### 3. Parallel vs Sequential Work

**Identify parallel opportunities:**
- Multiple independent scenes
- Different assets simultaneously
- Audio parallel to visual (if using specs)

**Identify sequential requirements:**
- Assets before scenes using them
- Dependent scenes in story order
- Review/approval gates

Store as: `{{parallel_work_opportunities}}`

### 4. Critical Path

Identify the critical path:
- Longest chain of dependent tasks
- Tasks that if delayed, push back whole project
- Key bottlenecks

Store as: `{{critical_path}}`

### 5. Recommended Sequence

Based on dependencies, recommend production order:

**Format-Specific Sequencing:**

**If Narrative:**
- Chronologically for continuity OR by location for batching
- Character introduction scenes first

**If Music Video:**
- Performance shots first, then concept
- Sync-critical before flexible

**If Documentary:**
- Interviews first, B-roll second

**If Advertisement:**
- Hero product shots first

Store as: `{{recommended_sequence}}`

### 6. Update Output Document

Append dependencies section to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3, 4]`, `lastStep: 'dependencies'`

### 7. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Timeline

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [dependencies mapped], will you then load, read entire file, then execute `{nextStepFile}` to create production timeline.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Asset dependencies mapped
- Scene dependencies mapped
- Critical path identified
- Recommended sequence determined

### ❌ SYSTEM FAILURE:

- Not identifying dependencies
- Skipping critical path analysis
- Beginning timeline work in this step

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
