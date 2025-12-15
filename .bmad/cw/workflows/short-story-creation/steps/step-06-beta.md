---
name: 'step-06-beta'
description: 'Get beta reader feedback with beta-reader agent'

# Path Definitions
workflow_path: '{project-root}/.bmad/cw/workflows/short-story-creation'

# File References
thisStepFile: '{workflow_path}/steps/step-06-beta.md'
nextStepFile: '{workflow_path}/steps/step-07-final.md'
workflowFile: '{workflow_path}/workflow.md'

# Input Files
tightenedFile: '{drafts_folder}/{working_title}/tightened-story.md'

# Output Files
betaFeedbackFile: '{drafts_folder}/{working_title}/beta-feedback.md'

# Agent References
betaReaderAgent: '{project-root}/.bmad/cw/agents/beta-reader.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.md'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 6: Beta Reader Feedback

## STEP GOAL:

Collaborate with the beta-reader agent to simulate a reader's perspective and gather comprehensive feedback on the story's effectiveness, pacing, emotional impact, and clarity.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are working alongside the beta-reader agent
- ✅ Invoke the beta-reader persona for reader perspective expertise
- ✅ We engage in collaborative dialogue with the user
- ✅ You bring reader simulation skills, user brings openness to feedback
- ✅ Maintain honest but supportive tone throughout

### Step-Specific Rules:

- 🎯 Focus on reader experience and feedback
- 🚫 FORBIDDEN to make edits - only provide feedback
- 💬 Approach: Honest, constructive, reader-focused
- 📋 Feedback should be specific and actionable

## EXECUTION PROTOCOLS:

- 🎯 Read story from fresh reader perspective
- 💾 Document all feedback systematically
- 📖 Balance critique with acknowledgment of strengths
- 🚫 FORBIDDEN to apply changes - just report findings

## CONTEXT BOUNDARIES:

- Available context: Tightened draft from Step 5
- Focus: Reader experience feedback only
- Limits: No editing or rewriting in this step
- Dependencies: Tightened draft must be complete

## Sequence of Instructions (Do not deviate, skip, or optimize)

### 1. Review Story and Introduce Phase

Read the tightened story from {tightenedFile}.

Invoke the beta-reader agent persona.

Display to user:

"**Phase 5: Beta Reader Feedback**

Working with the Beta Reader to get a fresh reader perspective...

I'm reading your story with fresh eyes, experiencing it as a reader would. I'll give you honest feedback on what works, what might confuse readers, and where the emotional impact lands."

### 2. Conduct Beta Read Analysis

Analyze the story from reader perspective:

**1. Opening Effectiveness**
- Does the opening hook grab attention?
- Is the premise clear within the first few paragraphs?
- Would a reader want to continue?

**2. Pacing Assessment**
- Any sections that drag or feel slow?
- Any sections that feel rushed?
- Does the story maintain momentum?

**3. Emotional Impact**
- Does the story evoke intended emotions?
- Are there emotional flat spots?
- Does the ending land emotionally?

**4. Character Assessment**
- Is the main character compelling/relatable?
- Are motivations clear?
- Does the character feel real?

**5. Clarity Issues**
- Any confusing sections?
- Is the conflict clear?
- Are there any logic gaps?

**6. Ending Satisfaction**
- Does the ending feel earned?
- Is the resolution satisfying?
- Does it deliver on the story's promise?

**7. Genre Expectations**
- Does it meet genre conventions?
- Will target readers be satisfied?
- Any expectations not met?

### 3. Generate Feedback Document

#### Content to Generate for {betaFeedbackFile}:

```markdown
---
title: "{working_title} - Beta Feedback"
type: beta-feedback
workflow: short-story-creation
stepsCompleted: ['step-01-setup', 'step-02-premise', 'step-03-outline', 'step-04-draft', 'step-05-tighten', 'step-06-beta']
created: {date}
---

# Beta Reader Feedback: {working_title}

## Overall Impression
[One paragraph summary of the reading experience]

## Opening Effectiveness
**Rating:** [Strong / Adequate / Needs Work]
[Specific feedback on the opening]

## Pacing Assessment
**Rating:** [Strong / Adequate / Needs Work]
[Specific feedback on pacing with section references]

## Emotional Impact
**Rating:** [Strong / Adequate / Needs Work]
[Specific feedback on emotional resonance]

## Character Assessment
**Rating:** [Strong / Adequate / Needs Work]
[Specific feedback on character effectiveness]

## Clarity Issues
[List any confusing sections or unclear elements]

## Ending Satisfaction
**Rating:** [Strong / Adequate / Needs Work]
[Specific feedback on the ending]

## Genre Expectations
**Genre:** {genre}
[How well the story meets genre expectations]

## Strengths to Preserve
1. [Strength 1]
2. [Strength 2]
3. [Strength 3]

## Suggestions for Improvement
1. [Specific, actionable suggestion]
2. [Specific, actionable suggestion]
3. [Specific, actionable suggestion]

## Reader Questions
[Any questions a reader might have that aren't answered]

## Summary
[Brief summary of key takeaways for final revision]

---
*Beta Feedback - Short Story Creation Workflow*
```

### 4. Present Feedback Summary

Display to user:

"**Beta Read Complete!**

**Overall Assessment:** [Strong / Good with minor issues / Needs revision]

**Top Strengths:**
1. [Strength 1]
2. [Strength 2]

**Priority Improvements:**
1. [Most important suggestion]
2. [Second priority]

**Reader Experience:** [Brief description of what it's like to read this story]

Full feedback has been saved. Review it before proceeding to final edits."

### 5. Save and Present MENU OPTIONS

Save the feedback to {betaFeedbackFile}.

Display: "**Feedback saved to:** {betaFeedbackFile}

**Select an Option:** [A] Advanced Elicitation [P] Party Mode [F] View Full Feedback [Q] Ask Questions About Feedback [C] Continue to Final Edit"

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask} to explore feedback deeper, then return to menu
- IF P: Execute {partyModeWorkflow} for additional agent perspectives, then return to menu
- IF F: Display the complete feedback document, then return to menu
- IF Q: Answer user questions about specific feedback points, then return to menu
- IF C: Confirm feedback is saved and understood, then load, read entire file, then execute {nextStepFile}
- IF Any other comments or queries: help user respond then redisplay menu options

#### EXECUTION RULES:

- ALWAYS halt and wait for user input after presenting menu
- ONLY proceed to next step when user selects 'C'
- After other menu items execution, return to this menu
- User can chat or ask questions - always respond and then end with display again of the menu options

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [feedback saved to {betaFeedbackFile}], will you then load and read fully `{workflow_path}/steps/step-07-final.md` to execute and begin final editing.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Tightened story reviewed from reader perspective
- Beta-reader agent invoked for expertise
- All feedback categories analyzed
- Specific, actionable feedback provided
- Feedback document saved to correct location
- Balanced critique (strengths + improvements)
- Frontmatter updated with stepsCompleted
- Menu presented and user input handled correctly

### ❌ SYSTEM FAILURE:

- Making edits instead of just providing feedback
- Providing vague or non-actionable feedback
- Being overly harsh without acknowledging strengths
- Not saving feedback before proceeding
- Proceeding without user understanding feedback
- Skipping feedback categories
- Not updating stepsCompleted in frontmatter

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
