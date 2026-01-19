---
name: Sensory Grounding
description: Ensure every scene has balanced sensory input across all five senses, not just visual description.
---

# Sensory Grounding Skill

Ensure every scene has balanced sensory input across all five senses, not just visual description.

## Usage
```
/project:skills:sensory-grounding {scene_draft}
```

## Process

### Inputs
- **Required**: `scene_draft`
- **Optional**: `pov_character`, `setting_notes`

### Steps
1. Scan scene for sensory distribution (visual, auditory, tactile, olfactory, kinesthetic/proprioceptive)
2. Flag paragraphs with only visual details
3. Identify 3-5 opportunities to add non-visual sensory anchors
4. Verify sensory details match POV character's awareness and situation
5. Ensure sensory details serve character/conflict, not just decoration

## Output Format
```markdown
## Sensory Audit
- Visual: [count] instances
- Auditory: [count] instances
- Tactile: [count] instances
- Olfactory: [count] instances
- Kinesthetic: [count] instances

## Balance Assessment
- [assessment of distribution]

## Recommended Additions
- [specific line numbers and suggested sensory details]
```

## Quality Checks
- No paragraph has only visual description (unless intentional POV limitation)
- At least 3 non-visual sensory details per scene
- Sensory details are specific, not generic (e.g., "mint and medical gel" not "pleasant smell")
- Sensory input matches POV character's focus and emotional state

## Integration with Pipelines

### Used In:
- **Chapter Pipeline**: Stage 2 (Outlining/Drafting) - Ensure balanced sensory input
- **Scene Pipeline**: Stage 2 (Outlining/Drafting) - Audit sensory balance after draft

### Consumes:
- Scene draft (from `scene-draft`)
- POV character profile (optional)
- Setting notes (optional)

### Produces:
- Sensory audit report
- Recommended sensory additions

## Notes

- This skill overlaps ~70% with `scene-draft`'s built-in sensory checks
- Use as a specialized deep-dive audit when sensory grounding is weak
- Can be skipped if `scene-draft` already achieved good sensory balance
