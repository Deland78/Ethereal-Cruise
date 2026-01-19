# Act Pipeline

Orchestrate act-level planning and scene card generation for a single act.

## Usage
```
/project:pipeline:act {act-number} {story-bible-path}
```

## Arguments
- `act-number`: Act number (1, 2a, 2b, or 3)
- `story-bible-path`: Path to story bible file (e.g., `bible/story-bible.md`)
- `--start-stage=N`: Optional, start from stage N (1-4)
- `--stop-stage=N`: Optional, stop after stage N (1-4)

## Act Structure
- **Act 1**: Setup & Inciting Incident (must establish story promise)
- **Act 2a**: Rising Action (First Half)
- **Act 2b**: Rising Action (Second Half)
- **Act 3**: Climax & Resolution

## Process

### Stage 1: Planning
**Purpose**: Structure the act with promise, tension, and emotional roadmap

**Skills**:
1. Load skill: `.claude/skills/chapter-promise/SKILL.md`
   - Define act promise (what this act delivers on story promise)
2. Load skill: `.claude/skills/tension-curve/SKILL.md`
   - Map tension escalation across chapters in this act
3. Load skill: `.claude/skills/emotional-arc/SKILL.md`
   - Plan POV character's emotional journey through the act

**Output**:
- Act-level promise document
- Tension map showing escalation across chapters
- Emotional roadmap for POV character(s)

**User Options**:
- Manual: Outline act structure by hand, skip this stage
- AI-Assisted: Generate act plan from story arc

**PAUSE**: User reviews act plan

---

### Stage 2: Outlining/Drafting
**Purpose**: Generate scene cards for all scenes in this act

**Skills**:
1. Load skill: `.claude/skills/scene-architect/SKILL.md`
   - Generate scene cards with goal, obstacle, turn, cost, exit hook
   - Include Five Commandments for each scene
2. Load skill: `.claude/skills/scene-transition/SKILL.md`
   - Plan transitions between chapters/scenes

**Output**:
- Scene cards for all scenes in this act (saved to `chapters/act-{N}-scenes.md`)
- Transition notes between scenes

**User Options**:
- Manual: Write scene cards by hand
- AI-Assisted: Generate from act promise + tension curve

**PAUSE**: User reviews scene cards

---

### Stage 3: Review & QC
**Purpose**: Verify pacing and continuity across the act

**Skills**:
1. Load skill: `.claude/skills/pacing-rhythm/SKILL.md`
   - Verify escalation timing across act
   - Check that complications accelerate, not plateau
2. Load skill: `.claude/skills/continuity-callback/SKILL.md`
   - Check setup/payoff alignment within act
   - Verify no orphaned plants

**Output**:
- Pacing analysis report
- Continuity report with flagged issues

**User Options**:
- Manual: Review scene cards for pacing
- AI-Assisted: Run analysis skills, review feedback

**PAUSE**: User reviews QC feedback

---

### Stage 4: Rewrite
**Purpose**: Adjust scene cards based on QC feedback

**Iterative - return to Stage 1 or 2 as needed**

**User Actions**:
- Adjust scene cards based on pacing feedback
- Rebalance tension escalation if needed
- Fix continuity issues flagged in Stage 3

**PAUSE**: User finalizes act structure

---

## State Management

Pipeline tracks progress in:
```
{project-root}/.pipeline-state/act-{N}-state.json
```

**State fields**:
```json
{
  "act_number": "2a",
  "current_stage": 1,
  "completed_skills": ["chapter-promise", "tension-curve", "emotional-arc"],
  "user_approved": false,
  "last_updated": "2026-01-18T17:00:00Z"
}
```

If interrupted, rerunning the command will resume from the last incomplete stage.

---

## When to Run

- **Once per act** (4 times total: Act 1, 2a, 2b, 3)
- After completing Story Pipeline
- Before running Chapter Pipeline for chapters in this act

---

## Next Steps

After completing Act Pipeline:
1. Run **Chapter Pipeline** for each chapter in this act
2. Run **Scene Pipeline** for individual scenes (can be done as part of Chapter Pipeline)
