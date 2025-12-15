---
name: 'step-06-draft'
description: 'Draft manuscript chapter by chapter'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-writing'
thisStepFile: '{workflow_path}/steps/step-06-draft.md'
nextStepFile: '{workflow_path}/steps/step-07-dialog.md'

outlineFile: '{outlines_folder}/{working_title}/story-outline.md'
charactersFile: '{characters_folder}/{working_title}/characters.md'
worldGuideFile: '{worldbuilding_folder}/{working_title}/world-guide.md'
draftManuscriptFile: '{manuscripts_folder}/{working_title}/draft-manuscript.md'

editorAgent: '{project-root}/.bmad/cw/agents/editor.md'
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.md'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 6: Manuscript Drafting

## STEP GOAL:

Draft the complete novel manuscript following the outline, maintaining consistency with characters and world, and hitting target word count.

## MANDATORY EXECUTION RULES:

- 🛑 Work collaboratively with user on drafting approach
- 📖 Read complete step file before action
- ✅ Invoke editor agent as drafting coordinator
- 🎯 Follow outline structure faithfully

## Sequence of Instructions

### 1. Review and Introduce

Read {outlineFile}, {charactersFile}, {worldGuideFile}. Invoke editor agent.

Display: "**Phase 3: DRAFTING - Step 1 of 2: Manuscript Drafting**

Working with the Editor to draft your manuscript...

This is the most intensive phase. We'll draft your manuscript chapter by chapter based on your detailed outline.

**Target:** {target_word_count} words"

### 2. Drafting Mode Selection

Ask user: "How would you like to approach drafting?

1. **Sequential** - Draft all chapters in order (full automation)
2. **Chapter by Chapter** - Draft one chapter, review, then continue
3. **Selective** - Choose specific chapters to draft

Your choice [1/2/3]:"

Store as {drafting_mode}

### 3. Execute Drafting

Based on mode, draft manuscript:

**For Each Chapter:**
- Reference outline for structure
- Reference characters for voice and behavior
- Reference world guide for setting details
- Maintain consistency throughout
- Track word count progress
- Follow chapter goals from outline

**Drafting Guidelines:**
- Show, don't tell (except where summary is appropriate)
- Vary sentence length and structure
- Use active voice predominantly
- Include sensory details
- Balance dialogue, action, and description
- End chapters with hooks

### 4. Generate Draft Manuscript

Save to {draftManuscriptFile}:

```markdown
---
title: "{working_title}"
type: draft-manuscript
workflow: novel-writing
stepsCompleted: ['step-01-setup', 'step-02-premise', 'step-03-world', 'step-04-characters', 'step-05-outline', 'step-06-draft']
created: {date}
word_count: [calculated]
---

# {working_title}

## Chapter 1: [Title]

[Chapter content...]

---

## Chapter 2: [Title]

[Chapter content...]

---

[Continue for all chapters...]

---
*Draft manuscript - Novel Writing Workflow*
*Word Count: [X] words*
```

### 5. Save and Present Menu

Report: "**Draft manuscript complete!**

- **Word Count:** [X] words
- **Target:** {target_word_count} words
- **Chapters:** [X] chapters

**Draft saved to:** {draftManuscriptFile}

**Select an Option:** [A] Advanced Elicitation [P] Party Mode [R] Revise Draft [C] Continue to Dialogue Workshop"

- IF C: Load, read, execute {nextStepFile}

## 🚨 SUCCESS: Complete draft following outline structure, saved. FAILURE: Incomplete draft, deviation from outline.
