# Visual Continuity Check Workflow

## Purpose

Verify visual consistency and continuity across generated shots, scenes, and assets with detailed analysis and correction recommendations. Identifies inconsistencies in character appearance, locations, lighting, color, props, and details before they become problems in the final project.

## When to Use

Use this workflow when you have:
- Generated multiple shots for a scene and need to verify consistency
- Created asset variations and need to confirm core identity is maintained
- Completed a batch generation and want to check visual continuity
- Finished a full sequence/act and need cross-scene consistency review
- Character appearing in multiple shots/scenes requiring appearance consistency
- Location appearing in multiple shots/scenes requiring environmental consistency

Use this workflow after:
- AI Generation Session (after generating multiple related shots/assets)
- Batch generation of scenes or sequences
- Before final assembly or editing
- Before marking content as complete

## What It Does

Systematic continuity review through Taylor Marsh (Asset Consistency Advisor) and Avery Lumen (Visual Atmosphere Designer):

**Content Inventory:**
- Organizes all generated content for systematic review
- Identifies key continuity elements to track
- Establishes review order and comparison strategy

**Character Consistency Analysis:**
- Analyzes facial features, hair, skin tone, body proportions
- Checks clothing, accessories, and character-held props
- Tracks visual style and rendering consistency
- Identifies intentional vs unintentional changes
- Scores character consistency (1-10)

**Environment & Location Consistency:**
- Analyzes architecture, structure, and spatial relationships
- Checks atmospheric conditions and lighting
- Verifies props and set dressing consistency
- Tracks object state and placement
- Scores location consistency (1-10)

**Lighting, Color & Visual Style:**
- Analyzes lighting direction, quality, and temperature
- Checks color grading and palette consistency
- Verifies mood and atmosphere alignment
- Confirms visual style uniformity
- Scores visual atmosphere consistency (1-10)

**Props, Objects & Details:**
- Tracks all significant props and objects
- Verifies spatial and state continuity
- Checks screen direction and geography
- Analyzes small details and background elements
- Scores props and detail consistency (1-10)

**Overall Assessment:**
- Calculates weighted overall continuity score
- Classifies issues by severity (critical, moderate, minor, acceptable)
- Creates prioritized fix list
- Estimates fix effort and resources

**Fix Recommendations:**
- Regeneration strategies with optimized prompts (Orion)
- Post-processing fixes (Avery, Taylor)
- Shot replacement recommendations
- Action plan with timeline and resource allocation

## How to Invoke

**Via IDE Command:** Search for "visual-continuity-check" in command palette

**Via Slash Command:** `/vpc:visual-continuity-check`

**Via Agent Menu:** Available through Taylor Marsh (Asset Consistency) or Avery Lumen (Visual Atmosphere) agent menus

## Inputs

**Required:**
- Review scope (scene, multi-scene, asset, sequence, character, location)
- Generated content location (files/folders to review)
- Continuity priorities (what's most critical)

**Recommended (loads automatically if available):**
- Generation session logs from `{output_folder}/generation-sessions/*.md`
- Asset specifications from `{output_folder}/asset-specs/*.md`
- Scene breakdowns from `{output_folder}/scene-breakdowns/*.md`

**User Provides:**
- Access to generated content files for review
- Feedback on what's most critical to check
- Decision on fix priorities

## Outputs

Continuity review report saved to:
`{output_folder}/continuity-reviews/continuity-review-{review_scope}-{date}.md`

Contains:
- Review scope and content inventory
- Character consistency analysis with scores and issues
- Environment and location consistency analysis
- Lighting, color, and visual style continuity assessment
- Props, objects, and detail continuity tracking
- Overall continuity score (weighted by category)
- Issues classified by severity (critical, moderate, minor, acceptable)
- Prioritized fix list with recommendations
- Fix effort estimation and action plan
- Next steps and specialist recommendations

## Review Scopes

### Single Scene
- Multiple shots in sequence
- Shot transitions and connections
- Scene flow and continuity
- Character, location, lighting consistency within scene

### Multiple Scenes
- Cross-scene consistency verification
- Same characters across scenes
- Same locations across scenes
- Narrative connections maintained

### Asset Variations
- Character expressions, poses, angles
- Prop variations
- Location different views
- Core identity maintained across variations

### Full Sequence/Act
- All scenes and shots in larger narrative unit
- Character arcs visually consistent
- Location consistency throughout
- Time progression logical
- Visual style unified

### Character Continuity
- All character appearances across entire project
- Character visual state progression
- Intentional changes documented
- Core identity maintained

### Location/Environment Continuity
- All appearances of location
- Environmental details consistent
- Camera angles documented
- Location features maintained

## Continuity Elements Checked

### Character Consistency:
- Facial features (eyes, nose, mouth, face shape, proportions)
- Hair (color, style, length, texture)
- Skin tone and texture
- Body proportions and build
- Age appearance
- Clothing and outfit
- Accessories (jewelry, glasses, hats, etc.)
- Character-held props
- Visual style (art direction, rendering quality)

### Location Consistency:
- Architecture and structure
- Room layout and spatial relationships
- Furniture and fixed objects
- Structural details and textures
- Scale and proportions
- Time of day (if applicable)
- Lighting and atmosphere
- Weather and sky
- Props and set dressing
- Object placement and state

### Lighting & Color:
- Lighting direction and shadow alignment
- Lighting quality (hard vs soft)
- Lighting temperature (warm vs cool)
- Lighting intensity and exposure
- Practical lights consistency
- Time of day tracking
- Color palette and temperature
- Saturation and contrast
- Color grading style
- Mood and atmosphere

### Props & Details:
- Recurring props tracking
- Props visual appearance
- Props condition and state
- Props spatial positioning
- Object state continuity (full/empty, open/closed)
- Screen direction and geography
- Text and signs consistency
- Decorative elements
- Background details
- Reflections and mirrors

## Severity Classification

### Critical (Must Fix):
- Obvious character appearance changes
- Impossible lighting or spatial breaks
- Story-critical prop inconsistencies
- Jarring visual style breaks
- Anything audience will immediately notice

### Moderate (Should Fix):
- Subtle character inconsistencies
- Minor lighting or color shifts
- Non-critical prop inconsistencies
- Detail changes in background

### Minor (Nice to Fix):
- Very subtle detail inconsistencies
- Minor background element changes
- Slight color grading variations
- Issues only noticeable on close inspection

### Acceptable (No Fix Needed):
- Intentional changes documented in scene breakdown
- Variations within acceptable range
- Natural environmental variations (clouds, leaves, etc.)
- Creative choices that serve story

## Overall Continuity Score

Weighted average across categories:
- **Character Consistency:** 30% (most noticeable to audience)
- **Location Consistency:** 20%
- **Lighting/Color/Style:** 25% (critical for professional look)
- **Props and Details:** 15%
- **Overall Polish:** 10%

**Total Score:** 1-10

- **9-10:** Excellent continuity, production-ready
- **7-8:** Good continuity, minor fixes recommended
- **5-6:** Moderate issues, several fixes needed
- **3-4:** Significant issues, substantial fixes required
- **1-2:** Major continuity problems, extensive rework needed

## Fix Recommendations

### Regeneration Fixes (Orion):
- Issues requiring AI re-generation
- Optimized prompts to fix specific issues
- Seed control and reference image strategies
- Consistency techniques
- Estimated effort and cost

### Post-Processing Fixes (Avery/Taylor):
- Color grading adjustments
- Compositing or masking solutions
- Image/video editing fixes
- Practical post-production approaches
- Required tools and skill level

### Shot Replacement:
- Use alternative take/variation from same session
- Identify which generation could replace problematic shot

### Acceptable with Note:
- Issue is acceptable with context
- Document why it's acceptable
- Note in final quality review

## Integration with Other Workflows

**Before Visual Continuity Check:**
- **AI Generation Session** - Generate shots/assets/scenes
- **Scene Breakdown** - Understand intended continuity
- **Asset Specification** - Know consistency requirements

**During Visual Continuity Check:**
- **This Workflow** - Comprehensive continuity review

**After Visual Continuity Check:**
- **AI Generation Session** - Regenerate shots with optimized prompts
- **Prompt Optimization Lab** - Test consistency techniques before regenerating
- **Final Quality Review** - Project-level comprehensive QC after fixes
- **Production Schedule** - Update with fix timeline

## Best Practices

**Review Systematically:**
- Don't skip categories or rush through
- Use side-by-side comparison
- Check in sequence order for scenes
- Take breaks to maintain fresh eye

**Be Specific:**
- Document exact issues ("eye color changes from brown to blue")
- Include shot/scene references
- Avoid vague assessments ("looks different")
- Provide actionable descriptions

**Classify Accurately:**
- Separate critical from minor issues
- Don't over-dramatize subtle problems
- Don't under-prioritize obvious breaks
- Consider audience perception

**Fix Pragmatically:**
- Prioritize critical issues
- Batch similar fixes for efficiency
- Know when "good enough" is acceptable
- Balance perfectionism with deadlines

**Learn and Improve:**
- Document what caused issues
- Note successful consistency techniques
- Improve asset/shot specifications based on findings
- Apply learnings to future generation sessions

## Agents Involved

- **Taylor Marsh** (Asset Consistency Advisor) - Character, location, props, and detail consistency analysis
- **Avery Lumen** (Visual Atmosphere Designer) - Lighting, color, mood, and visual style consistency
- **Orion Schrodinger** (AI Generation Specialist) - Regeneration recommendations and optimized prompts for fixes

## Production Strategy

### Recommended Approach:

**After Generation Sessions:**
1. Run continuity check on batch/scene/sequence
2. Identify and prioritize issues
3. Fix critical issues immediately
4. Schedule moderate issues
5. Decide on minor issues (fix vs acceptable)

**Before Final Assembly:**
1. Final comprehensive continuity review
2. Verify all fixes were successful
3. Ensure overall consistency across project
4. Document any remaining acceptable variations

**Continuous Improvement:**
1. Track common consistency issues
2. Improve asset specifications
3. Refine generation prompts for better consistency
4. Build library of consistency techniques

### Benefits:

- ✅ Professional visual consistency
- ✅ Early issue detection (before assembly)
- ✅ Systematic and comprehensive review
- ✅ Clear fix prioritization
- ✅ Resource allocation and effort estimation
- ✅ Actionable recommendations with expert guidance
- ✅ Continuous improvement of generation quality

## Notes

- Continuity errors are easier to fix early (before assembly/editing)
- Audience notices character inconsistencies most
- Lighting and color consistency creates professional look
- Virtual production allows re-generation (unlike physical production)
- Small detail inconsistencies may be acceptable (diminishing returns)
- Document intentional changes to separate from errors
- Use seed control and reference images for better consistency in future generations
- This workflow improves future generation quality through learning

---

_Part of the VPC Creative Production Studio module_
