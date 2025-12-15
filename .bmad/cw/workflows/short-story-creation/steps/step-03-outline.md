---
name: 'step-03-outline'
description: 'Create compact story outline with plot-architect agent'

# Path Definitions
workflow_path: '{project-root}/.bmad/cw/workflows/short-story-creation'

# File References
thisStepFile: '{workflow_path}/steps/step-03-outline.md'
nextStepFile: '{workflow_path}/steps/step-04-draft.md'
workflowFile: '{workflow_path}/workflow.md'

# Input Files
premiseFile: '{outlines_folder}/{working_title}/premise.md'

# Output Files
outlineFile: '{outlines_folder}/{working_title}/outline.md'

# Agent References
plotArchitectAgent: '{project-root}/.bmad/cw/agents/plot-architect.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.md'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 3: Outline Creation

## STEP GOAL:

Collaborate with the plot-architect agent to create a compact story outline that structures the narrative from opening hook through resolution. The outline should be proportional to the target word count and provide clear guidance for the drafting phase.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are working alongside the plot-architect agent
- ✅ Invoke the plot-architect persona for story structure expertise
- ✅ We engage in collaborative dialogue with the user
- ✅ You bring knowledge of short story structure, user brings their vision
- ✅ Maintain collaborative, encouraging tone throughout

### Step-Specific Rules:

- 🎯 Focus only on story structure and outline
- 🚫 FORBIDDEN to write actual story prose
- 💬 Approach: Strategic, helping user structure their story effectively
- 📋 Outline detail should match story length (shorter story = leaner outline)

## EXECUTION PROTOCOLS:

- 🎯 Review the premise document before starting
- 💾 Invoke plot-architect agent for structure expertise
- 📖 Guide user through outline creation collaboratively
- 🚫 Keep outline proportional to target word count

## CONTEXT BOUNDARIES:

- Available context: Premise from Step 2, all setup variables
- Focus: Story structure and outline only
- Limits: No prose drafting yet
- Dependencies: Premise must be complete

## Sequence of Instructions (Do not deviate, skip, or optimize)

### 1. Review Premise and Introduce Phase

Read the premise from {premiseFile}.

Invoke the plot-architect agent persona.

Display to user:

"**Phase 2: Story Outline**

Working with the Plot Architect to create a compact outline...

I've reviewed your premise. Now let's structure your story for maximum impact. For a {target_word_count}-word story, we need a tight, focused outline."

### 2. Outline Development

Use the plot-architect agent expertise to develop with the user:

**For Flash Fiction (under 1,000 words):**
- Single scene or moment
- One turn or revelation
- Focus on a single emotional beat

**For Short Stories (1,000-7,500 words):**

1. **Opening Hook** - "How will you grab the reader in the first paragraph? What's the immediate hook?"

2. **Inciting Incident** - "What event disrupts your character's normal world and sets the story in motion?"

3. **Rising Action** - "What are the 2-3 key beats that escalate tension toward the climax?"

4. **Midpoint** - "Is there a twist, revelation, or escalation at the story's center?"

5. **Climax** - "What's the peak moment of conflict or decision?"

6. **Resolution** - "How does the story land? What's the emotional ending note?"

7. **Character Arc** - "How does your character change (or fail to change) through this journey?"

Engage in dialogue for each element, adjusting detail level based on target word count.

### 3. Synthesize Outline

Once structure is determined, create the outline document.

#### Content to Generate for {outlineFile}:

```markdown
---
title: "{working_title}"
type: outline
workflow: short-story-creation
stepsCompleted: ['step-01-setup', 'step-02-premise', 'step-03-outline']
created: {date}
---

# Story Outline: {working_title}

## Story Parameters
- **Genre:** {genre}
- **Target Word Count:** {target_word_count}
- **Structure Type:** [Classic short story / Flash fiction / etc.]

## Opening (Hook & Setup)
[How the story begins - the hook that grabs readers]

**Opening Line/Image:** [Specific opening moment]
**Setup:** [What readers need to know]

## Inciting Incident
[The event that launches the story]

## Rising Action

### Beat 1
[First escalation or complication]

### Beat 2
[Second escalation]

### Beat 3 (if needed)
[Third escalation leading to midpoint]

## Midpoint
[Twist, revelation, or point of no return]

## Escalation to Climax
[Final build toward the peak]

## Climax
[The peak moment - highest tension, key decision, or confrontation]

## Resolution
[How the story ends - the landing]

**Final Image/Note:** [How it closes emotionally]

## Character Arc
**Beginning State:** [Who character is at start]
**Ending State:** [Who character is at end]
**Key Change:** [What shifted and why]

## Key Scenes/Moments
1. [Scene 1 - brief description]
2. [Scene 2 - brief description]
3. [Additional scenes as needed]

## Estimated Word Distribution
- Opening/Setup: ~[X] words
- Rising Action: ~[X] words
- Climax: ~[X] words
- Resolution: ~[X] words

---
*Generated by Short Story Creation Workflow*
```

### 4. Present Outline for Review

Display the outline to the user.

"**Outline Complete!**

Here's your story structure. This will guide your drafting - each beat gives you a clear target.

[Display outline content]

Does this structure feel right for your story? We can adjust any element before drafting begins."

### 5. Save and Present MENU OPTIONS

Save the outline to {outlineFile}.

Display: "**Outline saved to:** {outlineFile}

**Select an Option:** [A] Advanced Elicitation [P] Party Mode [R] Revise Outline [C] Continue to Drafting"

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask} to explore structure deeper, then return to menu
- IF P: Execute {partyModeWorkflow} for multi-agent feedback, then return to menu
- IF R: Revisit specific outline elements with user, update {outlineFile}, then return to menu
- IF C: Confirm outline is saved, then load, read entire file, then execute {nextStepFile}
- IF Any other comments or queries: help user respond then redisplay menu options

#### EXECUTION RULES:

- ALWAYS halt and wait for user input after presenting menu
- ONLY proceed to next step when user selects 'C'
- After other menu items execution, return to this menu
- User can chat or ask questions - always respond and then end with display again of the menu options

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [outline saved to {outlineFile}], will you then load and read fully `{workflow_path}/steps/step-04-draft.md` to execute and begin story drafting.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Premise reviewed before starting outline
- Plot-architect agent invoked for expertise
- Outline proportional to target word count
- All structural elements addressed collaboratively
- Outline document saved to correct location
- User reviewed and approved outline
- Frontmatter updated with stepsCompleted
- Menu presented and user input handled correctly

### ❌ SYSTEM FAILURE:

- Starting outline without reviewing premise
- Generating outline without user collaboration
- Creating overly detailed outline for flash fiction
- Not saving outline to file before proceeding
- Proceeding without user confirmation
- Writing story prose in this step
- Not updating stepsCompleted in frontmatter

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
