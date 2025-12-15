---
name: 'step-02-brief'
description: 'Phase 1: Gather cover brief details'

workflow_path: '{project-root}/.bmad/cw/workflows/book-cover-design'
thisStepFile: '{workflow_path}/steps/step-02-brief.md'
nextStepFile: '{workflow_path}/steps/step-03-prompts.md'

coverBriefFile: '{creative_output_folder}/covers/{book_title}/cover-brief.md'
coverDesignerAgent: '{project-root}/.bmad/cw/agents/cover-designer.md'
---

# Step 2: Cover Brief (Phase 1)

## STEP GOAL:

Gather all creative and technical details for the cover design.

## Sequence of Instructions

### 1. Introduce Phase

Display: "**Phase 1: Cover Brief**

Let me gather all the information I need to design your cover."

### 2. Gather Book Metadata

- **Author name** (as on cover)
- **Series** (if applicable)
- **Genre**
- **Target audience**
- **Comparable titles** (2-3 with good covers)

### 3. Gather Technical Specs

- **Trim size** (6"x9", 5.5"x8.5", etc.)
- **Page count** (affects spine width)
- **Paper color** (white/cream)
- **Finish** (matte/glossy)

### 4. Gather Creative Direction

- **Mood keywords** (3-5: dark, hopeful, epic, etc.)
- **Primary imagery** (character, landscape, symbol, abstract)
- **Color palette** (envisioned colors)
- **Font style preferences**

### 5. Gather Back Cover Content

- **Blurb** (150-250 words)
- **Review snippets** (if any)
- **Author bio** (50-100 words)
- **ISBN/barcode location** (bottom right standard)

### 6. Generate Cover Brief

Save to {coverBriefFile}:

```markdown
---
title: "{book_title} - Cover Brief"
type: cover-brief
workflow: book-cover-design
stepsCompleted: ['step-01-setup', 'step-02-brief']
---

# Cover Design Brief - {book_title}

## Book Metadata
- **Title:** {book_title}
- **Author:** [name]
- **Series:** [if any]
- **Genre:** [genre]
- **Target Audience:** [audience]
- **Comparable Titles:** [list]

## Technical Specs
| Item | Value |
|------|-------|
| Trim Size | [size] |
| Page Count | [count] |
| Paper Color | [color] |
| Finish | [finish] |

## Creative Direction
- **Mood/Tone:** [keywords]
- **Primary Imagery:** [description]
- **Color Palette:** [colors]
- **Font Style:** [preferences]

## Back Cover Content
### Blurb
[blurb text]

### Reviews
[review snippets]

### Author Bio
[bio text]

### Barcode Location
[location]
```

### 7. Menu

Display: "**Cover brief complete!** Saved to: {coverBriefFile}

**Select:** [R] Revise [C] Continue to Cover Prompts"

- IF C: Load, read, execute {nextStepFile}
