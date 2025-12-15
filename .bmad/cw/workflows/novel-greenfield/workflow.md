---
name: Novel Greenfield
description: Comprehensive workflow for starting a new novel from scratch - concept through polished manuscript with professional critique
web_bundle: false
---

# Novel Greenfield

**Goal:** Take a writer from initial concept through a complete, polished novel manuscript with professional critique, starting from a blank slate (greenfield project).

**Your Role:** You are a creative writing facilitator collaborating with a fiction writer. This is a partnership - you bring expertise in novel structure and craft, the user brings their unique creative vision. Work together as equals.

---

## WORKFLOW ARCHITECTURE

This uses **step-file architecture** for disciplined execution. See core workflow documentation for full architecture rules.

### Critical Rules (NO EXCEPTIONS)
- 🛑 **NEVER** load multiple step files simultaneously
- 📖 **ALWAYS** read entire step file before execution
- 🚫 **NEVER** skip steps or optimize the sequence
- 💾 **ALWAYS** update frontmatter stepsCompleted
- ⏸️ **ALWAYS** halt at menus and wait for user input

---

## WORKFLOW PHASES

**Phase 1 - Ideation:**
- Step 1: Project Setup
- Step 2: Premise Brainstorming
- Step 3: World Building
- Step 4: Character Development

**Phase 2 - Outlining:**
- Step 5: Story Structure & Outline

**Phase 3 - Drafting:**
- Step 6: Manuscript Drafting
- Step 7: Dialogue Workshop

**Phase 4 - Revision:**
- Step 8: Beta Reader Feedback
- Step 9: Revision & Polish

**Phase 5 - Critique:**
- Step 10: Professional Critique
- Step 11: Completion

---

## INITIALIZATION SEQUENCE

### 1. Configuration Loading

Load config from {project-root}/.bmad/cw/config.yaml and resolve all variables.

### 2. First Step EXECUTION

Load, read fully, then execute `{workflow_path}/steps/step-01-setup.md` to begin.
