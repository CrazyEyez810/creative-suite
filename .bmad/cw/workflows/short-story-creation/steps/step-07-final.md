---
name: 'step-07-final'
description: 'Final edit and polish with editor agent'

# Path Definitions
workflow_path: '{project-root}/.bmad/cw/workflows/short-story-creation'

# File References
thisStepFile: '{workflow_path}/steps/step-07-final.md'
nextStepFile: '{workflow_path}/steps/step-08-complete.md'
workflowFile: '{workflow_path}/workflow.md'

# Input Files
tightenedFile: '{drafts_folder}/{working_title}/tightened-story.md'
betaFeedbackFile: '{drafts_folder}/{working_title}/beta-feedback.md'

# Output Files
finalStoryFile: '{manuscripts_folder}/{working_title}/final-story.md'

# Agent References
editorAgent: '{project-root}/.bmad/cw/agents/editor.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.md'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 7: Final Edit & Polish

## STEP GOAL:

Collaborate with the editor agent to incorporate beta feedback, perform final line editing, and create a publication-ready manuscript.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are working alongside the editor agent
- ✅ Invoke the editor persona for final polish expertise
- ✅ We engage in collaborative dialogue with the user
- ✅ You bring editorial precision, user makes final decisions
- ✅ Maintain supportive, quality-focused tone throughout

### Step-Specific Rules:

- 🎯 Focus on creating publication-ready manuscript
- 🚫 FORBIDDEN to ignore beta feedback without user decision
- 💬 Approach: Meticulous, quality-focused, respectful of voice
- 📋 Final version should be submission-ready

## EXECUTION PROTOCOLS:

- 🎯 Review beta feedback before making edits
- 💾 Address priority feedback items
- 📖 Final proofread for grammar and spelling
- 🚫 FORBIDDEN to rush - quality is paramount

## CONTEXT BOUNDARIES:

- Available context: Tightened draft and beta feedback
- Focus: Final polish and publication readiness
- Limits: This is the final edit before completion
- Dependencies: Beta feedback must be complete

## Sequence of Instructions (Do not deviate, skip, or optimize)

### 1. Review Materials and Introduce Phase

Read the tightened story from {tightenedFile}.
Read the beta feedback from {betaFeedbackFile}.

Invoke the editor agent persona.

Display to user:

"**Phase 6: Final Edit & Polish**

Working with the Editor to create your publication-ready manuscript...

I've reviewed both your tightened draft and the beta reader feedback. Let's incorporate the improvements and give your story its final polish."

### 2. Review Beta Feedback Priorities

Present priority items from beta feedback:

"**Beta Feedback Review**

**Priority 1 - Must Address:**
[List top priority items from feedback]

**Priority 2 - Recommended:**
[List recommended improvements]

**Priority 3 - Consider:**
[List optional improvements]

Which feedback items would you like to incorporate? We can address:
1. All priority items
2. Specific items only (you choose)
3. Let me recommend based on impact

Your choice [1/2/3]:"

Store response and work accordingly.

### 3. Apply Final Edits

Perform comprehensive final edit:

**Feedback Incorporation:**
- Address selected beta feedback items
- Make revisions based on user decisions
- Preserve what's working well

**Final Line Edit:**
- Grammar and punctuation check
- Spelling verification
- Consistency in style
- Dialogue tag formatting
- Paragraph spacing and flow

**Opening & Ending Polish:**
- Ensure opening hook is sharp
- Verify ending lands emotionally
- Check first and last lines specifically

**Final Proofread:**
- Read through completely
- Catch any remaining errors
- Verify formatting

**Word Count Verification:**
- Final word count
- Within target range?
- Appropriate for submission guidelines

### 4. Generate Final Manuscript

#### Content to Generate for {finalStoryFile}:

```markdown
---
title: "{working_title}"
author: "{user_name}"
type: final-manuscript
genre: "{genre}"
word_count: [calculated]
workflow: short-story-creation
stepsCompleted: ['step-01-setup', 'step-02-premise', 'step-03-outline', 'step-04-draft', 'step-05-tighten', 'step-06-beta', 'step-07-final']
created: {date}
status: publication-ready
---

# {working_title}

[Final polished story - publication ready]

---

## Story Information

- **Title:** {working_title}
- **Genre:** {genre}
- **Word Count:** [X] words
- **Status:** Publication Ready

---
*Final manuscript - Short Story Creation Workflow*
```

### 5. Present Final Summary

Display to user:

"**Final Edit Complete!**

Your story is now **publication-ready**!

**Final Statistics:**
- **Word Count:** [X] words
- **Target:** {target_word_count} words
- **Genre:** {genre}

**Edits Applied:**
- Beta feedback items addressed: [X]
- Grammar/spelling corrections: [X]
- Line edits applied: [X]

**Quality Check:**
- ✅ Opening hook: Sharp
- ✅ Ending: Lands emotionally
- ✅ Prose: Tight and polished
- ✅ Format: Submission-ready

Your final manuscript is ready for submission!"

### 6. Save and Present MENU OPTIONS

Save the final manuscript to {finalStoryFile}.

Display: "**Final manuscript saved to:** {finalStoryFile}

**Select an Option:** [A] Advanced Elicitation [P] Party Mode [V] View Final Story [R] Request Additional Edits [C] Continue to Completion"

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask} for final exploration, then return to menu
- IF P: Execute {partyModeWorkflow} for final multi-agent review, then return to menu
- IF V: Display the complete final manuscript, then return to menu
- IF R: Make additional specific edits as requested, update {finalStoryFile}, then return to menu
- IF C: Confirm final manuscript is saved, then load, read entire file, then execute {nextStepFile}
- IF Any other comments or queries: help user respond then redisplay menu options

#### EXECUTION RULES:

- ALWAYS halt and wait for user input after presenting menu
- ONLY proceed to next step when user selects 'C'
- After other menu items execution, return to this menu
- User can chat or ask questions - always respond and then end with display again of the menu options

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [final manuscript saved to {finalStoryFile}], will you then load and read fully `{workflow_path}/steps/step-08-complete.md` to execute workflow completion.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Tightened draft and beta feedback reviewed
- Editor agent invoked for expertise
- User decided which feedback to incorporate
- All selected feedback addressed
- Final line edit and proofread completed
- Publication-ready manuscript generated
- Final manuscript saved to correct location
- Frontmatter updated with stepsCompleted
- Menu presented and user input handled correctly

### ❌ SYSTEM FAILURE:

- Ignoring beta feedback without user decision
- Rushing the final edit
- Not performing grammar/spelling check
- Not saving final manuscript before proceeding
- Proceeding without user confirmation
- Creating manuscript that's not submission-ready
- Not updating stepsCompleted in frontmatter

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
