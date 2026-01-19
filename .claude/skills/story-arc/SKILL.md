---
name: Story Arc
description: Plan the narrative arc across multiple scenes (3-10) to ensure escalation, setup/payoff, and thematic coherence.
---

# Story Arc Skill

Plan the narrative arc across multiple scenes (3-10) to ensure escalation, setup/payoff, and thematic coherence.

## Usage
```
/project:skills:story-arc {story_bible} {scene_count}
```

## Process

### Inputs
- **Required**: `story_bible`
- **Optional**: `scene_count` (default: auto-detect from story bible), `target_word_count`

### Steps
1. Extract story promise, controlling idea, and thematic question from story bible
2. Define beginning/middle/end states for the entire story arc
3. Map value progression across scenes (each scene should shift one value)
4. Identify setup/payoff beats that span multiple scenes
5. Plan escalation curve (tension should rise across scenes, with strategic releases)
6. Assign thematic focus to each scene (avoid repetition)
7. Define critical transitions between scenes
8. Create scene-by-scene roadmap with targets for other skills

## Output Format

```markdown
## Story Arc - [Story Title]

### Story Promise (from Bible)
- [controlling idea, thematic question, stakes]

### Overall Structure
- Beginning (Scenes 1-X): [what happens]
- Middle (Scenes X-Y): [what happens]
- End (Scenes Y-Z): [what happens]

### Value Progression (Scene-by-Scene)
- Scene 1: [Value A] → [Value B]
- Scene 2: [Value B] → [Value C]
- Scene 3: [Value C] → [Value D]
[etc.]

### Escalation Curve
- Scene 1: Opens [tension], exits [tension]
- Scene 2: Opens [tension], exits [tension]
- Scene 3: Opens [tension], climaxes [tension]
[etc.]

### Setup/Payoff Map
| Setup (Scene) | Element   | Payoff (Scene) | Type                  |
| ------------- | --------- | -------------- | --------------------- |
| 1             | [element] | 3              | [foreshadowing/plant] |
| 2             | [element] | 4              | [callback/payoff]     |

### Thematic Focus (Per Scene)
- Scene 1: [theme/question]
- Scene 2: [theme/question]
- Scene 3: [theme/question]
[etc.]

### Critical Transitions
- **Scene 1 → 2**: [what must be addressed]
- **Scene 2 → 3**: [what must be addressed]
[etc.]

### Scene-by-Scene Targets (for other skills)

#### Scene 1: [Title]
- **Value Shift**: [A] → [B]
- **Opening Emotion**: [emotion]
- **Exit Emotion**: [emotion]
- **Tension Target**: Opens [X], exits [Y]
- **Thematic Question**: [question]
- **Setup to Plant**: [elements for later payoff]
- **Payoff to Deliver**: [none for Scene 1, usually]

#### Scene 2: [Title]
[repeat structure]

[etc.]
```

## Quality Checks
- Value progression is clear and escalates (not circular)
- Each scene has distinct thematic focus (no repetition)
- Setup/payoff map has no orphaned plants (everything pays off)
- Escalation curve rises overall (strategic dips allowed for pacing)
- Critical transitions are specific (not vague)
- Scene targets provide clear guidance for chapter-promise, emotional-arc, tension-curve skills

## Integration with Pipelines

### Used In:
- **Story Pipeline**: Stage 1 (Planning) - Plan overall narrative arc

### Consumes:
- Story bible (from `story-promise`)

### Produces:
- Multi-scene roadmap
- Value progression map
- Setup/payoff map
- Scene-by-scene targets

### Consumed By:
- `chapter-promise` - Uses value shift, thematic question, opening/exit states
- `emotional-arc` - Uses opening/exit emotions, inherits from previous scene
- `tension-curve` - Uses tension targets to ensure escalation across scenes
- `scene-architect` - Uses setup/payoff map to plant/deliver beats
- `continuity-callback` - Uses setup/payoff map to verify plants aren't paid off early
- `scene-transition` - Uses critical transitions to verify scene boundaries

## When to Run

- **Story Pipeline Stage 1**: Before individual scene planning
- When starting a new story or chapter sequence
- When you have a story bible but need to break it into scenes
- When writing 3+ connected scenes

## Notes

- This skill generates a **roadmap**, not prose
- Run this ONCE for the entire story, then use output for each scene
- Update if story structure changes during drafting
- For stories with multiple POVs, create separate arcs per POV thread
