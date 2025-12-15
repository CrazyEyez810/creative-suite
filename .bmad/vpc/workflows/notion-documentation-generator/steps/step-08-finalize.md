---
name: 'step-08-finalize'
description: 'Compile and format final documentation'

# Path Definitions
workflow_path: '{project-root}/.bmad/vpc/workflows/notion-documentation-generator'

# File References
thisStepFile: '{workflow_path}/steps/step-08-finalize.md'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/project-documentation/{project_title}-documentation-{date}.md'
validationChecklist: '{workflow_path}/checklist.md'

# Task References
advancedElicitationTask: '{project-root}/.bmad/core/tasks/advanced-elicitation.xml'
partyModeWorkflow: '{project-root}/.bmad/core/workflows/party-mode/workflow.md'
---

# Step 8: Compile and Format Final Documentation

## STEP GOAL:

To compile all sections into comprehensive documentation formatted for target platform.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: This is the final step - no nextStepFile
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:

- ✅ You are wrapping up documentation
- ✅ Format for target platform
- ✅ Ensure comprehensive coverage
- ✅ Provide usage guidance

### Step-Specific Rules:

- 🎯 Focus on compilation and formatting
- 🚫 FORBIDDEN to end without saving documentation
- 💬 Approach: Organized, platform-appropriate
- 📋 Verify all sections complete

## EXECUTION PROTOCOLS:

- 🎯 Format documentation for target platform
- 💾 Save complete documentation
- 📖 Provide platform-specific usage guidance
- 🚫 FORBIDDEN to end without clear next steps

## CONTEXT BOUNDARIES:

- Available context: All previous steps
- Focus: Compilation and formatting
- Limits: No new content creation
- Dependencies: Requires all previous steps

## SEQUENCE OF INSTRUCTIONS (Do not deviate, skip, or optimize)

### 1. Apply Platform-Specific Formatting

**If Notion:**
- Use headers (H1, H2, H3) for hierarchy
- Create toggles for expandable sections
- Use callouts for important notes
- Include tables for asset library and specifications
- Add dividers between major sections
- Suggest database structure for assets

**If Markdown/GitHub:**
- Use standard markdown formatting
- Include table of contents with links
- Use code blocks for technical specs
- Include relative links to project files
- Format for GitHub rendering

**If Google Docs/Confluence:**
- Use heading styles for hierarchy
- Include table of contents
- Use tables for structured data
- Add page breaks between major sections

### 2. Verify Documentation Sections

**Documentation Sections (Final Order):**
1. Project Overview - High-level metadata and description
2. Creative Vision - Creative intent, decisions, evolution
3. Asset Library - All assets with specifications
4. Production Workflow - Phases, tools, process
5. Technical Specifications - Standards and requirements
6. Lessons Learned - Successes, challenges, recommendations
7. Appendices - Links to all source documentation

### 3. Quality Checks

Verify:
- All sections complete and well-organized
- No missing information or placeholders
- Formatting appropriate for platform
- Links and references work correctly
- Clear and understandable for intended audience

### 4. Save Final Documentation

Save complete documentation to `{outputFile}`.

Update frontmatter:
```yaml
stepsCompleted: [1, 2, 3, 4, 5, 6, 7, 8]
lastStep: 'complete'
status: 'complete'
```

Confirm: "Documentation saved to: {outputFile}"

### 5. Provide Usage Guidance

**If Notion:**
1. Create new page in Notion
2. Import or paste markdown content
3. Adjust formatting (toggles, callouts, databases)
4. Link to project files if accessible
5. Share with team

**If Markdown/GitHub:**
1. Add to project repository
2. Push to GitHub
3. Verify rendering
4. Link from project index

**If Google Docs:**
1. Create new Google Doc
2. Paste content
3. Apply heading styles
4. Format tables
5. Share with team

### 6. Documentation Maintenance

Recommend keeping documentation updated:
- Update if project scope expands
- Add new learnings as discovered
- Revise best practices based on experience
- Archive when project complete

### 7. Celebrate Completion

"Project Documentation Complete! 📚

**Project:** {{project_title}}
**Platform:** {{documentation_platform}}
**Sections:** 7 comprehensive sections

Your documentation is ready to import to {{documentation_platform}}.

This provides:
- Complete project reference for future
- Team knowledge preservation
- Portfolio or client deliverable material
- Learning archive for improvement
- Template for similar future projects"

### 8. Present Final Menu

Display: **Select an Option:** [X] Exit

#### Menu Handling Logic:

- IF X: End workflow with final save confirmation

## CRITICAL STEP COMPLETION NOTE

This is the FINAL STEP. When user selects [X] Exit, confirm the document is saved and end the workflow gracefully.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- All sections compiled
- Platform-specific formatting applied
- Documentation saved
- Usage guidance provided
- User knows how to use documentation

### ❌ SYSTEM FAILURE:

- Not saving documentation
- Not applying platform formatting
- Not providing usage guidance

**Master Rule:** Skipping steps, optimizing sequences, or not following exact instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
