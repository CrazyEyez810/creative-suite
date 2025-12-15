---
name: 'step-03-prompts'
description: 'Phase 2: Generate AI prompts and typography'

workflow_path: '{project-root}/.bmad/cw/workflows/book-cover-design'
thisStepFile: '{workflow_path}/steps/step-03-prompts.md'
nextStepFile: '{workflow_path}/steps/step-04-package.md'

coverBriefFile: '{creative_output_folder}/covers/{book_title}/cover-brief.md'
coverPromptsFile: '{creative_output_folder}/covers/{book_title}/cover-prompts.md'
coverDesignerAgent: '{project-root}/.bmad/cw/agents/cover-designer.md'
---

# Step 3: Cover Prompts (Phase 2)

## STEP GOAL:

Generate AI image prompts and typography guidance based on the cover brief.

## Sequence of Instructions

### 1. Review and Introduce

Read {coverBriefFile}.

Display: "**Phase 2: Cover Prompts**

Now I'll create AI image prompts and typography guidance for your cover."

### 2. Generate AI Prompts

Create 3-5 alternative AI image prompts suitable for:
- Stable Diffusion
- DALL-E 3
- Midjourney

Each prompt includes:
- Subject/composition
- Style (photorealistic, illustrated, abstract)
- Lighting and atmosphere
- Color palette
- Camera angle/perspective
- Quality keywords

Include negative prompts to avoid:
- Text/words in image
- Distorted faces/hands
- Low quality, watermarks

### 3. Typography Guidance

Research and suggest:
- Title font recommendations (Google Fonts)
- Author name font recommendations
- Font pairing guidance
- Size hierarchy
- Readability at thumbnail size

### 4. Save Prompts

Save to {coverPromptsFile}:

```markdown
---
title: "{book_title} - Cover Prompts"
type: cover-prompts
workflow: book-cover-design
stepsCompleted: [... 'step-03-prompts']
---

# Cover Art Prompts - {book_title}

## AI Image Generator Prompts

### Option 1: [Name]
**Positive Prompt:**
[Detailed prompt]

**Negative Prompt:**
text, words, letters, watermark, low quality, distorted faces, distorted hands, blurry

**Style Notes:**
[Why this works]

---

### Option 2: [Name]
[Continue for 3-5 options]

## Typography Guidance

### Title Font Recommendations
1. **[Font Name]** - [Character, best for]
2. **[Font Name]** - [Character, best for]

### Author Name Font
1. **[Font Name]** - [Pairs with]

### Guidelines
- Title: dominant, 1/2 to 2/3 of cover width
- Author: 1/3 to 1/2 size of title
- Test at 150px width (thumbnail)

## Color Palette
[Specific colors with hex codes]

## Composition Guidelines
[Layout recommendations]
```

### 5. Menu

Display: "**Cover prompts complete!** Saved to: {coverPromptsFile}

You have [X] AI prompt options and typography guidance!

**Select:** [R] Revise [C] Continue to KDP Package"

- IF C: Load, read, execute {nextStepFile}
