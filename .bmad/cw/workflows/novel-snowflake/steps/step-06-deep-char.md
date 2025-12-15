---
name: 'step-06-deep-char'
description: 'Snowflake Step 5: Deep character development'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-snowflake'
thisStepFile: '{workflow_path}/steps/step-06-deep-char.md'
nextStepFile: '{workflow_path}/steps/step-07-scenes.md'

charSummariesFile: '{characters_folder}/{project_name}/character-summaries.md'
charactersFile: '{characters_folder}/{project_name}/characters.md'
characterPsychologistAgent: '{project-root}/.bmad/cw/agents/character-psychologist.md'
---

# Step 6: Deep Character Development (Snowflake Step 5)

## STEP GOAL:

Expand character summaries to full character profiles (2-3 pages each).

## Sequence of Instructions

### 1. Review and Introduce

Read {charSummariesFile}. Invoke character-psychologist agent.

Display: "**Snowflake Step 5: Deep Character Development**

Expand each character summary to a full profile (2-3 pages per major character)."

### 2. Develop Full Profiles

For each main character, expand to include:
1. Full backstory
2. Physical description
3. Personality and psychology
4. Habits, mannerisms, speech patterns
5. Relationships with other characters
6. Internal and external conflicts
7. Motivations (abstract and concrete)
8. Goals and obstacles
9. Character arc through story
10. What they learn/how they change

### 3. Save Deep Profiles

Save to {charactersFile}:

```markdown
---
title: "{project_name} - Character Profiles"
type: characters
workflow: novel-snowflake
stepsCompleted: [... 'step-06-deep-char']
---

# Deep Character Profiles

## [Character Name]

### Background
[Full backstory]

### Appearance
[Physical description]

### Personality
[Traits, quirks, psychology]

### Voice
[Speech patterns, vocabulary]

### Relationships
[Key relationships]

### Conflicts
[Internal and external]

### Arc
[Beginning → Middle → End transformation]

---
[Repeat for each character]
```

### 4. Menu

Display: "**Deep character profiles complete!**

**Select:** [R] Revise [C] Continue to Scene List"

- IF C: Load, read, execute {nextStepFile}
