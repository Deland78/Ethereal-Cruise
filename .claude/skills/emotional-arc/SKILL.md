---
name: Emotional Arc
description: Map the POV character's emotional journey through the scene to ensure visceral reader connection.
---

# Emotional Arc Skill

Map the POV character's emotional journey through the scene to ensure visceral reader connection.

## Usage
```
/project:skills:emotional-arc {scene_card} {character_profile}
```

## Process

### Inputs
- **Required**: `scene_card`, `character_profile`
- **Optional**: `prior_scene_emotional_state`

### Steps
1. Define opening emotion (what does character feel at scene start?)
2. Map emotional shifts at each major beat
3. Verify emotions are shown through body/action, not told through labels
4. Ensure emotional arc supports and deepens the value shift
5. Identify the emotional climax (may differ from plot climax)

## Output Format
```markdown
## Emotional Arc - [Character Name]
- Opening emotion: [emotion + physical manifestation]
- Beat-by-beat emotional shifts
- Emotional climax: [where and what]
- Exit emotion: [emotion + physical manifestation]

## Arc Type
- [e.g., Erosion, Escalation, Reversal, Spiral]

## Alignment Check
- Does emotional arc support value shift? [yes/no + explanation]
```

## Quality Checks
- Every emotion is shown through body language, action, or dialogue (not labeled)
- Emotional shifts are motivated by beats, not arbitrary
- Emotional arc has clear beginning, middle, end
- Exit emotion propels into next scene

## Integration with Pipelines

### Used In:
- **Act Pipeline**: Stage 1 (Planning) - Plan emotional journey across act
- **Chapter Pipeline**: Stage 1 (Planning) - Map emotional beats for chapter
- **Scene Pipeline**: Stage 1 (Planning) - Detail emotional progression for scene

### Consumes:
- Scene card (from `scene-architect`)
- Character profile (from story bible)
- Prior scene emotional state (from previous `emotional-arc` output)

### Produces:
- Emotional roadmap for drafting
- Exit emotion for next scene's opening
