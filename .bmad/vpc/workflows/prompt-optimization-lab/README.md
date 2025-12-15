# Prompt Optimization Lab Workflow

## Purpose

Experiment with AI prompt techniques, test variations systematically, and develop optimized prompts before production generation. This workflow helps you discover what works best through rigorous experimentation, saving time and credits in actual production.

## When to Use

Use this workflow when you want to:
- Optimize prompts before committing to production generation
- Test different prompting techniques systematically
- Understand which keywords and structures work best
- Explore AI tool capabilities and behaviors
- Improve prompt consistency and reliability
- Reduce trial-and-error in production sessions
- Build a library of proven prompt templates

Use this workflow before:
- AI Generation Session (to have optimized prompts ready)
- Large batch generation projects (to establish best approach)
- Asset generation requiring consistency (to dial in technique)

## What It Does

Guides systematic prompt experimentation through Orion Schrodinger (AI Generation Specialist):

**Experiment Design:**
- Defines optimization objective (what you're trying to achieve)
- Identifies variables to test (keywords, structure, parameters)
- Designs systematic experimental approach (A/B, systematic variation, factorial, iterative)
- Creates controlled test conditions

**Experimental Execution:**
- Tests multiple prompt variations systematically
- Maintains consistent parameters for fair comparison
- Documents each variation comprehensively
- Tracks generation time and cost

**Comparative Analysis:**
- Evaluates each variation across multiple quality dimensions
- Ranks variations by performance
- Identifies best and worst performers
- Discovers patterns and insights

**Optimization Insights:**
- Extracts winning keywords and techniques
- Documents failed approaches (what to avoid)
- Identifies tool-specific behaviors and quirks
- Develops optimization principles

**Production Validation:**
- Tests optimized prompt in realistic production context
- Verifies consistency and reliability
- Confirms production-readiness

**Knowledge Building:**
- Updates prompt library with proven templates
- Documents findings for future reference
- Builds institutional prompt engineering knowledge

## How to Invoke

**Via IDE Command:** Search for "prompt-optimization-lab" in command palette

**Via Slash Command:** `/vpc:prompt-optimization-lab`

**Via Agent Menu:** Available through Orion Schrodinger (AI Generation Specialist) agent menu

## Inputs

**Required:**
- Experiment name (what you're testing)
- AI tool (Midjourney, DALL-E, Runway, etc.)
- Optimization objective (what success looks like)

**Recommended:**
- Shot technical specs or asset specs for context (optional)
- Baseline prompt (starting point for optimization)
- Specific quality targets or problems to solve

**User Provides:**
- AI tool access for testing
- Execution of prompt variations
- Feedback and observations on results

## Outputs

Experiment log saved to:
`{output_folder}/prompt-experiments/experiment-{experiment_name}-{date}.md`

Contains:
- Experiment overview and objectives
- Experimental design (variables, method, variations)
- Complete documentation of all prompt variations tested
- Comparative analysis with quality scores and rankings
- Optimization insights (winning techniques, failed approaches, patterns)
- Production-ready optimized prompt template
- Validation testing results
- Prompt library entry
- Next steps and recommendations

Additionally creates organized file structure:
`prompt-experiments/{experiment_name}-{date}/` with all generated outputs and documentation.

## Experimental Design Methods

### A/B Testing
- Create two prompt versions differing by one variable
- Generate with each, compare directly
- Identify which performs better
- Best for: Testing specific hypothesis (does X improve results?)

### Systematic Variation
- Create 3-5 variations of one element
- Example: Test 5 different lighting keywords with same base prompt
- Rank results by quality/objective
- Best for: Exploring range of options (which lighting keyword works best?)

### Factorial Design
- Test multiple variables in combination
- Example: 3 camera angles × 3 lighting setups = 9 prompts
- Reveals interactions between variables
- Best for: Understanding combined effects (how do angle AND lighting interact?)

### Iterative Refinement
- Start with baseline, make single improvement, test
- Keep improvement or revert, repeat with next element
- Progressive optimization
- Best for: Refining existing prompt toward better results

## Variables to Test

### Prompt Structure:
- Prompt length (short vs long vs very detailed)
- Keyword order (subject first vs camera first vs mood first)
- Natural language vs technical keywords
- Specificity level (vague vs precise)

### Content Keywords:
- Camera angles (eye-level, high, low, dutch, overhead, etc.)
- Camera movement (static, pan, tilt, dolly, crane, orbit, etc.)
- Lighting (soft, hard, golden hour, rim light, dramatic, etc.)
- Mood/atmosphere (tense, peaceful, energetic, melancholic, etc.)
- Style modifiers (cinematic, photorealistic, artistic, painterly, etc.)
- Quality modifiers (4K, highly detailed, sharp focus, etc.)

### Technical Parameters:
- Negative prompts (with vs without, which elements)
- Guidance scale, steps, strength
- Seed control (fixed vs random)
- Reference image use

### Tool-Specific:
- **Midjourney:** --s, --c, --ar, --v, style/character references
- **DALL-E:** Natural language detail level
- **Stable Diffusion:** Emphasis weighting, negative prompts
- **Runway/Video:** Motion keywords, camera control, duration

## Quality Assessment Framework

Each variation evaluated across:

**Technical Quality (1-10):**
- Resolution and clarity
- Artifacts or glitches
- Overall technical execution

**Objective Achievement (1-10):**
- How well does it meet optimization goal?
- Does it solve the problem being tested?
- Improvement over baseline?

**Prompt Adherence (1-10):**
- Did AI follow prompt accurately?
- All specified elements present?
- Unwanted elements absent?

**Artistic Quality (1-10):**
- Composition and framing
- Lighting and mood
- Visual appeal and style

**Consistency (1-10, if applicable):**
- Generate same prompt multiple times
- Evaluate variation in output
- Higher consistency = better for production

## Optimization vs Production

**Optimization Lab:**
- Focus: Learning and experimentation
- Budget: Small, controlled tests
- Time: Exploratory, no rush
- Output: Knowledge and optimized prompts
- Risk: Low (just testing)

**Production Generation:**
- Focus: Creating final deliverables
- Budget: Larger, committed resources
- Time: Efficient, achieving goals
- Output: Production-ready assets/shots
- Risk: Higher (must meet quality standards)

**Key Insight:** Invest time in optimization to save significant time and cost in production. One hour optimizing can save 5-10 hours of production iteration.

## Prompt Library Building

Every successful experiment adds to your prompt library:

**Library Entry Includes:**
- Template name and description
- AI tool compatibility
- Use case (what it's for)
- Expected quality level (1-10)
- Expected consistency (high/medium/low)
- Optimized prompt template with placeholders
- Recommended parameters
- Special notes, limitations, tips

**Library Benefits:**
- Reusable prompt templates for common needs
- Proven techniques that work
- Tool-specific knowledge accumulated
- Faster production setup
- More consistent results
- Team knowledge sharing

## Experimental Rigor

Good experiments are:
- **Systematic:** Not random trial-and-error
- **Controlled:** Fair comparison (same parameters except what's being tested)
- **Documented:** Reproducible from documentation
- **Focused:** Test one variable at a time (or factorial design)
- **Sufficient:** Enough variations to draw conclusions
- **Validated:** Tested in production context

Poor experiments are:
- Random changes without tracking
- Inconsistent parameters across tests
- Vague documentation ("tried some things")
- Too many variables changed simultaneously
- Insufficient sample size
- Not validated in real use

Orion guides rigorous experimental design.

## Integration with Other Workflows

**Before Prompt Optimization Lab:**
- **Shot Technical Specs** - Understand target visual requirements
- **Asset Specification** - Know what assets should look like

**During Prompt Optimization Lab:**
- **This Workflow** - Systematic experimentation and optimization

**After Prompt Optimization Lab:**
- **AI Generation Session** - Use optimized prompts for production
- **Production Schedule** - Efficiency gains from optimization
- **Visual Continuity Check** - Better consistency from optimized prompts

## Common Optimization Objectives

### Improve Specification Adherence:
- Goal: AI follows technical specs more accurately
- Test: Keyword specificity, prompt structure, negative prompts
- Success: Higher match rate to specifications

### Increase Consistency:
- Goal: More reliable, repeatable results
- Test: Seed control, prompt variations, parameter stability
- Success: Similar outputs from same prompt

### Enhance Artistic Quality:
- Goal: Better composition, lighting, mood
- Test: Style modifiers, quality keywords, artistic references
- Success: Higher artistic quality scores

### Reduce Artifacts:
- Goal: Fewer glitches, distortions, unwanted elements
- Test: Negative prompts, quality settings, tool selection
- Success: Clean, artifact-free generations

### Optimize Efficiency:
- Goal: Shorter prompts, fewer iterations, lower cost
- Test: Prompt length, keyword economy, parameter optimization
- Success: Same quality with less time/cost

### Explore Tool Capabilities:
- Goal: Understand what AI tool can do
- Test: Edge cases, advanced features, experimental techniques
- Success: Expanded knowledge of tool capabilities

## Best Practices

**Design Experiments Well:**
- Start with clear objective
- Test one variable at a time (or use factorial design)
- Include enough variations (minimum 2-3, ideally 5+)
- Maintain fair comparison (consistent parameters)

**Document Thoroughly:**
- Save exact prompts (copy-paste, not paraphrase)
- Record all parameters
- Capture generation settings (screenshots)
- Organize files systematically

**Analyze Rigorously:**
- Use consistent evaluation criteria
- Compare variations objectively
- Look for patterns, not just best result
- Validate findings in production context

**Build Knowledge:**
- Update prompt library with winners
- Document failures (learning from what doesn't work)
- Generalize insights into principles
- Share findings with team

**Iterate Intelligently:**
- Start simple, add complexity if needed
- Don't over-optimize (diminishing returns)
- Know when to stop experimenting
- Balance perfection with practical production needs

## Agents Involved

- **Orion Schrodinger** (AI Generation Specialist) - Experimental design, prompt engineering, quality assessment, insight extraction

## Production Strategy

### Recommended Approach:

**Before Major Production:**
1. Run optimization experiments for key techniques
2. Build library of proven prompts
3. Validate optimizations in production context
4. Document learnings for team

**During Production:**
1. Use optimized prompts from library
2. Adapt templates to specific needs
3. Note any new insights or issues
4. Run additional optimizations if needed

**Continuous Improvement:**
1. Regular optimization sessions
2. Test new tools and features
3. Share learnings across team
4. Refine prompt library based on production feedback

### Benefits:

- ✅ Systematic approach to prompt improvement
- ✅ Reduced trial-and-error in production
- ✅ Better understanding of AI tool behavior
- ✅ Reusable prompt templates for efficiency
- ✅ More consistent and reliable results
- ✅ Cost and time savings in production
- ✅ Institutional knowledge building

## Notes

- Optimization experiments use small budgets (credits/time) to save large budgets in production
- Failed experiments are valuable (learning what doesn't work)
- Different AI tools behave differently (tool-specific optimization needed)
- Prompt engineering is both art and science (systematic testing reveals what works)
- Optimization is continuous (tools evolve, techniques improve)
- Share optimized prompts with team for collective efficiency
- Balance optimization time with production deadlines (don't over-optimize)
- This workflow builds a valuable prompt library over time
- Virtual production allows unlimited experimentation (no physical constraints)

---

_Part of the VPC Creative Production Studio module_
