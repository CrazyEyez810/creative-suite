# CW Module: Tasks → v6 Migration Plan

**Generated:** 2025-12-03
**Module:** Creative Writing Studio (CW)
**Version:** 2.0.0

---

## Overview

The CW module contains 29 legacy task files from v4/v5 structure. In BMAD v6, tasks are replaced by:
- **Simple actions** → Agent `action=""` handlers
- **Complex processes** → Full workflows (`workflow.yaml` + `instructions.md`)
- **Document creation** → `create-doc.md` task + YAML templates

This plan categorizes all tasks and provides a migration path.

---

## Summary

| Category | Count | Action |
|----------|-------|--------|
| **CORE UTILITIES** | 2 | KEEP (heavily used, work as-is) |
| **INLINE CANDIDATES** | 10 | Move logic to agent `action=""` |
| **WORKFLOW CANDIDATES** | 8 | Convert to proper workflows |
| **ORPHANED** | 9 | Not referenced - DELETE or archive |

---

## 1. CORE UTILITIES (Keep as Tasks)

These are heavily referenced by multiple agents and work well as reusable utilities:

| Task | Referenced By | Recommendation |
|------|---------------|----------------|
| `create-doc.md` | 6 agents (plot-architect, world-builder, character-psychologist, beta-reader, narrative-designer + workflows) | **KEEP** - Template-driven doc creation |
| `execute-checklist.md` | 10 agents (all except orchestrator) | **KEEP** - Universal checklist runner |

**Rationale:** These are genuinely reusable utilities that work across agents. Converting them would create duplication.

---

## 2. INLINE CANDIDATES (Move to Agent Actions)

Simple 3-5 step tasks that belong directly in agent menus:

| Task | Default Agent | Current Steps | Inline To |
|------|---------------|---------------|-----------|
| `brainstorm-premise.md` | plot-architect | 4 steps | `action="Generate 5-10 log-lines..."` |
| `expand-premise.md` | plot-architect | 2 steps | `action="Draft 1-paragraph summary..."` |
| `outline-scenes.md` | plot-architect | 2 steps | `action="Assign scenes to chapters..."` |
| `final-polish.md` | editor | 2 steps | `action="Line-edit for style..."` |
| `publish-chapter.md` | editor | 2 steps | `action="Format and log release..."` |
| `quick-feedback.md` | beta-reader | ~3 steps | `action="Provide quick feedback..."` |
| `provide-feedback.md` | beta-reader | 3 steps | `action="Fill beta feedback form..."` |
| `develop-character.md` | character-psychologist | 3 steps | Use `create-doc.md` + template |
| `build-world.md` | world-builder | 3 steps | Use `create-doc.md` + template |
| `expand-synopsis.md` | plot-architect | 2 steps | `action="Expand synopsis..."` |

### Inline Migration Steps

For each task:
1. Open the agent file that owns this task
2. Find the menu item that references the task
3. Replace `task="path/to/task.md"` with `action="<task instructions>"`
4. Test the agent menu item
5. Mark task file for deletion

---

## 3. WORKFLOW CANDIDATES (Convert to v6 Workflows)

Multi-step processes that deserve full workflow treatment:

| Task | Complexity | New Workflow Location |
|------|------------|----------------------|
| `analyze-story-structure.md` | 6 sections, detailed analysis | `workflows/story-structure-analysis/` |
| `critical-review.md` | Multi-step with template + checklist | `workflows/critical-review/` |
| `advanced-elicitation.md` | Complex interaction pattern | `workflows/advanced-elicitation/` |
| `generate-cover-brief.md` | Multi-step questionnaire | `workflows/cover-brief-creation/` |
| `workshop-dialog.md` | Interactive refinement | `workflows/dialog-workshop/` |
| `character-depth-pass.md` | Deep character analysis | `workflows/character-depth-pass/` |
| `incorporate-feedback.md` | Revision workflow | `workflows/feedback-incorporation/` |
| `kb-mode-interaction.md` | Interactive Q&A mode | `workflows/kb-mode/` |

### Workflow Conversion Steps

For each task:
1. Create new workflow folder: `.bmad/cw/workflows/{workflow-name}/`
2. Create `workflow.yaml` with:
   - name, version, description
   - config_source reference
   - inputs/outputs
   - instructions path
3. Create `instructions.md` from task content
4. Create `checklist.md` if validation needed
5. Update agent menu to use `workflow="path/to/workflow.yaml"`
6. Test the workflow
7. Mark task file for deletion

---

## 4. ORPHANED TASKS (Not Referenced)

These tasks are NOT referenced by any agent menu:

| Task | Notes | Recommendation |
|------|-------|----------------|
| `select-next-arc.md` | Serial writing - not in any menu | Add to bmad-orchestrator or DELETE |
| `generate-scene-list.md` | Superseded by create-doc + template | DELETE |
| `analyze-reader-feedback.md` | Useful for serial writers | Add to beta-reader or DELETE |
| `generate-cover-prompts.md` | Useful for cover-designer | Add to cover-designer menu |
| `assemble-kdp-package.md` | Useful for cover-designer | Add to cover-designer menu |
| `incorporate-feedback.md` | Revision workflow | Convert to workflow |

### Orphan Resolution Steps

1. Review each orphaned task for usefulness
2. Either:
   - Add to relevant agent menu (if useful)
   - Convert to workflow (if complex and useful)
   - Archive to `.bmad/cw/_archive/` (if uncertain)
   - DELETE (if truly obsolete)

---

## Migration Phases

### Phase 1: Cleanup (Low Effort)
- [ ] Review orphaned tasks
- [ ] Delete truly obsolete tasks
- [ ] Archive uncertain tasks
- [ ] Add useful orphans to agent menus

### Phase 2: Inline Simple Tasks (Medium Effort)
- [ ] Inline `brainstorm-premise.md` to plot-architect
- [ ] Inline `expand-premise.md` to plot-architect
- [ ] Inline `outline-scenes.md` to plot-architect
- [ ] Inline `expand-synopsis.md` to plot-architect
- [ ] Inline `final-polish.md` to editor
- [ ] Inline `publish-chapter.md` to editor
- [ ] Inline `quick-feedback.md` to beta-reader
- [ ] Inline `provide-feedback.md` to beta-reader
- [ ] Update `develop-character.md` reference to use create-doc + template
- [ ] Update `build-world.md` reference to use create-doc + template

### Phase 3: Convert to Workflows (High Effort)
- [ ] Convert `analyze-story-structure.md` → `workflows/story-structure-analysis/`
- [ ] Convert `critical-review.md` → `workflows/critical-review/`
- [ ] Convert `advanced-elicitation.md` → `workflows/advanced-elicitation/`
- [ ] Convert `generate-cover-brief.md` → `workflows/cover-brief-creation/`
- [ ] Convert `workshop-dialog.md` → `workflows/dialog-workshop/`
- [ ] Convert `character-depth-pass.md` → `workflows/character-depth-pass/`
- [ ] Convert `incorporate-feedback.md` → `workflows/feedback-incorporation/`
- [ ] Convert `kb-mode-interaction.md` → `workflows/kb-mode/`

### Phase 4: Final Cleanup
- [ ] Delete all migrated task files
- [ ] Update README.md to remove tasks documentation
- [ ] Update install-config.yaml if needed
- [ ] Run full compliance check

---

## Files to Keep

After migration, the `tasks/` folder should contain only:
- `create-doc.md` - Universal template-driven document creation
- `execute-checklist.md` - Universal checklist runner

All other functionality will be in:
- Agent `action=""` handlers (simple tasks)
- `workflows/` folder (complex multi-step processes)

---

## Notes

- The CW module works fine as-is with the legacy tasks structure
- Migration is optional but recommended for v6 compliance
- Each phase can be done independently
- Test thoroughly after each change

---

*Generated by BMad Builder*
