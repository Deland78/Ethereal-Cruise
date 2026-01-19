---
name: World Rule Consistency
description: Verify all technology, class systems, and world mechanics are used consistently with established story bible rules.
---

# World Rule Consistency Skill

Verify all technology, class systems, and world mechanics are used consistently with established story bible rules.

## Usage
```
/project:skills:world-rule-consistency {scene_draft} {story_bible}
```

## Process

### Inputs
- **Required**: `scene_draft`, `story_bible`
- **Optional**: `world_building_notes`

### Steps
1. Extract world rules from story bible (technology, social systems, physics, economics)
2. Scan scene for rule violations or inconsistencies
3. Flag unexplained technology or mechanics
4. Verify POV character's knowledge of world matches their background
5. Check for anachronisms or world-breaking details

## Output Format
```markdown
## World Rule Verification
- Technology rules: [list with ✓ or ⚠]
- Social/class rules: [list with ✓ or ⚠]
- Physical world rules: [list with ✓ or ⚠]
- Economic rules: [list with ✓ or ⚠]

## Flagged Issues
- [specific line numbers and rule violations]
```

## Quality Checks
- No technology appears without explanation or precedent
- Class markers are consistent with established hierarchy
- POV character doesn't know things they shouldn't know about the world
- World mechanics (if any) are applied consistently

## Integration with Pipelines

### Used In:
- **Story Pipeline**: Stage 2 (Outlining/Drafting) - Document world rules
- **Chapter Pipeline**: Stage 3 (Review & QC) - Validate world mechanics
- **Scene Pipeline**: Stage 3 (Review & QC) - Check for rule violations

### Consumes:
- Scene draft (from `scene-draft`)
- Story bible with world rules
- World building notes (optional)

### Produces:
- World rule verification report
- Flagged inconsistencies

## Notes

- This skill overlaps ~50% with `continuity-callback` (which checks timeline/character knowledge)
- `world-rule-consistency` focuses on world mechanics, technology, and social systems
- `continuity-callback` focuses on character knowledge states and timeline
