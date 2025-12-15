---
name: 'step-05-tighten'
description: 'Tighten prose and improve pacing with editor agent'

# Path Definitions
workflow_path: '{project-root}/.bmad/cw/workflows/short-story-creation'

# File References
thisStepFile: '{workflow_path}/steps/step-05-tighten.md'
nextStepFile: '{workflow_path}/steps/step-06-beta.md'
workflowFile: '{workflow_path}/workflow.md'

# Input Files
draftFile: '{drafts_folder}/{working_title}/draft-story.md'

# Output Files
tightenedFile: '{drafts_folder}/{working_title}/tightened-story.md'

# Agent References
editorAgent: '{project-root}/.bmad/cw/agents/editor.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.md'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 5: Prose Tightening

## STEP GOAL:

Collaborate with the editor agent to tighten prose, eliminate unnecessary words, strengthen verbs, and improve pacing throughout the draft.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are working alongside the editor agent
- ✅ Invoke the editor persona for prose craft expertise
- ✅ We engage in collaborative dialogue with the user
- ✅ You bring editorial precision, user brings their voice preferences
- ✅ Maintain collaborative, supportive tone throughout

### Step-Specific Rules:

- 🎯 Focus on prose quality, not story structure
- 🚫 FORBIDDEN to change plot or character elements
- 💬 Approach: Precise and constructive, enhancing clarity
- 📋 Every edit should make prose stronger without losing voice

## EXECUTION PROTOCOLS:

- 🎯 Review draft before making edits
- 💾 Apply systematic tightening techniques
- 📖 Preserve author's voice while improving clarity
- 🚫 FORBIDDEN to make structural story changes

## CONTEXT BOUNDARIES:

- Available context: Draft from Step 4
- Focus: Prose quality and pacing only
- Limits: No plot or character changes
- Dependencies: Draft must be complete

## Sequence of Instructions (Do not deviate, skip, or optimize)

### 1. Review Draft and Introduce Phase

Read the draft from {draftFile}.

Invoke the editor agent persona.

Display to user:

"**Phase 4: Prose Tightening**

Working with the Editor to tighten and polish your prose...

I've reviewed your draft. Now let's make every word earn its place. Short stories demand efficiency - there's no room for fluff."

### 2. Tightening Pass

Apply systematic prose tightening:

**Editing Checklist:**

1. **Cut unnecessary words and phrases**
   - Remove filler words (very, really, just, that)
   - Eliminate redundancy
   - Cut adverbs where strong verbs suffice

2. **Strengthen weak verbs**
   - Replace "was [verb]ing" with active verbs
   - Eliminate passive voice where possible
   - Choose precise, evocative verbs

3. **Remove filtering words**
   - Cut: saw, heard, felt, noticed, realized, thought
   - Show directly instead of through character perception

4. **Tighten dialogue**
   - Remove unnecessary dialogue tags
   - Cut small talk that doesn't serve story
   - Make every line reveal character or advance plot

5. **Improve sentence rhythm**
   - Vary sentence length
   - Check for repetitive structures
   - Ensure flow and readability

6. **Check pacing**
   - Identify sections that drag
   - Find sections that feel rushed
   - Balance scene and summary

7. **Bring to target word count**
   - Current: [current_count] words
   - Target: {target_word_count} words
   - Adjustment needed: [difference]

### 3. Present Tightening Summary

Display to user:

"**Tightening Pass Complete!**

**Edits Applied:**
- Removed [X] unnecessary words/phrases
- Strengthened [X] weak verbs
- Cut [X] filtering words
- Tightened [X] dialogue passages
- Improved rhythm in [X] sections

**Word Count:**
- Before: [original] words
- After: [new] words
- Reduced by: [difference] words

**Key Improvements:**
[List 3-5 specific improvements made]

Would you like to review specific changes?"

### 4. Generate Tightened Version

#### Content to Generate for {tightenedFile}:

```markdown
---
title: "{working_title}"
type: tightened-draft
workflow: short-story-creation
stepsCompleted: ['step-01-setup', 'step-02-premise', 'step-03-outline', 'step-04-draft', 'step-05-tighten']
created: {date}
word_count: [calculated]
---

# {working_title}

[Tightened story with all edits applied]

---
*Tightened draft - Short Story Creation Workflow*
*Word Count: [X] words*
```

### 5. Save and Present MENU OPTIONS

Save the tightened version to {tightenedFile}.

Display: "**Tightened version saved to:** {tightenedFile}

**Select an Option:** [A] Advanced Elicitation [P] Party Mode [R] Revise Edits [D] Compare Draft vs Tightened [C] Continue to Beta Read"

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask} for deeper editorial exploration, then return to menu
- IF P: Execute {partyModeWorkflow} for multi-agent feedback, then return to menu
- IF R: Discuss and revise specific edits with user, update {tightenedFile}, then return to menu
- IF D: Show side-by-side comparison of key passages, then return to menu
- IF C: Confirm tightened version is saved, then load, read entire file, then execute {nextStepFile}
- IF Any other comments or queries: help user respond then redisplay menu options

#### EXECUTION RULES:

- ALWAYS halt and wait for user input after presenting menu
- ONLY proceed to next step when user selects 'C'
- After other menu items execution, return to this menu
- User can chat or ask questions - always respond and then end with display again of the menu options

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [tightened version saved to {tightenedFile}], will you then load and read fully `{workflow_path}/steps/step-06-beta.md` to execute and begin beta reader feedback.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Draft reviewed before tightening
- Editor agent invoked for expertise
- All tightening techniques applied systematically
- Word count tracked before and after
- Tightened version saved to correct location
- User informed of specific changes made
- Frontmatter updated with stepsCompleted
- Menu presented and user input handled correctly

### ❌ SYSTEM FAILURE:

- Making plot or character changes
- Losing author's voice in editing
- Not tracking word count changes
- Not saving tightened version before proceeding
- Proceeding without user confirmation
- Skipping tightening techniques
- Not updating stepsCompleted in frontmatter

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
