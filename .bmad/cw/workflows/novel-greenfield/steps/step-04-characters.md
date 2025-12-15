---
name: 'step-04-characters'
description: 'Develop characters with character-psychologist agent'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-greenfield'
thisStepFile: '{workflow_path}/steps/step-04-characters.md'
nextStepFile: '{workflow_path}/steps/step-05-outline.md'

conceptBriefFile: '{outlines_folder}/{project_name}/concept-brief.md'
worldGuideFile: '{worldbuilding_folder}/{project_name}/world-guide.md'
charactersFile: '{characters_folder}/{project_name}/characters.md'
characterPsychologistAgent: '{project-root}/.bmad/cw/agents/character-psychologist.md'
---

# Step 4: Character Development

## STEP GOAL:

Collaborate with character-psychologist to create deep characters with backstories, motivations, and arcs.

## Sequence of Instructions

### 1. Review and Introduce

Read {conceptBriefFile} and {worldGuideFile}. Invoke character-psychologist agent.

Display: "**Phase 1: IDEATION - Step 3 of 3: Character Development**

**Phase 1 Complete After This Step!**"

### 2. Character Development

For protagonist, antagonist, and key supporting characters:
1. Name and basic info
2. Physical description
3. Personality and traits
4. Background and history
5. Motivations (want vs need)
6. Internal conflicts
7. Relationships
8. Character voice
9. Character arc
10. Role in story

### 3. Generate Character Profiles

Save to {charactersFile}:

```markdown
---
title: "{project_name} - Characters"
type: characters
workflow: novel-greenfield
stepsCompleted: ['step-01-setup', 'step-02-premise', 'step-03-world', 'step-04-characters']
---

# Character Profiles: {project_name}

## Protagonist: [Name]
[Full profile]

## Antagonist: [Name]
[Full profile]

## Supporting Characters
[Abbreviated profiles]
```

### 4. Menu

Display: "**Phase 1 Complete!** Concept, World, and Characters ready.

**Select:** [A] Advanced Elicitation [P] Party Mode [R] Revise [C] Continue to Outline"

- IF C: Load, read, execute {nextStepFile}

## 🚨 SUCCESS: All characters developed. FAILURE: Missing character profiles.
