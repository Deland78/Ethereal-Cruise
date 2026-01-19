---
name: Scene Transition
description: Verify smooth handoff from previous scene and setup for next scene to ensure seamless reader experience.
---

# Scene Transition Skill

Verify smooth handoff from previous scene and setup for next scene to ensure seamless reader experience.

## Usage
```
/project:skills:scene-transition {current_scene} {prior_scene_summary} {next_scene_target}
```

## Process

### Inputs
- **Required**: `current_scene`
- **Optional**: `prior_scene_summary`, `next_scene_target`

### Steps
1. Check opening references previous scene's exit state (time, location, emotion)
2. Verify time/location shift is clear (if applicable)
3. Ensure POV character's knowledge and emotional state carry forward
4. Confirm exit hook propels into next scene
5. Identify any jarring jumps or missing connective tissue

## Output Format
```markdown
## Scene Transition Analysis

### From Previous Scene
- [assessment of opening continuity]

### To Next Scene
- [assessment of exit propulsion]

## Recommended Adjustments
- [specific suggestions for smoother transitions]
```

## Quality Checks
- Opening acknowledges previous scene's exit state (or explains time jump)
- Time/location shifts are clear within first 2-3 paragraphs
- POV character's emotional state is consistent or shift is explained
- Exit hook creates specific question/tension for next scene

## Integration with Pipelines

### Used In:
- **Act Pipeline**: Stage 2 (Outlining/Drafting) - Plan transitions between chapters
- **Chapter Pipeline**: Stage 3 (Review & QC) - Verify scene-to-scene handoffs

### Consumes:
- Current scene draft
- Prior scene summary (exit state)
- Next scene target (opening state)

### Produces:
- Transition analysis report
- Recommended adjustments for smoother handoffs
