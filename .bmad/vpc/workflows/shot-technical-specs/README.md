# Shot Technical Specs Workflow

## Purpose

Transform creative shot descriptions into detailed technical specifications with camera angles, lighting setup, and audio requirements for AI-assisted virtual production.

## When to Use

Use this workflow after you have:
- Completed a scene breakdown with shot list, OR
- Have a manual shot list ready for technical planning

Use this workflow before:
- AI Generation Session (need technical specs to generate)
- Prompt Optimization Lab (specs inform prompt testing)

## What It Does

Takes each shot and adds comprehensive technical specifications:

**Cinematography (Casey Dumont):**
- Camera angles (standard, specialized, AI-specific/impossible)
- Shot sizes (EWS to ECU)
- Camera movements (traditional, dynamic, impossible)
- Framing and composition

**Lighting & Atmosphere (Avery Lumen):**
- Lighting setup (key, fill, rim, practicals)
- Lighting patterns (high key, low key, chiaroscuro, etc.)
- Color palette (temperature, saturation, schemes)
- Atmospheric elements (fog, god rays, particles)

**Audio Design (Sage Harmonic):**
- Ambient environment sounds
- Dialogue/voice specifications
- Music/score direction
- Sound effects (action, emphasis, environmental, designed)

## How to Invoke

**Via IDE Command:** Search for "shot-technical-specs" in command palette

**Via Slash Command:** `/vpc:shot-technical-specs`

**Via Agent Menu:** Available through Casey, Avery, or Sage agent menus

## Inputs

- Scene breakdown document (optional - can load from previous workflow)
- OR manual shot list
- Project format (narrative, music video, documentary, ad, other)

## Outputs

Technical specification document saved to:
`{output_folder}/shot-specs/scene-{scene_number}-technical-specs-{date}.md`

Contains complete technical blueprint for every shot ready for AI generation.

## Universal Format Support

This workflow adapts to ANY visual media format:
- **Narrative (Film/Series/Shorts):** Scene-based storytelling with character arcs
- **Music Video:** Visual sequences synced to music beats and rhythm
- **Documentary:** Information delivery segments with clarity focus
- **Advertisement:** Product-focused moments with emotional hooks and CTAs
- **Other:** Customizes to your specific format needs

The workflow asks for format and adapts terminology, examples, and guidance accordingly.

## AI-Specific Features

Includes comprehensive camera and movement options that are:
- **Impossible in real production** (inside raindrop POV, particle swarm movement)
- **Too expensive in real production** (infinite orbital shots, drone pass-throughs)
- **Physically dangerous** (through fire, inside explosions)

Virtual production enables shots traditional filmmaking can't achieve!

## Next Steps After Completion

1. **AI Generation Session** - Use these specs to generate the actual shots
2. **Asset Specification** - Detail character/prop/location visual specs for consistency
3. **Prompt Optimization Lab** - Test and refine prompts before full production
4. **Production Schedule Builder** - Plan timeline across multiple scenes

## Agents Involved

- **Casey Dumont** (Cinematography Advisor) - Camera and framing technical direction
- **Avery Lumen** (Visual Atmosphere Designer) - Lighting and color specifications
- **Sage Harmonic** (Sound Designer) - Audio landscape and sound design

## Notes

- Comprehensive camera/movement/lighting options included
- All specs serve creative vision (not just technical for technical's sake)
- Each specification includes "WHY" reasoning for creative intent
- Complexity ratings help estimate AI generation difficulty
- Format-aware guidance throughout the process

---

_Part of the VPC Creative Production Studio module_
