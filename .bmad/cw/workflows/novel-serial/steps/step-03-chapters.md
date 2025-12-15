---
name: 'step-03-chapters'
description: 'Iterative chapter creation and publication loop'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-serial'
thisStepFile: '{workflow_path}/steps/step-03-chapters.md'
nextStepFile: '{workflow_path}/steps/step-04-retro.md'

releasePlanFile: '{outlines_folder}/{project_name}/release-plan.md'
publicationLogFile: '{published_folder}/{project_name}/publication-log.md'
editorAgent: '{project-root}/.bmad/cw/agents/editor.md'
dialogSpecialistAgent: '{project-root}/.bmad/cw/agents/dialog-specialist.md'
betaReaderAgent: '{project-root}/.bmad/cw/agents/beta-reader.md'
---

# Step 3: Chapter Loop

## STEP GOAL:

Iteratively create and publish each chapter in the arc.

## CHAPTER LOOP (Repeats for each chapter)

### 3.1 Draft Chapter

Invoke editor agent.

"**Chapter {chapter_counter}: {chapter_title}**"

Draft chapter:
- Follow release plan
- Reference previous chapter
- Target 2,000-5,000 words
- End with hook/cliffhanger
- Maintain serialized pacing

Save to: {drafts_folder}/{project_name}/chapters/chapter-{n}-draft.md

### 3.2 Workshop Dialogue

Invoke dialog-specialist agent.

- Polish character voices
- Add subtext
- Tighten dialogue

Save to: {drafts_folder}/{project_name}/chapters/chapter-{n}-dialog.md

### 3.3 Quick Feedback

Invoke beta-reader agent.

- Quick read
- Check pacing
- Verify hook works
- Spot issues

Save notes to: {drafts_folder}/{project_name}/chapters/chapter-{n}-notes.md

### 3.4 Final Polish

Invoke editor agent.

- Incorporate feedback
- Final prose polish
- Grammar check
- Format for publication

Save to: {drafts_folder}/{project_name}/chapters/chapter-{n}-final.md

### 3.5 Publish

Copy final to: {published_folder}/{project_name}/published-chapters/chapter-{n}.md

Update publication log with:
- Chapter number and title
- Publication date
- Word count
- Brief summary

### 3.6 Continue?

"**Chapter {n} Published!**

Ready for next chapter? (y/n/pause)"

- IF y: Increment counter, repeat loop
- IF n: Exit to retrospective
- IF pause: Save state, exit workflow

## LOOP COMPLETE

When all chapters published:

"**Chapter Loop Complete!** All {chapter_count} chapters published.

**Select:** [C] Continue to Retrospective"

- IF C: Load, read, execute {nextStepFile}
