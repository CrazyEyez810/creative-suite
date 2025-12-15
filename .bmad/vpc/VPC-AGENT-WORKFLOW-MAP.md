# VPC Agent-Workflow Integration Map

Quick reference showing which agents appear in which workflows.

---

## Agents Overview

| Agent | Icon | Role | Has Standalone Workflow? |
|-------|------|------|--------------------------|
| Jordan Paige | 📖 | Script Consultant | No (collaborative) |
| Alex Rennick | 🎬 | Director | No (collaborative) |
| Casey Dumont | 📷 | Cinematography Advisor | No (collaborative) |
| **Avery Lumen** | 🎨 | **Visual Atmosphere Designer** | **No (collaborative)** |
| Sage Harmonic | 🎵 | Sound Designer | Yes (`sound-design-planning`) |
| Taylor Marsh | 🔍 | Asset Consistency Advisor | No (collaborative) |
| Orion Schrodinger | 🤖 | AI Generation Specialist | Yes (`prompt-optimization-lab`) |
| Morgan Vale | 💼 | Executive Producer | Yes (`production-schedule`) |

---

## Workflow Integration Matrix

| Workflow | Jordan<br>📖 | Alex<br>🎬 | Casey<br>📷 | **Avery**<br>🎨 | Sage<br>🎵 | Taylor<br>🔍 | Orion<br>🤖 | Morgan<br>💼 |
|----------|:------:|:----:|:-----:|:------:|:----:|:------:|:-----:|:------:|
| **scene-breakdown** | ✅ | ✅ | - | - | - | - | - | ✅ |
| **shot-technical-specs** | - | - | ✅ | **✅** | ✅ | - | - | - |
| **asset-specification** | - | - | - | **✅** | - | ✅ | - | - |
| **sound-design-planning** | - | - | - | - | ✅ | - | - | - |
| **production-schedule** | - | - | - | - | - | - | - | ✅ |
| **ai-generation-session** | - | - | - | **✅** | - | ✅ | ✅ | - |
| **prompt-optimization-lab** | - | - | - | - | - | - | ✅ | - |
| **visual-continuity-check** | - | - | ✅ | **✅** | - | ✅ | - | - |
| **final-quality-review** | ✅ | ✅ | - | **✅** | ✅ | ✅ | - | ✅ |
| **notion-documentation-generator** | - | - | - | **✅** | - | - | - | - |

**Legend:**
- ✅ = Agent actively contributes in this workflow
- (**✅**) = Avery Lumen highlighted
- `-` = Agent not involved

---

## Workflow Details

### 1. scene-breakdown
**Purpose:** Transform script into actionable production components with shot lists and asset requirements

**Agents:**
- **Jordan Paige** (Step 2) - Script analysis, emotional arc, story beats
- **Alex Rennick** (Step 3) - Creative shot planning and direction
- **Morgan Vale** (Step 5) - Production planning and scheduling

**Output:** Scene breakdown document with shot list, asset requirements, production plan

---

### 2. shot-technical-specs
**Purpose:** Add technical specifications (camera, lighting, audio) to shots for AI generation

**Agents:**
- **Casey Dumont** (Step 2) - Cinematography: angles, shot sizes, movement, framing
- **Avery Lumen** (Step 3) - Lighting: setup, color palette, atmospheric elements
- **Sage Harmonic** (Step 4) - Audio: ambient, dialogue, music, SFX specifications

**Output:** Complete technical specification document ready for AI generation

---

### 3. asset-specification
**Purpose:** Create detailed visual specifications for characters, props, and locations

**Agents:**
- **Taylor Marsh** (Step 2) - Core visual description and identifying features
- **Avery Lumen** (Step 3) - Atmospheric styling, lighting preferences, color palette
- **Taylor Marsh** (Step 5) - AI prompt guidance and keywords

**Output:** Asset specification document ensuring consistency across AI generation

---

### 4. sound-design-planning
**Purpose:** Plan comprehensive audio landscape (music, SFX, ambient, dialogue)

**Agents:**
- **Sage Harmonic** (All steps) - Complete sound design planning

**Output:** Sound design plan document for scene or project level

---

### 5. production-schedule
**Purpose:** Plan production timeline and resource allocation across multiple scenes

**Agents:**
- **Morgan Vale** (All steps) - Production scheduling, dependencies, tracking

**Output:** Production schedule with timeline, milestones, and tracking system

---

### 6. ai-generation-session
**Purpose:** Execute AI generation for shots/assets with iterative refinement

**Agents:**
- **Orion Schrodinger** (Steps 1-4) - AI tool selection, prompt crafting, generation execution
- **Taylor Marsh** (Step 5) - Consistency validation against specifications
- **Avery Lumen** (Step 6) - Atmosphere and lighting quality review

**Output:** Generated content with quality assessment and iteration history

---

### 7. prompt-optimization-lab
**Purpose:** Experiment with and optimize AI prompts before production

**Agents:**
- **Orion Schrodinger** (All steps) - Prompt experimentation and optimization

**Output:** Optimized prompt templates with performance analysis

---

### 8. visual-continuity-check
**Purpose:** Validate generated content for visual consistency and continuity

**Agents:**
- **Taylor Marsh** (Steps 3-5) - Character, location, and props consistency
- **Avery Lumen** (Step 6) - Lighting, color grading, and atmosphere continuity
- **Casey Dumont** (Referenced) - Cinematography technical review

**Output:** Continuity review with scored assessment and prioritized fix list

---

### 9. final-quality-review
**Purpose:** Comprehensive quality assessment before project delivery

**Agents:**
- **Alex Rennick** (Step 2) - Technical quality and cinematography review
- **Jordan Paige** (Step 3) - Creative intent and narrative alignment
- **Taylor Marsh** (Step 4) - Overall continuity assessment
- **Sage Harmonic** (Step 5) - Audio quality review
- **Avery Lumen** (Referenced) - Visual atmosphere scoring
- **Morgan Vale** (Step 7) - Final approval decision

**Output:** Quality review document with overall scoring and approval decision

---

### 10. notion-documentation-generator
**Purpose:** Export project documentation to Notion-compatible format

**Agents:**
- All agents credited for their contributions
- **Avery Lumen** credited for atmospheric design work

**Output:** Comprehensive project documentation for Notion

---

## Agent Availability Outside Workflows

All agents can be invoked directly via their agent menu for:
- **Ad-hoc consultations** - Quick questions outside structured workflows
- **Expert guidance** - Specialized advice on their domain
- **Learning** - Understanding principles and techniques

**Example: Avery Lumen Menu**
- 💡 Lighting Design Consultation
- 🎨 Color Palette Development
- 🌅 Atmospheric Mood Analysis
- 📚 Visual Reference Deep Dive

---

## Design Philosophy

### Standalone Workflows (3)
Some agents have dedicated workflows because their work is **standalone and comprehensive:**
- **Sage Harmonic** → `sound-design-planning` (complete audio planning)
- **Orion Schrodinger** → `prompt-optimization-lab` (experimentation system)
- **Morgan Vale** → `production-schedule` (project-wide scheduling)

### Collaborative Integration (5)
Other agents are **embedded collaboratively** because their expertise supports and enhances other specialists:
- **Jordan Paige** - Script analysis serves multiple workflows
- **Alex Rennick** - Creative direction guides technical choices
- **Casey Dumont** - Cinematography specs inform lighting and atmosphere
- **Avery Lumen** - Atmospheric design enhances shots, assets, and quality
- **Taylor Marsh** - Consistency validation spans multiple workflows

**This is intentional design** - not every agent needs a workflow. Some are force multipliers.

---

_Last Updated: 2025-11-21_
_Part of VPC (Creative Production Studio) Module_
