# Creative Writing Studio (CW Module)

**Version:** 2.0.0 (BMAD v6)
**Author:** cr4zy3y3z
**Module Code:** `cw`
**Slash Prefix:** `/cw:`

Transform your AI into a complete creative writing studio with specialized agents for fiction, screenwriting, and narrative design.

## Overview

The Creative Writing Studio is a comprehensive BMAD v6 module that provides structured AI assistance throughout your creative writing process - from initial premise to publication-ready manuscript. Whether you're crafting novels, screenplays, short stories, or web serials, this module provides the agents, workflows, and tools you need.

## Features

### 🤖 11 Specialized Writing Agents

**Core Writing Team:**
1. **Plot Architect** (`plot-architect`) - Story structure, pacing, and narrative arc design
2. **Character Psychologist** (`character-psychologist`) - Deep character development and psychology
3. **World Builder** (`world-builder`) - Setting, universe, and environment creation
4. **Editor** (`editor`) - Style, grammar, consistency, and flow refinement
5. **Beta Reader** (`beta-reader`) - First reader perspective and feedback simulation

**Specialist Agents:**
6. **Dialog Specialist** (`dialog-specialist`) - Natural dialogue, voice, and conversation crafting
7. **Narrative Designer** (`narrative-designer`) - Interactive storytelling and branching narratives
8. **Genre Specialist** (`genre-specialist`) - Genre conventions, tropes, and market awareness
9. **Book Critic** (`book-critic`) - Professional literary analysis and review
10. **Cover Designer** (`cover-designer`) - Book cover concepts and KDP publishing
11. **BMad Orchestrator** (`bmad-orchestrator`) - Agent coordination and workflow management

### 📖 8 Complete Workflows

**Novel Writing:**
- `/cw:novel-writing` - Traditional end-to-end novel development
- `/cw:novel-greenfield` - Brand new novel from scratch with full lifecycle
- `/cw:novel-snowflake` - Randy Ingermanson's Snowflake Method implementation
- `/cw:novel-serial` - Iterative web serial fiction (Royal Road, Wattpad, Patreon)

**Specialized Formats:**
- `/cw:screenplay-development` - Professional three-act screenplay with industry formatting
- `/cw:short-story-creation` - Streamlined short fiction workflow
- `/cw:series-planning` - Multi-book/season series architecture
- `/cw:book-cover-design` - Amazon KDP cover design and specifications

### ✅ 27 Quality Checklists

**Genre-Specific:**
- Fantasy, Sci-Fi, Romance, Mystery, Thriller, Horror
- Fantasy Magic System, Sci-Fi Technology Plausibility
- Romance Emotional Beats, Mystery Clue Trail
- Cyberpunk Aesthetic, Steampunk Gadget, Orbital Mechanics

**Technical Quality:**
- Plot Structure, Character Consistency, Timeline Continuity
- Scene Quality, Dialogue Authenticity, Pacing/Stakes
- World-Building Continuity, Foreshadowing Payoff
- Line Edit Quality, Publication Readiness

**Publishing:**
- KDP Cover Ready, eBook Formatting, Marketing Copy
- Sensitivity/Representation, YA Appropriateness
- Beta Feedback Closure, Genre Tropes

### 📝 26 Writing Tasks

**Creation:**
- Create documents, develop characters, build worlds
- Brainstorm premises, expand synopses, outline scenes
- Create draft sections, generate scene lists

**Analysis:**
- Analyze story structure, provide feedback, critical review
- Execute checklists, workshop dialogue, character depth pass

**Publishing:**
- Assemble KDP package, generate cover briefs/prompts
- Publish chapters, incorporate feedback, final polish
- Analyze reader feedback, select next arc

### 🎭 8 Professional Templates

- `character-profile-tmpl.yaml` - Comprehensive character development
- `story-outline-tmpl.yaml` - Three-act structure planning
- `world-guide-tmpl.yaml` - World-building documentation
- `scene-list-tmpl.yaml` - Scene-by-scene breakdown
- `chapter-draft-tmpl.yaml` - Chapter structure template
- `premise-brief-tmpl.yaml` - Story concept development
- `beta-feedback-form.yaml` - Structured reader feedback
- `cover-design-brief-tmpl.yaml` - Cover concept specifications

## Installation

This is a custom module located at `.bmad/cw/`.

### Configuration

The module uses `{project-root}/.bmad/cw/config.yaml` for all configuration.

**Output Folders:**
- Main: `{project-root}/docs/creative-writing/`
- Manuscripts: `{project-root}/docs/creative-writing/manuscripts/`
- Characters: `{project-root}/docs/creative-writing/characters/`
- Worldbuilding: `{project-root}/docs/creative-writing/worldbuilding/`
- Outlines: `{project-root}/docs/creative-writing/outlines/`
- Drafts: `{project-root}/docs/creative-writing/drafts/`
- Published: `{project-root}/docs/creative-writing/published/`

## Usage

### Activating Agents

Load any specialist agent via slash command:
```
/cw:agent:plot-architect
/cw:agent:character-psychologist
/cw:agent:world-builder
/cw:agent:editor
/cw:agent:beta-reader
/cw:agent:dialog-specialist
/cw:agent:narrative-designer
/cw:agent:genre-specialist
/cw:agent:book-critic
/cw:agent:cover-designer
/cw:agent:bmad-orchestrator
```

### Running Workflows

Execute workflows directly:
```
/cw:novel-writing          # Traditional novel workflow
/cw:novel-greenfield       # New novel from scratch
/cw:novel-snowflake        # Snowflake Method
/cw:novel-serial           # Web serial fiction
/cw:screenplay-development # Professional screenplay
/cw:short-story-creation   # Short fiction
/cw:series-planning        # Multi-book series
/cw:book-cover-design      # KDP cover design
```

## Use Cases

### Novel Writing
- Premise development and market positioning
- Three-act structure with subplot integration
- Character arc tracking across chapters
- Beta feedback simulation before human readers
- Complete manuscript from concept to publication

### Screenplay Development
- Industry-standard Fountain formatting
- Visual storytelling emphasis
- Dialogue-driven narrative
- Scene/location optimization
- Save the Cat, Hero's Journey, 3-act structures

### Web Serial Fiction
- Regular release schedule management
- Chapter-by-chapter iteration
- Reader engagement tracking
- Patreon/Royal Road/Wattpad optimization

### Series Planning
- Multi-book continuity management
- Character evolution across volumes
- World expansion strategies
- Reader retention hooks
- Master roadmap for entire series

### Publishing Preparation
- KDP package assembly
- Cover design briefs with AI prompts
- Marketing copy generation
- Genre positioning
- Technical specification compliance

## Module Structure

```
.bmad/cw/
├── agents/                  # 11 specialized writing agents
├── workflows/               # 8 complete writing workflows
├── tasks/                   # 26 writing tasks
├── templates/               # 8 professional templates
├── checklists/              # 27 quality checklists
├── data/                    # Reference data and knowledge bases
├── utils/                   # Utility files
├── agent-teams/             # Multi-agent collaboration configs
├── config.yaml              # Module configuration
└── README.md               # This file
```

## Agent Personalities

Each agent has a distinct personality and expertise:

- **Plot Architect** - Analytical, structural, methodical
- **Character Psychologist** - Empathetic, insightful, detail-oriented
- **World Builder** - Imaginative, systematic, immersive
- **Editor** - Precise, constructive, supportive
- **Beta Reader** - Honest, enthusiastic, reader-focused
- **Dialog Specialist** - Ear-tuned, character-focused, rhythm-aware
- **Narrative Designer** - Interactive, choice-driven, systems-thinking
- **Genre Specialist** - Market-aware, trope-savvy, trend-conscious
- **Book Critic (Evelyn Clarke)** - Literary, analytical, standards-driven
- **Cover Designer (Iris Vega)** - Visual, market-savvy, brand-focused
- **BMad Orchestrator** - Coordinating, adaptive, team-focused

## Credits

**Original Concept:** Wes
**BMAD v6 Conversion:** cr4zy3y3z
**BMAD Method Framework:** Brian (BMad)

## Version History

- **2.0.0** (2025-11-19) - Complete BMAD v6 conversion, custom module structure
- **1.1.1** (2024) - Original expansion pack version
- **1.0.0** (2024) - Initial release

## License

This custom module follows the same license as BMAD Method core.

---

**Ready to write?** Load an agent or run a workflow to get started!
