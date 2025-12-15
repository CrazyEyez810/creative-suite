# VPC - Visual Production Companion

**Creative Production Studio for AI-Assisted Filmmaking**

Version: 1.0.0
Module Code: `vpc`
Type: Custom Module

---

## Overview

The Visual Production Companion (VPC) module is a comprehensive production pipeline for AI-assisted film and animation creation. Designed for independent creators working with AI generation tools, VPC provides the complete workflow from script analysis to final delivery - with specialized agents for every aspect of filmmaking.

Built specifically for the "FOREVER" AI/Anime film trilogy project.

---

## Module Contents

### Agents (8 Specialists)

**Creative Leadership:**
- **Director** (`director`) - Creative vision, shot composition, pacing, visual storytelling
- **Executive Producer** (`executive-producer`) - Production planning, resource management, scheduling

**Pre-Production:**
- **Script Consultant** (`script-consultant`) - Script analysis, scene structure, narrative flow
- **Cinematography Advisor** (`cinematography-advisor`) - Camera angles, lighting, visual composition
- **Visual Atmosphere Designer** (`visual-atmosphere-designer`) - Mood, tone, color, environment design
- **Sound Designer** (`sound-designer`) - Audio planning, sound design, music integration

**Production Support:**
- **AI Generation Specialist** (`ai-generation-specialist`) - AI tool optimization, prompt engineering, generation sessions
- **Asset Consistency Advisor** (`asset-consistency-advisor`) - Visual continuity, character consistency, world coherence

### Workflows (10 Production Tools)

**Pre-Production:**
1. **Scene Breakdown** - Transform script scenes into actionable shot lists and asset requirements
2. **Shot Technical Specs** - Define detailed technical specifications for individual shots
3. **Asset Specification** - Document characters, props, environments for consistent generation
4. **Sound Design Planning** - Plan audio landscapes, sound effects, and music cues

**Production:**
5. **AI Generation Session** - Execute and document AI-assisted generation with iterative refinement
6. **Prompt Optimization Lab** - Experiment with and refine prompts for better AI outputs

**Post-Production:**
7. **Visual Continuity Check** - Verify consistency across shots, scenes, and sequences
8. **Final Quality Review** - Comprehensive quality assessment before delivery

**Production Management:**
9. **Production Schedule** - Create and manage production timelines
10. **Notion Documentation Generator** - Export production docs to Notion (optional integration)

---

## Quick Start

### Invoke an Agent

All VPC agents are available via slash commands:

```
/vpc:director
/vpc:cinematography-advisor
/vpc:ai-generation-specialist
```

### Run a Workflow

Workflows can be invoked directly or through agent menus:

```
/vpc:scene-breakdown
/vpc:ai-generation-session
/vpc:final-quality-review
```

### Typical Production Flow

1. **Script Analysis** → Use Script Consultant to analyze your scene
2. **Scene Breakdown** → Transform scene into shot list with Director
3. **Asset Specs** → Define visual requirements with Visual Atmosphere Designer
4. **Shot Specs** → Detail each shot with Cinematography Advisor
5. **Generation Session** → Execute with AI Generation Specialist
6. **Continuity Check** → Verify consistency with Asset Consistency Advisor
7. **Quality Review** → Final assessment before delivery

---

## Configuration

Module configuration is stored in `.bmad/vpc/config.yaml`

**Key Settings:**
- `production_output`: Main output directory for production files
- `scene_breakdowns_path`: Scene breakdown documents
- `shot_specs_path`: Shot specification files
- `asset_specs_path`: Asset documentation
- `generation_sessions_path`: AI generation session logs

**Output Paths:**
All outputs default to `{project-root}/docs/` with organized subdirectories for each workflow type.

---

## Data Directory

The `data/` folder is available for:
- Reference materials (visual style guides, color palettes)
- Asset databases (character refs, location refs)
- Sound libraries (SFX catalogs, music cues)
- Template prompts for AI generation

Currently empty - populate as needed for your production.

---

## Integration Points

**With Other BMAD Modules:**
- **BMM (BMAD Method Manager)**: Use BMM workflows for project planning before VPC production
- **CIS (Creative Innovation Studio)**: Use CIS brainstorming workflows for creative development

**External Integrations:**
- **Notion**: Optional export via `notion-documentation-generator` workflow (requires API setup)

---

## Best Practices

### For Solo Creators

1. **Start Small**: Don't try to spec everything at once - iterate
2. **Use Generation Sessions**: Document your AI generation process for learning
3. **Maintain Continuity**: Regular continuity checks prevent expensive re-work
4. **Trust the Agents**: Each specialist brings focused expertise

### For Team Projects

1. **Shared Asset Specs**: Establish canonical asset documentation early
2. **Consistent Naming**: Use standardized scene/shot numbering
3. **Regular Reviews**: Schedule quality reviews at scene completion
4. **Document Everything**: Use Notion export to keep team aligned

---

## Troubleshooting

**Workflows failing to start?**
- Verify `config.yaml` exists at `.bmad/vpc/config.yaml`
- Check that output folders are writable

**Agent menus showing "todo"?**
- Some agent workflows are still in development
- Available workflows can be invoked directly via slash commands

**Notion integration not working?**
- Set `enable_notion_integration: true` in config.yaml
- Ensure Notion API credentials are configured

---

## Development Status

**Current Version:** 1.0.0 (Initial Release)

**Implemented:**
- ✅ All 8 specialist agents with rich personas
- ✅ All 10 production workflows
- ✅ Complete module structure
- ✅ Configuration system

**In Progress:**
- 🔄 Agent menu workflow connections
- 🔄 Installer infrastructure for easy distribution

**Planned:**
- 📋 Advanced collaboration workflows
- 📋 Automated continuity analysis
- 📋 Export to additional platforms (Shotgrid, Frame.io)

---

## Support

This is a custom module built for the FOREVER project. For issues or enhancements, update workflows using BMAD's `edit-workflow` or `edit-agent` workflows.

---

**Built with BMAD v6** | Module created: 2025-11-20
