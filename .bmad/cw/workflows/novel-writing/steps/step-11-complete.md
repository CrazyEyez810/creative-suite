---
name: 'step-11-complete'
description: 'Workflow completion and next steps'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-writing'
thisStepFile: '{workflow_path}/steps/step-11-complete.md'
checklistFile: '{workflow_path}/checklist.md'

conceptBriefFile: '{outlines_folder}/{working_title}/concept-brief.md'
worldGuideFile: '{worldbuilding_folder}/{working_title}/world-guide.md'
charactersFile: '{characters_folder}/{working_title}/characters.md'
outlineFile: '{outlines_folder}/{working_title}/story-outline.md'
draftManuscriptFile: '{manuscripts_folder}/{working_title}/draft-manuscript.md'
dialogPassFile: '{manuscripts_folder}/{working_title}/dialog-pass.md'
betaNotesFile: '{manuscripts_folder}/{working_title}/beta-notes.md'
polishedManuscriptFile: '{manuscripts_folder}/{working_title}/polished-manuscript.md'
criticReviewFile: '{manuscripts_folder}/{working_title}/critic-review.md'
---

# Step 11: Workflow Completion

## STEP GOAL:

Complete the workflow with validation, comprehensive summary, and guidance for publication next steps.

## MANDATORY EXECUTION RULES:

- 📖 Read complete step file before action
- 🎯 Provide clear, actionable next steps
- ✅ Celebrate the accomplishment!

## Sequence of Instructions

### 1. Run Validation

If {checklistFile} exists, run validation checklist.

### 2. Completion Announcement

Display:

"**Novel Writing Workflow Complete, {user_name}!**

Your novel **\"{working_title}\"** has been taken from concept to polished manuscript with professional critique!

🎉 **Congratulations!** This is a massive accomplishment!"

### 3. Generated Files Summary

Display:

"**All Generated Files:**

**Phase 1 - Foundation:**
- Concept Brief: {conceptBriefFile}
- World Guide: {worldGuideFile}
- Character Profiles: {charactersFile}

**Phase 2 - Structure:**
- Story Outline: {outlineFile}

**Phase 3 - Drafting:**
- Draft Manuscript: {draftManuscriptFile}
- Dialogue Pass: {dialogPassFile}

**Phase 4 - Revision:**
- Beta Notes: {betaNotesFile}
- Polished Manuscript: {polishedManuscriptFile}

**Phase 5 - Critique:**
- Critic Review: {criticReviewFile}

**Final Statistics:**
- Genre: {genre}
- Word Count: [X] words
- Target: {target_word_count} words"

### 4. Next Steps Guidance

Display:

"**Next Steps:**

**1. Review Critic Feedback**
Read the professional critique carefully and consider final adjustments.

**2. Final Revisions (if needed)**
Address any critical issues identified in the critique.

**3. Cover Design**
Run `/cw:book-cover-design` workflow for professional cover design.

**4. Query Materials (Traditional Publishing)**
- Query letter
- Synopsis (1-page and 2-page)
- Author bio

**5. Publishing Path Decision**
- **Traditional:** Query agents, submit to publishers
- **Self-Publishing:** Format, upload to KDP/other platforms

**6. Final Formatting**
Format manuscript according to your chosen path:
- Traditional: Standard manuscript format
- Self-Publishing: Ebook and print formatting

**Publishing Resources:**
- QueryTracker (agent database)
- Publishers Marketplace (industry news)
- Jane Friedman's blog (publishing advice)
- KDP (Amazon self-publishing)
- Draft2Digital (multi-platform distribution)"

### 5. Workflow End

Display:

"**Thank You for Using the Novel Writing Workflow!**

Your novel is ready to share with the world. Whether you pursue traditional publishing or self-publish, you have a polished, professionally-critiqued manuscript.

Good luck on your publishing journey!

---
*To start a new project, run this workflow again or explore other CW workflows.*"

### WORKFLOW COMPLETE

The workflow is now complete. No further steps.

## 🚨 SUCCESS: All files summarized, next steps provided, user celebrated. FAILURE: Missing summary, no guidance.
