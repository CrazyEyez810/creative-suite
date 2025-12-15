---
name: 'step-08-complete'
description: 'Workflow completion and next steps'

# Path Definitions
workflow_path: '{project-root}/.bmad/cw/workflows/short-story-creation'

# File References
thisStepFile: '{workflow_path}/steps/step-08-complete.md'
workflowFile: '{workflow_path}/workflow.md'
checklistFile: '{workflow_path}/checklist.md'

# Output Files
premiseFile: '{outlines_folder}/{working_title}/premise.md'
outlineFile: '{outlines_folder}/{working_title}/outline.md'
draftFile: '{drafts_folder}/{working_title}/draft-story.md'
tightenedFile: '{drafts_folder}/{working_title}/tightened-story.md'
betaFeedbackFile: '{drafts_folder}/{working_title}/beta-feedback.md'
finalStoryFile: '{manuscripts_folder}/{working_title}/final-story.md'
---

# Step 8: Workflow Completion

## STEP GOAL:

Complete the workflow with validation, provide comprehensive summary of all generated files, and offer guidance for next steps including submission.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ This is the final step - celebratory and supportive
- ✅ Provide clear guidance for what comes next
- ✅ Ensure user has everything they need
- ✅ Maintain encouraging, congratulatory tone

### Step-Specific Rules:

- 🎯 Focus on completion and next steps
- 🚫 FORBIDDEN to start new workflows automatically
- 💬 Approach: Celebratory, helpful, forward-looking
- 📋 Provide actionable next steps for submission

## EXECUTION PROTOCOLS:

- 🎯 Run validation checklist if available
- 💾 Summarize all generated files
- 📖 Provide submission guidance
- 🚫 FORBIDDEN to leave user without clear next steps

## CONTEXT BOUNDARIES:

- Available context: All previous step outputs
- Focus: Completion and transition to submission
- Limits: Workflow ends here
- Dependencies: All previous steps must be complete

## Sequence of Instructions (Do not deviate, skip, or optimize)

### 1. Run Validation (if checklist exists)

If {checklistFile} exists, run validation checklist.

Display validation results to user.

### 2. Completion Announcement

Display to user:

"**Short Story Creation Workflow Complete, {user_name}!**

Your short story **\"{working_title}\"** is complete!

🎉 Congratulations on taking your story from concept to publication-ready manuscript!"

### 3. Generated Files Summary

Display complete file summary:

"**All Generated Files:**

📝 **Planning & Development:**
- **Premise:** {premiseFile}
- **Outline:** {outlineFile}

✍️ **Drafting:**
- **Initial Draft:** {draftFile}
- **Tightened Draft:** {tightenedFile}

📋 **Feedback:**
- **Beta Feedback:** {betaFeedbackFile}

📖 **Final Manuscript:**
- **Publication-Ready:** {finalStoryFile}

**Story Statistics:**
- **Genre:** {genre}
- **Final Word Count:** [X] words
- **Target:** {target_word_count} words"

### 4. Submission Guidance

Display submission information:

"**Next Steps for Submission:**

**1. Formatting for Submission**
Most publications require Standard Manuscript Format:
- 12pt Times New Roman or Courier
- Double-spaced
- 1-inch margins
- Header with name, title, page number
- Contact info on first page

**2. Research Target Markets**
Find publications that match your:
- Genre: {genre}
- Word count: [X] words
- Style and tone

**3. Common Submission Markets by Genre:**

**Literary Fiction:**
- The New Yorker, Granta, Paris Review
- One Story, Glimmer Train, Ploughshares

**Science Fiction/Fantasy:**
- Clarkesworld, Tor.com, Lightspeed
- Strange Horizons, Apex Magazine

**Horror:**
- Nightmare Magazine, Dark Matter
- Cemetery Dance, Pseudopod

**General/Mixed Genre:**
- Fiction magazines, writing contests
- Anthologies, literary journals

**4. Submission Tools:**
- Duotrope (paid, comprehensive)
- The Submission Grinder (free)
- Ralan.com (speculative fiction)

**5. Track Your Submissions:**
Keep a spreadsheet with:
- Publication name
- Date submitted
- Response time expectation
- Status
- Outcome"

### 5. Additional Resources

Display:

"**Additional Resources:**

**For Cover Design (if self-publishing):**
- Run `/cw:book-cover-design` workflow

**For Expanding to Novel:**
- Run `/cw:novel-writing` workflow

**For More Short Stories:**
- Run this workflow again with a new idea!

**Pro Tips:**
- Submit to multiple publications simultaneously (unless they prohibit it)
- Keep writing while submissions are pending
- Rejection is part of the process - keep submitting!
- Consider a writing group for ongoing feedback"

### 6. Workflow End

Display:

"**Thank You for Using the Short Story Creation Workflow!**

Your story is ready to share with the world. Good luck with your submissions!

---

*To start a new project, run this workflow again or choose another CW workflow.*"

### 7. WORKFLOW COMPLETE

The workflow is now complete. No further steps.

The user may:
- Start a new workflow
- Continue editing their story manually
- Ask questions about submission
- Exit

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Validation checklist run (if available)
- All generated files summarized clearly
- File paths provided for easy access
- Submission guidance provided
- Next steps clearly outlined
- User congratulated appropriately
- Workflow cleanly concluded

### ❌ SYSTEM FAILURE:

- Not providing complete file summary
- Missing file paths
- Not providing submission guidance
- Leaving user without clear next steps
- Automatically starting new workflow
- Not celebrating the accomplishment

**Master Rule:** This is the final step. Provide complete closure and clear guidance for the user's next actions.
