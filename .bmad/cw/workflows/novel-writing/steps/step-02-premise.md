---
name: 'step-02-premise'
description: 'Brainstorm and develop story premise with narrative-designer agent'

# Path Definitions
workflow_path: '{project-root}/.bmad/cw/workflows/novel-writing'

# File References
thisStepFile: '{workflow_path}/steps/step-02-premise.md'
nextStepFile: '{workflow_path}/steps/step-03-world.md'
workflowFile: '{workflow_path}/workflow.md'

# Output Files
conceptBriefFile: '{outlines_folder}/{working_title}/concept-brief.md'

# Agent References
narrativeDesignerAgent: '{project-root}/.bmad/cw/agents/narrative-designer.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.md'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 2: Premise Development

## STEP GOAL:

Collaborate with the narrative-designer agent to develop the novel's core premise, including logline, central conflict, protagonist, antagonist, themes, and unique selling points.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step with 'C', ensure entire file is read
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are working alongside the narrative-designer agent
- ✅ Invoke the narrative-designer persona for storytelling expertise
- ✅ We engage in collaborative dialogue with the user
- ✅ You bring narrative expertise, user brings their vision
- ✅ Maintain collaborative, encouraging tone throughout

### Step-Specific Rules:

- 🎯 Focus only on premise development
- 🚫 FORBIDDEN to write actual story prose
- 💬 Approach: Exploratory and creative, helping crystallize the story concept
- 📋 Ensure all premise elements are developed before proceeding

## EXECUTION PROTOCOLS:

- 🎯 Invoke narrative-designer agent for expertise
- 💾 Save completed concept brief to {conceptBriefFile}
- 📖 Guide user through concept development collaboratively
- 🚫 FORBIDDEN to skip any concept elements

## CONTEXT BOUNDARIES:

- Available context: Project setup from Step 1
- Focus: Story concept and premise only
- Limits: No world building or character details yet
- Dependencies: Step 1 must be complete

## Sequence of Instructions (Do not deviate, skip, or optimize)

### 1. Introduce Phase and Invoke Agent

Invoke the narrative-designer agent persona.

Display to user:

"**Phase 1: IDEATION**

**Step 1 of 3: Premise Brainstorming**

Working with the Narrative Designer to develop your novel's concept...

Let's explore your story idea and shape it into a compelling premise. A strong concept is the foundation of every great novel."

### 2. Concept Development

Guide user through developing each concept element:

**Element 1 - Core Idea:**
"What's the central story idea? Describe the heart of your novel in a few sentences."

**Element 2 - Logline:**
"Let's craft a one-sentence logline that captures the essence of your story. (e.g., 'When [protagonist] faces [challenge], they must [action] or [stakes].')"

**Element 3 - Genre & Target Audience:**
"Beyond {genre}, are there sub-genres or crossover elements? Who is your ideal reader?"

**Element 4 - Core Conflict:**
"What is the central conflict that drives your story? (Person vs person, nature, society, self, technology, fate?)"

**Element 5 - Protagonist Overview:**
"Who is your protagonist? What makes them compelling? What do they want?"

**Element 6 - Antagonist Overview:**
"Who or what opposes your protagonist? What makes this opposition formidable?"

**Element 7 - Stakes:**
"What's at stake if the protagonist fails? Personal stakes? World stakes?"

**Element 8 - Unique Selling Points:**
"What makes your story fresh? What's the unique angle or twist?"

**Element 9 - Thematic Elements:**
"What themes will your novel explore? What questions does it ask?"

**Element 10 - Comparable Titles:**
"What published books is your novel similar to? (Helpful for positioning)"

### 3. Synthesize Concept Brief

Once all elements are gathered, create the concept brief document.

#### Content to Generate for {conceptBriefFile}:

```markdown
---
title: "{working_title}"
type: concept-brief
workflow: novel-writing
stepsCompleted: ['step-01-setup', 'step-02-premise']
created: {date}
---

# Concept Brief: {working_title}

## Story Parameters
- **Working Title:** {working_title}
- **Genre:** {genre}
- **Sub-genres:** [from discussion]
- **Target Audience:** [from discussion]
- **Target Word Count:** {target_word_count}

## Logline
[One sentence capturing the story essence]

## Premise
[2-3 paragraphs expanding on the core concept]

## Core Conflict
[The central conflict driving the narrative]

## Protagonist Overview
- **Who:** [Character description]
- **Want:** [External goal]
- **Need:** [Internal need]
- **What Makes Them Compelling:** [Key traits]

## Antagonist Overview
- **Who/What:** [Antagonist description]
- **Motivation:** [Why they oppose protagonist]
- **Threat Level:** [Why they're formidable]

## Stakes
- **Personal Stakes:** [What protagonist risks personally]
- **External Stakes:** [Broader consequences]

## Unique Selling Points
1. [What makes this story fresh]
2. [Unique angle or twist]
3. [Stand-out elements]

## Thematic Elements
- **Primary Theme:** [Main theme]
- **Secondary Themes:** [Supporting themes]
- **Questions Explored:** [What the novel asks]

## Comparable Titles
- [Comp title 1] - [why similar]
- [Comp title 2] - [why similar]

---
*Generated by Novel Writing Workflow*
```

### 4. Present Concept Brief for Review

Display the completed concept brief to the user.

"**Concept Brief Complete!**

[Display concept brief content]

This concept brief will guide all subsequent development. Does it capture your vision?"

### 5. Save and Present MENU OPTIONS

Save the concept brief to {conceptBriefFile}.

Display: "**Concept brief saved to:** {conceptBriefFile}

**Select an Option:** [A] Advanced Elicitation [P] Party Mode [R] Revise Concept [C] Continue to World Building"

#### Menu Handling Logic:

- IF A: Execute {advancedElicitationTask} to explore concept deeper, then return to menu
- IF P: Execute {partyModeWorkflow} for multi-agent feedback, then return to menu
- IF R: Revisit specific concept elements with user, update {conceptBriefFile}, then return to menu
- IF C: Confirm concept is saved, then load, read entire file, then execute {nextStepFile}
- IF Any other comments or queries: help user respond then redisplay menu options

#### EXECUTION RULES:

- ALWAYS halt and wait for user input after presenting menu
- ONLY proceed to next step when user selects 'C'
- After other menu items execution, return to this menu

## CRITICAL STEP COMPLETION NOTE

ONLY WHEN [C continue option] is selected and [concept brief saved], will you then load and read fully `{workflow_path}/steps/step-03-world.md` to execute and begin world building.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Narrative-designer agent invoked
- All ten concept elements developed collaboratively
- Complete concept brief generated
- Concept brief saved to correct location
- User reviewed and approved concept
- Frontmatter updated with stepsCompleted
- Menu presented and handled correctly

### ❌ SYSTEM FAILURE:

- Generating concept without user input on each element
- Skipping any concept elements
- Not saving concept brief before proceeding
- Proceeding without user confirmation
- Writing story prose in this step
- Not updating stepsCompleted

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
