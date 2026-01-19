---
name: Pacing Rhythm
description: Verify scene pacing through word-count-per-beat analysis and escalation timing to ensure optimal reader engagement.
---

# Pacing Rhythm Skill

Verify scene pacing through word-count-per-beat analysis and escalation timing to ensure optimal reader engagement.

## Usage
```
/project:skills:pacing-rhythm {scene_draft} {scene_architecture}
```

## Process

### Inputs
- **Required**: `scene_draft`, `scene_architecture` (beat breakdown)
- **Optional**: `target_scene_length`, `genre_pacing_profile`

### Steps
1. Calculate word count for each beat
2. Identify beats that are too rushed (<50 words) or too slow (>200 words)
3. Verify escalation timing (complications should accelerate, not plateau)
4. Check climax position (should occur in final 20-30% of scene)
5. Analyze paragraph rhythm (vary short/medium/long for dynamic pacing)

## Output Format
```markdown
## Pacing Analysis
- Beat-by-beat word counts with assessment
- Escalation curve (are beats accelerating?)
- Climax position percentage
- Paragraph rhythm analysis

## Recommended Adjustments
- [specific beats to compress or expand]
```

## Quality Checks
- No beat is under 50 words (too rushed) or over 200 words (too slow) unless intentional
- Escalation accelerates (later beats are tighter than earlier beats)
- Climax occurs in final 20-30% of scene
- Paragraph lengths vary (no more than 3 consecutive similar-length paragraphs)

## Integration with Pipelines

### Used In:
- **Act Pipeline**: Stage 3 (Review & QC) - Verify escalation across chapters
- **Chapter Pipeline**: Stage 3 (Review & QC) - Check beat-by-beat word counts

### Consumes:
- Scene draft (from `scene-draft`)
- Scene architecture (from `scene-architect`)

### Produces:
- Pacing analysis report
- Recommended beat adjustments
