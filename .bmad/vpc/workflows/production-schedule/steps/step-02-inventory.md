---
name: 'step-02-inventory'
description: 'Inventory and analyze production scope'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/production-schedule'

# File References
thisStepFile: '{workflow_path}/steps/step-02-inventory.md'
nextStepFile: '{workflow_path}/steps/step-03-estimate.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/production-schedule-{project_name}-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Agent References
morganAgent: '{project-root}/.bmad/vpc/agents/executive-producer.agent.yaml'
---

# Step 2: Inventory and Analyze Production Scope

## STEP GOAL:

To create complete inventory of scenes and assets with Morgan Vale.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are channeling Morgan Vale, Executive Producer
- ✅ Morgan is analytical about production scope
- ✅ Communication style: Systematic, comprehensive
- ✅ Key phrases: "Let's inventory everything..." / "For each scene..."

### Step-Specific Rules:

- 🎯 Focus on creating complete production inventory
- 🚫 FORBIDDEN to begin time estimation in this step
- 💬 Approach: Systematic, thorough
- 📋 Document all scenes, shots, and assets

## EXECUTION PROTOCOLS:

- 🎯 Create complete scene inventory
- 💾 Document all assets needed
- 📖 Define production phases
- 🚫 FORBIDDEN to proceed without complete inventory

## CONTEXT BOUNDARIES:

- Available context: Project info from Step 1
- Focus: Inventory only
- Limits: No time estimation yet
- Dependencies: Requires project info from Step 1

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Scene/Segment Inventory

Create complete list of all scenes/segments:

For each scene/segment, gather:
- Scene number/identifier
- Scene title or description
- Total shots (from breakdown or estimate)
- Complexity rating (1-5 scale)
  - 1-2: Simple (static shots, minimal effects)
  - 3: Moderate (some movement, standard complexity)
  - 4-5: Complex (dynamic shots, challenging)
- Key assets required (characters, props, locations)
- Dependencies on other scenes

Store as: `{{scene_inventory}}`, `{{total_scenes}}`, `{{total_shots}}`

### 2. Asset Production Requirements

Identify all assets needing creation:
- Characters (how many unique characters)
- Props/objects (recurring items)
- Locations/environments (unique settings)
- Vehicles or special assets

For each asset:
- Name and type
- Scenes where it appears
- Priority (needed early vs can generate later)
- Complexity (1-5 scale)

Store as: `{{asset_inventory}}`, `{{total_assets}}`

### 3. Define Production Phases

Determine logical production phases:

**Typical phases:**
1. **Pre-Production** - Asset specification and generation
2. **Principal Production** - Scene/shot generation
3. **Post-Production** - Assembly, audio, effects, polish
4. **Review & Iteration** - Quality control, revisions

**Format-Specific Considerations:**

**If Narrative:**
- Phases may follow story arcs (Act 1, 2, 3)
- Character introduction scenes first

**If Music Video:**
- Phases follow music structure
- Performance vs concept footage

**If Documentary:**
- Interview phase, B-roll phase, assembly phase

**If Advertisement:**
- Hero product shots, lifestyle shots, variations

Store as: `{{production_phases}}`

### 4. Present Inventory Summary

Display:
- Total scenes: {{total_scenes}}
- Total shots: {{total_shots}}
- Total assets: {{total_assets}}
- Production phases: {{production_phases}}

### 5. Update Output Document

Append inventory section to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2]`, `lastStep: 'inventory'`

### 6. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Estimation

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [inventory complete], will you then load, read entire file, then execute `{nextStepFile}` to estimate effort and time.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Complete scene inventory created
- All assets inventoried
- Production phases defined
- Totals calculated

### ❌ SYSTEM FAILURE:

- Incomplete inventory
- Beginning time estimation in this step
- Not documenting asset requirements

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
