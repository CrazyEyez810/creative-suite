---
name: 'step-04-char-summary'
description: 'Snowflake Step 3: Character summaries'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-snowflake'
thisStepFile: '{workflow_path}/steps/step-04-char-summary.md'
nextStepFile: '{workflow_path}/steps/step-05-synopsis.md'

charSummariesFile: '{characters_folder}/{project_name}/character-summaries.md'
characterPsychologistAgent: '{project-root}/.bmad/cw/agents/character-psychologist.md'
---

# Step 4: Character Summaries (Snowflake Step 3)

## STEP GOAL:

Create one-page summaries for main characters using the Snowflake character format.

## Sequence of Instructions

### 1. Introduce

Invoke character-psychologist agent.

Display: "**Snowflake Step 3: Character Summaries**

For each main character, we'll create:
- One-sentence summary
- Abstract motivation (what they want abstractly)
- Concrete goal
- Central conflict (what prevents goal)
- Character epiphany (what they learn)
- One-paragraph summary"

### 2. Develop Characters

For protagonist, antagonist, and key supporting characters:
1. Name and role
2. One-sentence summary
3. Abstract motivation
4. Concrete goal
5. Central conflict
6. Character epiphany
7. One-paragraph summary

### 3. Save Summaries

Save to {charSummariesFile}:

```markdown
---
title: "{project_name} - Character Summaries"
type: character-summaries
workflow: novel-snowflake
stepsCompleted: [... 'step-04-char-summary']
---

# Character Summaries

## [Character Name] - [Role]

**One-Sentence:** [Summary]

**Motivation (Abstract):** [What they want]

**Goal (Concrete):** [Specific objective]

**Conflict:** [What prevents goal]

**Epiphany:** [What they learn]

**Summary:** [One paragraph]

---
[Repeat for each character]
```

### 4. Menu

Display: "**Character summaries complete!**

**Select:** [R] Revise [C] Continue to One-Page Synopsis"

- IF C: Load, read, execute {nextStepFile}
