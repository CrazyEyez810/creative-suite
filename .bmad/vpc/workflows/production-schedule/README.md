# Production Schedule Builder Workflow

## Purpose

Plan production timeline and resource allocation across multiple scenes, tracking progress and dependencies for organized AI-assisted virtual production. Creates comprehensive production schedules with realistic effort estimates, dependency mapping, milestone tracking, and progress management systems.

## When to Use

Use this workflow when you have:
- Multiple scenes or segments to produce
- Need to organize production timeline and sequencing
- Want to track dependencies between scenes and assets
- Need effort estimation for AI-assisted production
- Want structured progress tracking and milestone management
- Planning a full project timeline from start to finish

Use this workflow after:
- Scene breakdowns have been created
- Shot technical specs have been defined (optional but helpful)
- Asset specifications have been documented (optional but helpful)
- Project scope and format are clear

## What It Does

Creates comprehensive production schedules through Morgan Vale (Executive Producer) guidance:

**Scene & Asset Inventory:**
- Complete inventory of all scenes/segments to be produced
- Shot counts and complexity ratings for each scene
- Asset requirements and dependencies
- Total project scope quantification

**Effort & Time Estimation:**
- Realistic time estimates for AI-assisted production
- Asset generation time estimates
- Shot generation time estimates
- Audio production and post-production estimates
- Accounts for iteration, refinement, and quality standards

**Dependency Mapping:**
- Asset dependencies (which assets needed for which scenes)
- Scene dependencies (continuity, consistency, technical learning)
- Parallel work opportunities identification
- Critical path analysis (longest dependent task chain)
- Optimal production sequencing recommendations

**Timeline & Milestones:**
- Production phases with deliverables
- Key milestones and completion checkpoints
- Deadline integration and feasibility analysis
- Buffer and contingency planning
- Multiple timeline presentation formats (linear, Gantt-style, Kanban, checklist)

**Progress Tracking System:**
- Status categories for scenes, shots, and assets
- Progress metrics (completion percentages, ahead/behind status)
- Daily and weekly check-in structures
- Issue and risk tracking
- Adaptation and replanning guidance
- Celebration milestones for motivation

## How to Invoke

**Via IDE Command:** Search for "production-schedule" in command palette

**Via Slash Command:** `/vpc:production-schedule`

**Via Agent Menu:** Available through Morgan Vale (Executive Producer) agent menu

## Inputs

**Required:**
- Project name and format
- Project scope (single episode/video, series, or full production)
- Basic scene/segment list (even if rough)

**Recommended (loads automatically if available):**
- Scene breakdown documents from `{output_folder}/scene-breakdowns/*.md`
- Shot technical specs from `{output_folder}/shot-specs/*.md`
- Asset specifications from `{output_folder}/asset-specs/*.md`

**Optional:**
- Target deadline or completion date
- Rough shot counts and complexity estimates (if planning materials not available)

## Outputs

Production schedule document saved to:
`{output_folder}/production-schedule-{project_name}-{date}.md`

Contains:
- Project overview and scope summary
- Complete scene and asset inventories
- Effort and time estimates with assumptions
- Dependency mapping and sequencing plan
- Production timeline with phases and milestones
- Progress tracking system and metrics
- Celebration milestones
- Next steps and workflow integration guidance

## Format-Aware Planning

Adapts timeline and effort estimation to your project format:

**Narrative (Film/Series/Shorts):**
- Phases may follow story acts (Act 1, Act 2, Act 3)
- Character introduction scenes prioritized first
- Continuity and character consistency overhead in estimates
- Complex action sequences may need dedicated phase
- Emotional pacing considerations

**Music Video:**
- Phases may follow music structure (intro, verse, chorus, bridge, outro)
- Performance footage vs concept footage phases
- Synced shots vs B-roll production
- Rhythm and beat-matching time in estimates
- Visual variety balance across timeline

**Documentary/Educational:**
- Interview phase (if applicable)
- B-roll gathering phase
- Archival/reference material phase
- Assembly and narration phase
- Information clarity focus
- Authentic content production time

**Advertisement/Commercial:**
- Hero product shots phase (highest priority)
- Lifestyle/usage shots phase
- Multiple versions/variations phase
- Client review gates built into timeline
- Quick turnaround emphasis
- Brand guidelines compliance checkpoints

## AI-Assisted Production Time Estimation

Virtual production with AI tools differs fundamentally from traditional production:

**No Physical Logistics:**
- No location scouting or setup
- No actor scheduling or coordination
- No equipment rental or transport
- No weather or lighting delays

**AI-Specific Time Factors:**
- Generation iteration and testing
- Quality refinement cycles
- Consistency checking across assets
- Learning curve with AI tools
- Generation credit/capacity constraints
- Review and approval cycles

**Complexity-Based Estimates:**
- **Simple (1-2 complexity):** Quick generation, minimal iteration
- **Moderate (3 complexity):** Several attempts, some refinement
- **Complex (4-5 complexity):** Multiple sessions, significant iteration

**Experience Matters:**
- First-time AI users: Longer learning curve, more experimentation
- Experienced users: Faster iteration, better prompting
- Quality standards: Perfect vs good enough affects timeline

## Production Phases

Typical production phases for most projects:

1. **Pre-Production** - Asset specification and generation
2. **Principal Production** - Scene/shot generation (may be multiple waves)
3. **Post-Production** - Assembly, audio, effects, polish
4. **Review & Iteration** - Quality control, revisions, final touches

Phases adapt to project format and scope. Narrative projects may organize by acts, music videos by music structure, documentaries by content type, and ads by shot priority.

## Timeline Presentation Options

Choose how your timeline is presented:

- **Linear List:** Phase by phase with dates and durations
- **Gantt-Style:** Visual timeline showing phase overlaps and dependencies
- **Kanban Stages:** To-Do, In-Progress, Review, Done columns
- **Simple Checklist:** Just the sequence with checkboxes for tracking

## Progress Tracking & Management

**Status Categories:**
- Not Started - Planning complete, ready to begin
- In Progress - Currently being generated/worked on
- In Review - Completed, awaiting approval
- Approved - Accepted, moving forward
- Needs Revision - Feedback received, requires iteration
- Complete - Finished and approved

**Progress Metrics:**
- Scenes completed vs total scenes
- Shots completed vs total shots
- Assets completed vs total assets
- Percentage complete overall
- Ahead/behind schedule status

**Check-ins:**
- **Daily (5-15 min):** What was completed? What's today's focus? Any blockers?
- **Weekly (30-60 min):** Week's accomplishments, next priorities, timeline adjustments

**Issue Tracking:**
- Blockers - Issues stopping progress
- Risks - Potential problems on horizon
- Dependencies waiting - Tasks waiting on other tasks
- Resource constraints - AI credits, time, tools

## Adaptation & Flexibility

Production schedules should be living documents:

- Re-estimate remaining work regularly
- Adjust timeline as actual effort becomes clear
- Handle scope changes systematically
- Cut or defer non-critical items when needed
- Balance quality vs schedule trade-offs
- Learn from estimates for future projects

## Next Steps After Completion

1. **Start Production** - Begin with Phase 1 (typically asset generation or first scene batch)
2. **Set Up Tracking** - Create tracking system (spreadsheet, Notion, Trello, or simple checklist)
3. **Schedule First Check-in** - Set daily or weekly check-in cadence
4. **Begin Priority Items** - Work on first tasks in recommended sequence
5. **Update Progress Regularly** - Keep schedule current as single source of truth
6. **Celebrate Milestones** - Mark progress and maintain motivation

## Integration with Other Workflows

**Before Production Schedule:**
- **Scene Breakdown** - Create detailed scene plans
- **Shot Technical Specs** - Define technical requirements
- **Asset Specification** - Specify asset details

**During/After Production Schedule:**
- **AI Generation Session** - Execute actual generation work
- **Visual Continuity Check** - Quality control during production
- **Sound Design Planning** - Plan audio during or after visual production
- **Production Schedule** (this workflow) - Update as single source of truth

## Agents Involved

- **Morgan Vale** (Executive Producer) - Timeline planning, resource management, progress tracking, issue resolution, schedule adaptation

## Production Strategy

### Best Practice:

**Create comprehensive production schedule before starting:**
- Gather all planning materials (scene breakdowns, shot specs, asset specs)
- Inventory complete scope (all scenes, shots, assets)
- Estimate effort realistically (account for iteration and refinement)
- Map dependencies carefully (avoid bottlenecks and blockers)
- Create timeline with buffers (learning curve, experimentation, review cycles)
- Set up tracking system (maintain single source of truth)
- Update schedule throughout production (adapt to reality)

### Benefits:

- ✅ Clear production roadmap and priorities
- ✅ Realistic timeline expectations
- ✅ Dependency awareness (no surprises or blockers)
- ✅ Efficient resource allocation
- ✅ Progress visibility for all stakeholders
- ✅ Systematic tracking and adaptation
- ✅ Motivation through milestone celebration

## Notes

- Load existing planning materials for more accurate scheduling
- Update schedule regularly as single source of truth for project status
- Realistic buffers prevent timeline pressure and maintain quality
- Virtual production estimates differ from traditional production (no physical logistics)
- Parallel work opportunities maximize efficiency
- Critical path analysis identifies timeline priorities
- Celebration milestones maintain team motivation
- Adaptation plan allows flexibility when reality differs from estimates
- Morgan Vale's expertise helps create realistic, achievable timelines

---

_Part of the VPC Creative Production Studio module_
