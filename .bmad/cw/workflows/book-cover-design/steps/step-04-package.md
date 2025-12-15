---
name: 'step-04-package'
description: 'Phase 3: Assemble KDP package'

workflow_path: '{project-root}/.bmad/cw/workflows/book-cover-design'
thisStepFile: '{workflow_path}/steps/step-04-package.md'
nextStepFile: '{workflow_path}/steps/step-05-complete.md'

coverBriefFile: '{creative_output_folder}/covers/{book_title}/cover-brief.md'
designPackageFile: '{creative_output_folder}/covers/{book_title}/design-package.md'
coverDesignerAgent: '{project-root}/.bmad/cw/agents/cover-designer.md'
---

# Step 4: KDP Package (Phase 3)

## STEP GOAL:

Calculate dimensions and assemble complete KDP technical specifications.

## Sequence of Instructions

### 1. Review and Introduce

Read {coverBriefFile}.

Display: "**Phase 3: KDP Cover Package**

Now I'll create the complete technical specifications for your KDP cover."

### 2. Calculate Dimensions

Using Amazon KDP formulas:
1. Calculate spine width (page count × paper type factor)
2. Calculate bleed (0.125" on all sides)
3. Calculate total width: front + spine + back + bleeds
4. Calculate height: trim height + bleeds

### 3. Generate Package

Save to {designPackageFile}:

```markdown
---
title: "{book_title} - KDP Package"
type: design-package
workflow: book-cover-design
stepsCompleted: [... 'step-04-package']
---

# KDP Cover Package - {book_title}

## Book Details
- Title: {book_title}
- Trim: [size]
- Pages: [count]
- Paper: [color]
- Finish: [type]

## Calculated Dimensions

### Spine Width
**[X]"** (based on [pages] pages on [paper])

### Full Wrap Cover
- **Width:** [X]" (Front + Spine + Back + Bleeds)
- **Height:** [X]" (Trim Height + Bleeds)
- **Resolution:** 300 DPI minimum
- **Format:** PDF or JPEG

## Layout Zones

### Front Cover
- Position: Right third
- Safe area: 0.125" inside trim
- Title placement: Upper third
- Cover art: Bleeds to edges

### Spine
- Width: [X]"
- Text: Bottom to top orientation
- Safe area: 0.0625" from edges

### Back Cover
- Position: Left third
- Barcode zone: [location] - 2"×1.2" clear

## KDP Requirements Checklist
- [ ] 300 DPI resolution
- [ ] Correct dimensions
- [ ] 0.125" bleed all sides
- [ ] Barcode zone clear
- [ ] Thumbnail readable
- [ ] No critical content in bleed

## Assembly Instructions
1. Create front cover art at 300 DPI
2. Apply typography
3. Create full wrap canvas
4. Position front on right, back on left
5. Add spine text
6. Export as PDF/JPEG
7. Upload and preview in KDP

## Resources
- KDP Cover Calculator: kdp.amazon.com/cover-calculator
- Google Fonts: fonts.google.com
```

### 4. Menu

Display: "**KDP package complete!** Saved to: {designPackageFile}

**Your specs:**
- Spine: [X]"
- Total: [W]" × [H]"

**Select:** [R] Revise [C] Continue to Completion"

- IF C: Load, read, execute {nextStepFile}
