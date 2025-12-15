---
name: 'step-05-timeline'
description: 'Create production timeline and milestones'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/production-schedule'

# File References
thisStepFile: '{workflow_path}/steps/step-05-timeline.md'
nextStepFile: '{workflow_path}/steps/step-06-tracking.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/production-schedule-{project_name}-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 5: Create Production Timeline and Milestones

## STEP GOAL:

To create structured production timeline with milestones with Morgan Vale.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are channeling Morgan Vale, Executive Producer
- ✅ Morgan creates realistic, achievable timelines
- ✅ Communication style: Organized, milestone-focused
- ✅ Key phrases: "By this milestone..." / "Phase 1 completes when..."

### Step-Specific Rules:

- 🎯 Focus on timeline and milestone creation
- 🚫 FORBIDDEN to skip buffer/contingency planning
- 💬 Approach: Structured, realistic
- 📋 Document phases, milestones, and buffers

## EXECUTION PROTOCOLS:

- 🎯 Create phase-by-phase timeline
- 💾 Define key milestones
- 📖 Add buffers and contingency
- 🚫 FORBIDDEN to proceed without timeline

## CONTEXT BOUNDARIES:

- Available context: Dependencies from Step 4
- Focus: Timeline and milestones
- Limits: No tracking system yet
- Dependencies: Requires dependencies from Step 4

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Timeline Structure

Based on production phases, create timeline:

For each phase:
- Phase name and description
- Deliverables (what gets completed)
- Estimated duration (from effort estimates)
- Dependencies (what must be done before)
- Key milestones within phase

### 2. Milestone Types

Define milestones:
- **Start Milestone:** Phase begins
- **Completion Milestone:** Phase ends, deliverables ready
- **Review Gate:** Approval needed before continuing
- **Dependency Met:** Required assets/scenes completed

Store as: `{{key_milestones}}`

### 3. Timeline Presentation

Offer presentation formats:
- **Linear list:** Phase by phase with dates
- **Gantt-style:** Visual timeline with overlaps
- **Kanban stages:** To-Do, In-Progress, Review, Done
- **Simple checklist:** Sequence with checkboxes

Store as: `{{timeline_format}}`

### 4. Deadline Integration

If target deadline exists:
- Work backwards from deadline
- Identify if deadline is realistic
- Flag potential conflicts
- Suggest priority cuts if too tight

Store as: `{{deadline_analysis}}`

### 5. Buffer and Contingency

Add realistic buffers for:
- Learning curve and experimentation
- Unexpected complexity or issues
- Review and revision cycles
- Creative exploration time

Store as: `{{buffer_contingency}}`

### 6. Present Timeline

Display complete timeline with:
- All phases and durations
- Key milestones
- Dependencies
- Buffers

Store as: `{{timeline_structure}}`

### 7. Update Output Document

Append timeline section to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3, 4, 5]`, `lastStep: 'timeline'`

### 8. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Tracking

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [timeline created], will you then load, read entire file, then execute `{nextStepFile}` to set up tracking system.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Timeline structure created
- Key milestones defined
- Buffers and contingency added
- Deadline analysis completed (if applicable)

### ❌ SYSTEM FAILURE:

- Not adding buffers/contingency
- Creating unrealistic timeline
- Skipping milestone definition

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
