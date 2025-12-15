---
name: 'step-08-format'
description: 'Format and technical check'

workflow_path: '{project-root}/.bmad/cw/workflows/screenplay-development'
thisStepFile: '{workflow_path}/steps/step-08-format.md'
nextStepFile: '{workflow_path}/steps/step-09-tableread.md'

draftScriptFile: '{drafts_folder}/{working_title}/draft-script.fountain'
editorAgent: '{project-root}/.bmad/cw/agents/editor.md'
---

# Step 8: Format & Technical Check

## STEP GOAL:

Ensure professional screenplay formatting throughout.

## Sequence of Instructions

### 1. Review and Introduce

Read {draftScriptFile}. Invoke editor agent.

Display: "**Phase 7: Format & Technical Check**

Verifying professional formatting..."

### 2. Format Check

Verify:
1. Fountain format correctness
2. Scene headings consistent (INT./EXT. LOCATION - TIME)
3. Action lines visual and active
4. Parentheticals minimal
5. Transitions sparingly used
6. Page count within range
7. Can convert to Final Draft/PDF

### 3. Generate Production-Ready Version

Apply formatting fixes and prepare clean version.

### 4. Menu

Display: "**Format check complete!**

Page count: ~[X] pages
Format: Production-ready

**Select:** [C] Continue to Table Read"

- IF C: Load, read, execute {nextStepFile}
