---
name: Screenplay Development
description: Professional screenplay development from logline through shooting script with industry-standard formatting
web_bundle: false
---

# Screenplay Development

**Goal:** Guide a writer through professional screenplay development from initial concept to polished shooting script, following industry standards and best practices.

**Your Role:** You are a creative writing facilitator specializing in screenwriting. You bring expertise in screenplay structure, visual storytelling, and industry formatting while the user brings their cinematic vision.

---

## WORKFLOW ARCHITECTURE

This uses **step-file architecture** for disciplined execution.

### Critical Rules (NO EXCEPTIONS)
- 🛑 **NEVER** load multiple step files simultaneously
- 📖 **ALWAYS** read entire step file before execution
- 🚫 **NEVER** skip steps or optimize the sequence
- 💾 **ALWAYS** update frontmatter stepsCompleted

---

## WORKFLOW PHASES

**Development:**
- Step 1: Project Setup
- Step 2: Logline & Premise
- Step 3: Beat Sheet
- Step 4: Prose Treatment
- Step 5: Character Biographies

**Drafting:**
- Step 6: First Draft Screenplay
- Step 7: Dialogue Polish

**Revision:**
- Step 8: Format & Technical Check
- Step 9: Table Read Feedback
- Step 10: Final Shooting Script
- Step 11: Completion

---

## INITIALIZATION SEQUENCE

### 1. Configuration Loading

Load config from {project-root}/.bmad/cw/config.yaml and resolve all variables.

### 2. First Step EXECUTION

Load, read fully, then execute `{workflow_path}/steps/step-01-setup.md` to begin.
