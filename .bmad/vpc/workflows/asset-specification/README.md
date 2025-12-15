# Asset Specification Workflow

## Purpose

Create detailed visual specifications for recurring assets (characters, props, locations, vehicles) to ensure consistency across AI-assisted generation throughout your project.

## When to Use

Use this workflow when you have:
- Recurring assets that will appear multiple times across your project
- Need for visual consistency across different scenes/shots
- Assets that need detailed documentation for AI generation
- Character, prop, location, or vehicle designs to specify

Use this workflow before:
- AI Generation Session (need specs to guide generation)
- Prompt Optimization Lab (specs inform prompt testing)
- Production at scale (establish consistency first)

## What It Does

Creates comprehensive visual specifications through expert collaboration:

**Taylor Marsh (Asset Consistency Advisor):**
- Guides core visual description development
- Defines key identifying features
- Establishes consistency boundaries
- Creates AI prompt guidance and templates
- Provides reference material organization

**Avery Lumen (Visual Atmosphere Designer):**
- Specifies lighting and atmospheric preferences
- Defines color palette and styling guidelines
- Determines material and texture characteristics
- Provides mood and aesthetic direction

## How to Invoke

**Via IDE Command:** Search for "asset-specification" in command palette

**Via Slash Command:** `/vpc:asset-specification`

**Via Agent Menu:** Available through Taylor or Avery agent menus

## Inputs

- Project name and format
- Asset type (character, prop, location, vehicle, other)
- Asset name/identifier
- Existing descriptions or references (optional)
- Source material from scene breakdowns or shot specs (optional)

## Outputs

Asset specification document saved to:
`{output_folder}/asset-specs/{asset_type}-{asset_name}-spec-{date}.md`

Contains:
- Core visual description with identifying features
- Atmospheric and styling guidelines
- Acceptable variations and evolution timeline
- AI generation prompt templates and keywords
- Reference materials and generation tips
- Consistency boundaries and non-negotiables

## Universal Asset Type Support

This workflow handles ANY type of asset:

**Characters:**
- Physical appearance (age, build, facial features, hair, etc.)
- Expressions and emotional range
- Clothing, accessories, signature items
- Posture, movement style, body language
- Evolution across story (if applicable)

**Props/Objects:**
- Function and purpose
- Physical characteristics and condition
- Scale and proportions
- Distinguishing marks or decorations
- Usage states and contexts

**Locations/Environments:**
- Geography, layout, architectural style
- Scale, dimensions, key landmarks
- Lighting and atmospheric conditions
- Time period indicators
- Weather and seasonal variations

**Vehicles:**
- Type, form, color scheme
- Condition and modifications
- Scale and design aesthetic
- Distinctive features and markings

**Other Asset Types:**
- Flexible framework adapts to any asset category
- Custom specification guidance based on asset needs

## Format-Aware Specifications

Adapts to your project format:

**Narrative (Film/Series/Shorts):**
- Story-relevant details and character development
- Evolution across narrative arc
- Emotional and thematic connections
- Continuity requirements

**Music Video:**
- Visual impact and stylization
- Conceptual and symbolic meaning
- Aesthetic alignment with music
- Bold, high-contrast specifications

**Documentary/Educational:**
- Authenticity and credibility
- Period-accurate details (if historical)
- Realistic representation
- Reference accuracy

**Advertisement/Commercial:**
- Brand guideline compliance
- Aspirational qualities emphasis
- Product integration considerations
- Lifestyle and demographic associations

## Consistency Management

### What This Workflow Defines:

**Must Stay Consistent:**
- Core identifying features
- Fundamental proportions and structure
- Signature elements
- Color palette boundaries

**Can Vary:**
- Angle and perspective
- Distance and framing
- Lighting conditions
- Context and environment
- Condition states (clean vs worn)

**Evolution Over Time:**
- Transformation stages (if applicable)
- Timeline and triggers
- Beginning vs end state differences

## AI Generation Integration

### Prompt Guidance Provided:

- **Core descriptor keywords** - Essential visual elements
- **Style modifiers** - Aesthetic control keywords
- **Detail modifiers** - Quality and resolution guidance
- **Lighting keywords** - From atmospheric specs
- **Negative prompts** - What to avoid
- **Working template** - Copy-paste ready prompt structure

### Generation Tips:

- Recommended dimensions and aspect ratios
- Common issues to watch for
- Settings suggestions for specific AI tools
- Consistency maintenance strategies

## Next Steps After Completion

1. **AI Generation Session** - Generate the asset using this spec
2. **Prompt Optimization Lab** - Test and refine prompts before bulk generation
3. **Create More Specs** - Build library of all recurring assets
4. **Visual Continuity Check** - Validate generated assets against specs
5. **Notion Documentation** - Export specs to Notion for team access

## Agents Involved

- **Taylor Marsh** (Asset Consistency Advisor) - Visual specification and consistency management
- **Avery Lumen** (Visual Atmosphere Designer) - Atmospheric styling and color guidance

## Production Strategy

### Best Practice:

**Specify all recurring assets BEFORE production:**
- Identify all characters, props, and locations from scene breakdowns
- Create specs for each recurring asset
- Build a reference library
- Use specs consistently throughout production

### Benefits:

- ✅ Maintains visual consistency across entire project
- ✅ Speeds up AI generation (ready-made prompts)
- ✅ Reduces trial-and-error in generation
- ✅ Enables parallel production (multiple shots simultaneously)
- ✅ Provides clear reference for quality control

## Notes

- One specification per asset (separate documents)
- Specs are reusable across multiple scenes/shots
- Update specs if asset evolves during production
- Keep specs accessible for entire production team
- Use with Visual Continuity Check workflow for quality control

---

_Part of the VPC Creative Production Studio module_
