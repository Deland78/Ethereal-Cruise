# Story Pipeline

Orchestrate story-level planning and foundation setup before writing begins.

## Usage
```
/project:pipeline:story {story-bible-path}
```

## Arguments
- `story-bible-path`: Path to story bible file (e.g., `bible/story-bible.md`)
- `--start-stage=N`: Optional, start from stage N (1-4)
- `--stop-stage=N`: Optional, stop after stage N (1-4)

## Process

### Stage 1: Planning
**Purpose**: Establish story promise and narrative arc

**Skills**:
1. Load skill: `.claude/skills/story-promise/SKILL.md`
   - Define controlling idea, thematic question, story stakes
2. Load skill: `.claude/skills/story-arc/SKILL.md`
   - Plan overall narrative arc with value progression across all scenes

**Output**:
- Story bible with promise, arc structure, and multi-scene roadmap
- Setup/payoff map
- Scene-by-scene targets

**User Options**:
- Manual: Write story bible by hand, skip this stage
- AI-Assisted: Run skills, review output, edit as needed

**PAUSE**: User reviews story-level plan

---

### Stage 2: Outlining/Drafting
**Purpose**: Create structural documents for tracking

**Skills**:
1. Load skill: `.claude/skills/relationship-tracker/SKILL.md`
   - Initialize character relationship matrix template
2. Load skill: `.claude/skills/world-rule-consistency/SKILL.md`
   - Document world rules, technology, social systems

**Output**:
- `bible/relationship-matrix.md` (empty template)
- `bible/world-rules.md` (documented from story bible)

**User Options**:
- Manual: Create templates manually
- AI-Assisted: Generate templates from story bible

**PAUSE**: User reviews structural documents

---

### Stage 3: Review & QC
**Purpose**: Manual review of story foundation

**No automated skills - manual review**

**User Actions**:
- Verify story promise is clear and compelling
- Confirm value progression makes sense across all scenes
- Check that setup/payoff map is complete (no orphaned plants)
- Ensure thematic focus is distinct for each scene

**PAUSE**: User approves story-level foundation

---

### Stage 4: Rewrite
**Purpose**: Refine story foundation based on feedback

**Iterative - return to Stage 1 if needed**

**User Actions**:
- Refine story promise based on feedback
- Adjust arc structure if needed
- Update scene-by-scene targets

**PAUSE**: User finalizes story foundation

---

## State Management

Pipeline tracks progress in:
```
{project-root}/.pipeline-state/story-state.json
```

**State fields**:
```json
{
  "current_stage": 1,
  "completed_skills": ["story-promise", "story-arc"],
  "user_approved": false,
  "last_updated": "2026-01-18T17:00:00Z"
}
```

If interrupted, rerunning the command will resume from the last incomplete stage.

---

## When to Run

- **Once** at the beginning of the story
- Before running Act Pipeline
- When starting a new story or major revision

---

## Next Steps

After completing Story Pipeline:
1. Run **Act Pipeline** for each act (1, 2a, 2b, 3)
2. Run **Chapter Pipeline** for each chapter
3. Run **Scene Pipeline** for individual scenes
