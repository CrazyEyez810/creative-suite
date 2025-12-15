# AI Generation Session Workflow

## Purpose

Execute AI-assisted generation of shots, assets, or scenes with iterative refinement, quality assessment, and comprehensive documentation of results. This workflow guides you through the complete generation process from prompt engineering to final approval, capturing learnings for continuous improvement.

## When to Use

Use this workflow when you are ready to:
- Generate individual shots using AI tools (Midjourney, Runway, Pika, etc.)
- Create assets (characters, props, locations) with AI generation
- Generate full scenes with multiple sequential shots
- Batch generate multiple shots with consistency requirements
- Experiment with new AI tools or techniques

Use this workflow after:
- Shot technical specs have been created (recommended)
- Asset specifications have been documented (recommended)
- Scene breakdowns exist for context (recommended)
- You have AI tool access and are ready to generate

## What It Does

Guides AI-assisted generation through Orion Schrodinger (AI Generation Specialist) with support from the creative team:

**Session Setup:**
- Defines generation scope (shot, batch, asset, scene, test)
- Loads existing specifications for guidance
- Identifies session goals and quality targets

**Tool Selection & Configuration:**
- Selects appropriate AI tools (Midjourney, DALL-E, Runway, Pika, Kling, Luma, etc.)
- Configures technical parameters (resolution, duration, frame rate, quality)
- Establishes generation strategy (iterations, variations, seed control)
- Sets session parameters (budget, quality threshold, exploration limits)

**Prompt Engineering:**
- Crafts effective AI prompts with Orion's expertise
- Applies tool-specific syntax and keywords
- Balances detail vs creative freedom
- Creates negative prompts to avoid artifacts
- Integrates reference materials

**Iterative Generation:**
- Executes first generation round
- Assesses quality (technical, prompt adherence, artistic, specification match)
- Iterates with prompt/parameter refinement
- Documents each iteration round
- Approves when quality threshold met

**Consistency Management:**
- Maintains visual consistency across batch generations
- Controls variation boundaries for asset sets
- Ensures scene flow continuity
- Uses seed control and reference images

**Final Quality Review:**
- Technical quality assessment (Orion)
- Creative quality review (Casey, Avery, Taylor, Alex as applicable)
- Specification compliance verification
- Final approval or recommendations for additional work

**Session Documentation:**
- Complete session log with prompts, iterations, decisions
- File organization and naming
- Prompt library updates
- Knowledge capture for future sessions

## How to Invoke

**Via IDE Command:** Search for "ai-generation-session" in command palette

**Via Slash Command:** `/vpc:ai-generation-session`

**Via Agent Menu:** Available through Orion Schrodinger (AI Generation Specialist) agent menu

## Inputs

**Required:**
- Session type (shot, batch, asset, scene, test)
- Session identifier (specific shot/asset/scene ID or name)
- Generation description (what you want to create)

**Recommended (loads automatically if available):**
- Shot technical specs from `{output_folder}/shot-specs/*.md`
- Asset specifications from `{output_folder}/asset-specs/*.md`
- Scene breakdowns from `{output_folder}/scene-breakdowns/*.md`

**User Provides:**
- AI tool access (Midjourney, Runway, etc.)
- Generation execution (running prompts through tools)
- Iteration participation (reviewing results, providing feedback)

## Outputs

Generation session log saved to:
`{output_folder}/generation-sessions/session-{session_type}-{session_identifier}-{date}.md`

Contains:
- Session overview and description
- AI tools and technical parameters
- Prompt engineering (initial prompts, rationale, negative prompts)
- All generation iterations with results and assessments
- Consistency management notes (if batch/scene/variations)
- Final quality review from all relevant specialists
- Session results and file locations
- Key learnings and recommendations

Additionally creates organized file structure:
`generation-sessions/{session_identifier}-{date}/` containing all generated files, prompts, and references.

## Session Types

### Single Shot Generation
- Detailed iteration on one specific shot
- Focus on achieving exact vision
- Deep prompt refinement
- Multiple quality iterations
- Perfect for hero shots or complex visuals

### Multiple Shots (Batch)
- Generate several shots with consistency
- Seed control and reference image approach
- Unified visual style across batch
- Efficient for sequences or montages
- Maintains lighting and mood consistency

### Asset Generation
- Create characters, props, locations, vehicles
- Controlled variation sets (expressions, angles, etc.)
- Consistency requirements for reuse
- Asset library building
- Foundation for multiple shots/scenes

### Full Scene Generation
- Sequential shot generation with continuity
- Scene flow and pacing
- Character/prop consistency across shots
- Camera progression
- Complete scene assembly

### Test/Experiment
- Explore new AI tools or techniques
- Test prompt strategies
- Compare different approaches
- Document learnings without production pressure
- Build knowledge for future sessions

## AI Tools Supported

### Image Generation:
- **Midjourney** - Artistic, high quality, strong composition
- **DALL-E 3** - Prompt-following, photorealistic, safe
- **Stable Diffusion** - Local, customizable, open-source
- **Leonardo AI** - Consistent characters, fine control

### Video Generation:
- **RunwayML (Gen-3)** - High quality video, motion control
- **Pika** - Creative effects, text-to-video
- **Kling** - Realistic motion, longer durations
- **Luma Dream Machine** - Camera control, cinematic
- **Stable Video Diffusion** - Local, customizable

### 3D/Virtual Production:
- **Unreal Engine** - Real-time 3D, virtual production
- **Blender** - 3D modeling, animation, rendering

### Audio (if applicable):
- **ElevenLabs** - Voice generation, cloning
- **Suno/Udio** - Music generation
- **Adobe Podcast** - Audio enhancement

Orion provides tool-specific guidance for optimal results with each platform.

## Prompt Engineering Expertise

Orion Schrodinger brings specialized prompt engineering knowledge:

**Tool-Specific Syntax:**
- Midjourney parameters (--ar, --s, --c, --q, --v, etc.)
- DALL-E natural language optimization
- Stable Diffusion emphasis and weighting
- Runway motion and camera keywords

**Effective Prompt Structure:**
- Subject and action (what's happening)
- Setting and environment (where)
- Lighting and atmosphere (mood)
- Camera angle and movement
- Style and quality modifiers
- Technical specifications

**Negative Prompts:**
- Common artifacts to avoid
- Quality issues to exclude
- Style elements to remove
- Tool-specific problem areas

**Advanced Techniques:**
- Seed control for consistency
- Reference image integration
- Style locking and character consistency
- Multi-prompt workflows
- Iteration strategies

## Iterative Refinement Process

Generation rarely succeeds on first attempt. This workflow embraces iteration:

**Iteration Cycle:**
1. **Generate** - Execute prompt with AI tool
2. **Assess** - Evaluate results against quality criteria
3. **Analyze** - Identify what's working and what needs improvement
4. **Refine** - Adjust prompts or parameters
5. **Repeat** - Continue until approved or budget exhausted

**Quality Thresholds:**
- **Approved for Production** - Meets all requirements, ready to use
- **Approved with Notes** - Usable but may need minor post-processing
- **Needs Additional Work** - Requires another session or different approach
- **Not Approved** - Does not meet minimum standards

**Iteration Strategies:**
- Small refinements (adjust keywords, tweak parameters)
- Medium changes (restructure prompt, add references)
- Major pivots (completely new approach, different tool)

Orion guides optimal iteration strategy based on results.

## Consistency Management

For batch, scene, or asset variation generation, maintaining consistency is critical:

**Consistency Elements:**
- Character appearance (facial features, clothing, proportions)
- Lighting setup (direction, quality, color temperature)
- Color palette and grading
- Style and artistic approach
- Environment details and props
- Camera characteristics

**Consistency Techniques:**
- **Seed Control** - Use same generation seed across shots
- **Reference Images** - Use first approved gen as style reference
- **Prompt Base** - Keep core prompt elements identical
- **Variation Prompts** - Only change specific elements
- **Style Locking** - Tool-specific consistency features (Midjourney cref, style reference)

**Taylor Marsh's Role:**
- Reviews consistency across batch/scene
- Identifies consistency breaks
- Recommends correction techniques
- Approves consistent sets

## Quality Assessment Framework

Multi-dimensional quality evaluation:

**Technical Quality (Orion):**
- Resolution and clarity
- Artifacts, glitches, distortions
- Frame rate and duration (video)
- File format and export quality

**Prompt Adherence (Orion):**
- Did AI follow the prompt accurately?
- Are all specified elements present?
- Are unwanted elements absent?

**Artistic Quality:**
- **Composition** (Casey Dumont) - Framing, rule of thirds, visual flow
- **Lighting** (Avery Lumen) - Quality, direction, mood, atmosphere
- **Color** (Avery Lumen) - Palette, grading, emotional tone

**Specification Compliance:**
- Matches shot technical specs (if loaded)
- Matches asset specification (if loaded)
- Fulfills scene breakdown intent (if loaded)

**Consistency** (Taylor Marsh, if applicable):
- Maintains visual consistency across batch
- Preserves asset core identity through variations
- Scene flow and continuity

## Knowledge Capture & Learning

Every session builds institutional knowledge:

**Document Successful Techniques:**
- Prompts that worked exceptionally well
- Keywords and modifiers with strong results
- Tool-specific tricks discovered
- Parameter combinations that succeeded

**Document Failed Approaches:**
- Prompts that didn't work
- Common pitfalls to avoid
- Tool limitations encountered
- Ineffective iteration strategies

**Build Prompt Library:**
- Save successful prompts for reuse
- Categorize by generation type
- Note tool compatibility
- Include context and use cases

**Efficiency Insights:**
- Time/credit efficiency observations
- Quality vs iteration trade-offs
- Optimal generation strategies
- Tool selection lessons

## Integration with Other Workflows

**Before AI Generation Session:**
- **Shot Technical Specs** - Create detailed technical requirements
- **Asset Specification** - Define asset appearance and consistency needs
- **Scene Breakdown** - Understand scene context and intent

**During AI Generation Session:**
- **This Workflow** - Execute generation with iteration and quality control

**After AI Generation Session:**
- **Visual Continuity Check** - Verify consistency across multiple generations
- **Production Schedule** - Update progress tracking
- **Final Quality Review** - Comprehensive project-level QC

## Next Steps After Completion

**If Generation Approved:**
1. File is ready for production use
2. May integrate into scene assembly
3. May need post-processing (color grading, editing, compositing)
4. Update production schedule with completed item

**If Additional Sessions Needed:**
1. Create missing specifications first (shot specs, asset specs)
2. Run additional generation sessions for remaining shots/assets
3. Maintain consistency with approved generations
4. Follow recommended session order

**Continuous Improvement:**
1. Review session learnings
2. Update prompt library
3. Refine generation strategies
4. Optimize tool selection for future work

## Agents Involved

- **Orion Schrodinger** (AI Generation Specialist) - Tool selection, prompt engineering, technical quality assessment, iteration guidance
- **Casey Dumont** (Cinematography Advisor) - Shot composition and camera work review
- **Avery Lumen** (Visual Atmosphere Designer) - Lighting, mood, color review
- **Taylor Marsh** (Asset Consistency Advisor) - Consistency management across batch/variations
- **Alex Rennick** (Director) - Scene flow and creative intent review (for scenes)

## Production Strategy

### Best Practice:

**Prepare before generating:**
- Create shot specs or asset specs first
- Understand scene context and intent
- Set realistic quality thresholds
- Budget adequate time for iteration

**Generate systematically:**
- Start with hero shots or key assets
- Establish style with first approved generation
- Use approved gens as references for consistency
- Batch similar shots together

**Document thoroughly:**
- Capture all prompts and settings
- Save all iterations (even rejected ones)
- Note what worked and what didn't
- Build prompt library continuously

**Iterate intelligently:**
- Small refinements before major pivots
- Assess each iteration against quality criteria
- Know when to stop (diminishing returns)
- Balance quality vs time/budget

### Benefits:

- ✅ Systematic approach to AI generation
- ✅ Quality control through multi-specialist review
- ✅ Consistency across batch/scene generations
- ✅ Comprehensive documentation for reproducibility
- ✅ Continuous learning and improvement
- ✅ Efficient iteration with expert guidance
- ✅ Production-ready assets and shots

## Notes

- Virtual production allows unlimited iteration (no physical constraints)
- AI tools evolve rapidly - update tool knowledge regularly
- Prompt engineering is a skill that improves with practice
- Seed control and reference images are key to consistency
- Quality threshold should balance perfection with practical constraints
- Failed iterations provide valuable learning (document them)
- Different AI tools excel at different generation types
- Budget adequate time for iteration and refinement
- This workflow builds a valuable prompt library over time

---

_Part of the VPC Creative Production Studio module_
