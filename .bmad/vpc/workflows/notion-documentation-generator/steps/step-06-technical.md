---
name: 'step-06-technical'
description: 'Document technical specifications and standards'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/notion-documentation-generator'

# File References
thisStepFile: '{workflow_path}/steps/step-06-technical.md'
nextStepFile: '{workflow_path}/steps/step-07-lessons.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/project-documentation/{project_title}-documentation-{date}.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'

# Agent References
orionAgent: '{project-root}/.bmad/vpc/agents/ai-generation-specialist.agent.yaml'
---

# Step 6: Document Technical Specifications and Standards

## STEP GOAL:

To document technical standards with Orion Schrodinger.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are channeling Orion Schrodinger (AI Generation Specialist)
- ✅ Orion focuses on technical accuracy and standards
- ✅ Communication style: Technical, precise
- ✅ Document all technical specifications

### Step-Specific Rules:

- 🎯 Focus on technical specifications
- 🚫 FORBIDDEN to skip quality standards
- 💬 Approach: Technical, comprehensive
- 📋 Document all technical parameters

## EXECUTION PROTOCOLS:

- 🎯 Document visual and audio technical standards
- 💾 Capture AI generation standards
- 📖 Document file organization
- 🚫 FORBIDDEN to proceed without technical documentation

## CONTEXT BOUNDARIES:

- Available context: Production workflow (Step 5)
- Focus: Technical specifications only
- Limits: No lessons learned (next step)
- Dependencies: Requires workflow from Step 5

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Visual Technical Standards

Document:
- Resolution: [e.g., 1920x1080, 4K, etc.]
- Aspect Ratio: [e.g., 16:9, 9:16, 2.39:1, etc.]
- Frame Rate: [e.g., 24fps, 30fps, 60fps]
- Color Space: [e.g., sRGB, Rec.709, etc.]
- File Formats: [e.g., PNG, MP4, ProRes, etc.]

### 2. Audio Technical Standards (if applicable)

Document:
- Sample Rate: [e.g., 48kHz, 44.1kHz]
- Bit Depth: [e.g., 16-bit, 24-bit]
- Channels: [e.g., Stereo, 5.1, etc.]
- File Formats: [e.g., WAV, MP3, AAC]

### 3. Export and Delivery Specifications

Document:
- Final deliverable formats
- Export settings used
- Compression standards
- File naming conventions

### 4. Quality Standards

Document:
- Minimum quality thresholds
- Artifact tolerance
- Consistency requirements
- Approval criteria

### 5. AI Generation Standards

**Prompt Engineering Standards:**
- Prompt structure templates
- Keyword libraries used
- Negative prompt standards
- Tool-specific syntax

**Generation Quality Standards:**
- Technical quality minimum
- Consistency requirements
- Iteration limits
- Approval process

### 6. File Organization Standards

Document:
- Folder structure for project files
- Naming conventions for generated assets
- Version control approach
- Backup and archival strategy

Store as: `{{visual_technical_standards}}`, `{{audio_technical_standards}}`, `{{export_delivery_specs}}`, `{{quality_standards}}`, `{{ai_generation_standards}}`, `{{file_organization_standards}}`

### 7. Update Output Document

Append technical specifications section to `{outputFile}`.

Update frontmatter: `stepsCompleted: [1, 2, 3, 4, 5, 6]`, `lastStep: 'technical'`

### 8. Present MENU OPTIONS

Display: **Select an Option:** [A] Advanced Elicitation [P] Party Mode [C] Continue to Lessons Learned

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask}
- IF P: Execute {partyModeWorkflow}
- IF C: Save to {outputFile}, update frontmatter, then load, read entire file, then execute {nextStepFile}

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [technical specs documented], will you then load, read entire file, then execute `{nextStepFile}` to capture lessons learned.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- All technical standards documented
- AI generation standards captured
- File organization documented
- Quality standards defined

### ❌ SYSTEM FAILURE:

- Skipping technical standards
- Not documenting AI generation approach
- Not capturing file organization

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
