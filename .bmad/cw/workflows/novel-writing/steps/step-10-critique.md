---
name: 'step-10-critique'
description: 'Professional critic review with book-critic agent'

workflow_path: '{project-root}/.bmad/cw/workflows/novel-writing'
thisStepFile: '{workflow_path}/steps/step-10-critique.md'
nextStepFile: '{workflow_path}/steps/step-11-complete.md'

polishedManuscriptFile: '{manuscripts_folder}/{working_title}/polished-manuscript.md'
criticReviewFile: '{manuscripts_folder}/{working_title}/critic-review.md'

bookCriticAgent: '{project-root}/.bmad/cw/agents/book-critic.md'
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.md'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 10: Professional Critique

## STEP GOAL:

Collaborate with the book-critic agent to provide professional-level literary critique, market assessment, and publication readiness evaluation.

## MANDATORY EXECUTION RULES:

- 🛑 Provide honest professional assessment
- 📖 Read complete step file before action
- ✅ Invoke book-critic persona for expertise
- 🎯 Balance critique with commercial viability

## Sequence of Instructions

### 1. Review and Introduce

Read {polishedManuscriptFile}. Invoke book-critic agent.

Display: "**Phase 5: CRITIQUE - Professional Critic Review**

Working with the Book Critic to provide professional assessment...

I'm evaluating your manuscript as a professional critic would - examining craft, marketability, and publication readiness."

### 2. Professional Critique

Evaluate the manuscript:

1. **Executive Summary** - Overall assessment and rating
2. **Genre & Market Positioning** - Where it fits in the market
3. **Craft Analysis:**
   - Plot structure and pacing
   - Character development
   - Prose quality
   - Dialogue effectiveness
   - Theme execution
4. **Strengths** - What works exceptionally well
5. **Weaknesses** - Areas that could still improve
6. **Commercial Viability** - Market potential assessment
7. **Comparable Titles** - Where it sits among published works
8. **Recommendations** - Specific suggestions for improvement
9. **Publication Readiness** - Is it ready for submission?

### 3. Generate Critic Review

Save to {criticReviewFile}:

```markdown
---
title: "{working_title} - Professional Critique"
type: critic-review
workflow: novel-writing
stepsCompleted: ['step-01-setup', 'step-02-premise', 'step-03-world', 'step-04-characters', 'step-05-outline', 'step-06-draft', 'step-07-dialog', 'step-08-beta', 'step-09-revise', 'step-10-critique']
created: {date}
---

# Professional Critique: {working_title}

## Executive Summary
**Overall Rating:** [X/10]
[One paragraph summary]

## Genre & Market Positioning
- **Primary Genre:** {genre}
- **Sub-genres:** [identified sub-genres]
- **Market Position:** [where it fits]
- **Target Readership:** [who will read this]

## Craft Analysis

### Plot
**Rating:** [Strong/Good/Adequate/Needs Work]
[Analysis]

### Character
**Rating:** [Strong/Good/Adequate/Needs Work]
[Analysis]

### Prose
**Rating:** [Strong/Good/Adequate/Needs Work]
[Analysis]

### Pacing
**Rating:** [Strong/Good/Adequate/Needs Work]
[Analysis]

### Theme
**Rating:** [Strong/Good/Adequate/Needs Work]
[Analysis]

## Strengths
1. [Major strength with examples]
2. [Major strength with examples]
3. [Major strength with examples]

## Areas for Improvement
1. [Area with specific suggestions]
2. [Area with specific suggestions]
3. [Area with specific suggestions]

## Commercial Viability
**Market Potential:** [High/Medium/Low]
[Assessment of commercial prospects]

## Comparable Titles
- [Comp 1] - [similarity]
- [Comp 2] - [similarity]

## Final Recommendations
[Prioritized suggestions for final improvements]

## Publication Readiness
**Ready for Submission:** [Yes/With minor revisions/Needs more work]
[Explanation]

---
*Professional Critique - Novel Writing Workflow*
```

### 4. Save and Present Menu

Display: "**Critic review saved to:** {criticReviewFile}

**Phase 5 Complete!** You now have professional-level critique of your manuscript.

**Select an Option:** [A] Advanced Elicitation [P] Party Mode [F] View Full Review [C] Continue to Completion"

- IF C: Load, read, execute {nextStepFile}

## 🚨 SUCCESS: Professional critique completed, saved. FAILURE: Superficial review, missing assessment areas.
