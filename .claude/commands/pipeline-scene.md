# Scene Pipeline

Orchestrate scene-level drafting and polishing (most granular level).

## Usage
```
/project:pipeline:scene {scene-id} {chapter-number}
```

## Arguments
- `scene-id`: Scene identifier (e.g., `scene-01`, `scene-02a`)
- `chapter-number`: Chapter this scene belongs to (e.g., 1, 2, 3)
- `--start-stage=N`: Optional, start from stage N (1-4)
- `--stop-stage=N`: Optional, stop after stage N (1-4)

## Process

### Stage 1: Planning
**Purpose**: Create/refine scene card and map beats

**Skills**:
1. Load skill: `.claude/skills/scene-architect/SKILL.md`
   - Create/refine scene card with goal, obstacle, turn, cost, exit hook
   - Include Five Commandments (inciting incident, progressive complication, crisis, climax, resolution)
2. Load skill: `.claude/skills/emotional-arc/SKILL.md`
   - Map emotional beats for this scene
3. Load skill: `.claude/skills/tension-curve/SKILL.md`
   - Plan micro-tension within scene

**Output**:
- Scene card with Five Commandments
- Emotional roadmap for scene
- Tension map for scene beats

**User Options**:
- Manual: Plan scene beats by hand
- AI-Assisted: Generate scene plan from chapter promise

**PAUSE**: User reviews scene plan

---

### Stage 2: Outlining/Drafting
**Purpose**: Draft scene prose

**Skills**:
1. Load skill: `.claude/skills/voice-anchor/SKILL.md`
   - Load POV character voice profile
2. Load skill: `.claude/skills/scene-draft/SKILL.md`
   - Draft scene prose with sensory grounding, conflict, turn, exit hook
   - Verify against world rules and anti-AI checklist
3. Load skill: `.claude/skills/sensory-grounding/SKILL.md`
   - Audit sensory balance (visual, auditory, tactile, olfactory, kinesthetic)

**Output**:
- Scene draft (saved to `chapters/scenes/{scene-id}-draft.md`)
- Sensory audit report

**User Options**:
- Manual: Write scene by hand
- AI-Assisted: Generate draft, review and edit

**PAUSE**: User reviews scene draft

---

### Stage 3: Review & QC
**Purpose**: Run quality checks on scene draft

**Skills**:
1. Load skill: `.claude/skills/character-truth/SKILL.md`
   - Verify character voice, behavior, and knowledge consistency
2. Load skill: `.claude/skills/dialogue-subtext/SKILL.md`
   - Check dialogue quality and subtext
3. Load skill: `.claude/skills/world-rule-consistency/SKILL.md`
   - Validate world mechanics against story bible
4. Load skill: `.claude/skills/micro-tension/SKILL.md`
   - Audit paragraph-level tension (flag flat paragraphs)
5. Load skill: `.claude/skills/continuity-callback/SKILL.md`
   - Check continuity with prior scenes (timeline, knowledge states)

**Output**:
- Character truth report
- Dialogue audit report
- World rule verification report
- Micro-tension audit report
- Continuity report

**User Options**:
- Manual: Self-review scene
- AI-Assisted: Run QC skills, review feedback

**PAUSE**: User reviews QC feedback

---

### Stage 4: Rewrite
**Purpose**: Polish scene and update tracking documents

**Skills**:
1. Load skill: `.claude/skills/line-tightening/SKILL.md`
   - Tighten prose, remove redundancy
2. Load skill: `.claude/skills/ai-filter-humanize/SKILL.md`
   - Remove AI patterns and forbidden vocabulary
3. Load skill: `.claude/skills/final-polish/SKILL.md`
   - Strengthen opening/exit, ensure propulsion
4. Load skill: `.claude/skills/relationship-tracker/SKILL.md`
   - Update relationship matrix with character interactions from this scene

**Output**:
- Polished scene (saved to `chapters/scenes/{scene-id}-final.md`)
- Updated relationship matrix

**User Options**:
- Manual: Apply edits by hand
- AI-Assisted: Run polish skills, review changes

**PAUSE**: User approves final scene

---

## State Management

Pipeline tracks progress in:
```
{project-root}/.pipeline-state/scene-{id}-state.json
```

**State fields**:
```json
{
  "scene_id": "scene-01",
  "chapter_number": 1,
  "current_stage": 1,
  "completed_skills": ["scene-architect", "emotional-arc", "tension-curve"],
  "user_approved": false,
  "last_updated": "2026-01-18T17:00:00Z"
}
```

If interrupted, rerunning the command will resume from the last incomplete stage.

---

## When to Run

- **Once per scene**
- Can be run independently or as part of Chapter Pipeline
- Use when you need granular control over individual scenes

---

## Next Steps

After completing Scene Pipeline:
1. Move to next scene in chapter
2. Or run Chapter Pipeline to draft multiple scenes at once
