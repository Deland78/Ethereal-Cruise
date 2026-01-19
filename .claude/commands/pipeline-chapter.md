# Chapter Pipeline

Orchestrate chapter-level drafting and polishing (1-3 scenes per chapter).

## Usage
```
/project:pipeline:chapter {chapter-number} {act-number}
```

## Arguments
- `chapter-number`: Chapter number (e.g., 1, 2, 3)
- `act-number`: Act this chapter belongs to (1, 2a, 2b, or 3)
- `--start-stage=N`: Optional, start from stage N (1-4)
- `--stop-stage=N`: Optional, stop after stage N (1-4)

## Process

### Stage 1: Planning
**Purpose**: Refine chapter-specific promise and map beats

**Skills**:
1. Load skill: `.claude/skills/chapter-promise/SKILL.md`
   - Refine chapter-specific promise from act plan
2. Load skill: `.claude/skills/tension-curve/SKILL.md`
   - Map micro-tension beats within chapter
3. Load skill: `.claude/skills/emotional-arc/SKILL.md`
   - Map POV emotional journey for this chapter

**Output**:
- Chapter promise document
- Tension map for chapter beats
- Emotional beat breakdown

**User Options**:
- Manual: Plan chapter structure by hand
- AI-Assisted: Generate from act-level scene cards

**PAUSE**: User reviews chapter plan

---

### Stage 2: Outlining/Drafting
**Purpose**: Draft all scenes in the chapter

**Skills**:
1. Load skill: `.claude/skills/voice-anchor/SKILL.md`
   - Generate/load POV character voice profile
2. Load skill: `.claude/skills/scene-draft/SKILL.md`
   - Draft all scenes in chapter with sensory grounding, conflict, turn
3. Load skill: `.claude/skills/sensory-grounding/SKILL.md`
   - Ensure balanced sensory input across all senses

**Output**:
- Chapter draft with all scenes (saved to `chapters/chapter-{N}-draft.md`)
- Sensory audit report

**User Options**:
- Manual: Write chapter prose by hand
- AI-Assisted: Generate draft, review and edit

**PAUSE**: User reviews chapter draft

---

### Stage 3: Review & QC
**Purpose**: Run quality checks on chapter draft

**Skills**:
1. Load skill: `.claude/skills/character-truth/SKILL.md`
   - Verify character consistency (voice, behavior, knowledge)
2. Load skill: `.claude/skills/dialogue-subtext/SKILL.md`
   - Audit dialogue for subtext and character voice
3. Load skill: `.claude/skills/world-rule-consistency/SKILL.md`
   - Validate world mechanics against story bible
4. Load skill: `.claude/skills/pacing-rhythm/SKILL.md`
   - Check beat-by-beat word counts and escalation timing
5. Load skill: `.claude/skills/scene-transition/SKILL.md`
   - Verify scene-to-scene handoffs within chapter
6. Load skill: `.claude/skills/continuity-callback/SKILL.md`
   - Check timeline, knowledge states, and callbacks

**Output**:
- Character truth report
- Dialogue audit report
- World rule verification report
- Pacing analysis report
- Transition analysis report
- Continuity report

**User Options**:
- Manual: Self-edit chapter
- AI-Assisted: Run QC skills, review feedback

**PAUSE**: User reviews QC reports

---

### Stage 4: Rewrite
**Purpose**: Polish chapter based on QC feedback

**Skills**:
1. Load skill: `.claude/skills/line-tightening/SKILL.md`
   - Remove redundancy, sharpen prose
2. Load skill: `.claude/skills/micro-tension/SKILL.md`
   - Add paragraph-level tension to flat spots
3. Load skill: `.claude/skills/ai-filter-humanize/SKILL.md`
   - Remove AI fingerprints and forbidden vocabulary
4. Load skill: `.claude/skills/final-polish/SKILL.md`
   - Strengthen openings/exits, tighten transitions

**Output**:
- Polished chapter (saved to `chapters/chapter-{N}-final.md`)

**User Options**:
- Manual: Apply edits by hand
- AI-Assisted: Run polish skills, review changes

**PAUSE**: User approves final chapter

---

## State Management

Pipeline tracks progress in:
```
{project-root}/.pipeline-state/chapter-{N}-state.json
```

**State fields**:
```json
{
  "chapter_number": 1,
  "act_number": "1",
  "current_stage": 1,
  "completed_skills": ["chapter-promise", "tension-curve", "emotional-arc"],
  "user_approved": false,
  "last_updated": "2026-01-18T17:00:00Z"
}
```

If interrupted, rerunning the command will resume from the last incomplete stage.

---

## When to Run

- **Once per chapter**
- After completing Act Pipeline for the act this chapter belongs to
- Can run Scene Pipeline for individual scenes instead (more granular)

---

## Next Steps

After completing Chapter Pipeline:
1. Run **Scene Pipeline** for individual scene polish (optional, if more granular control needed)
2. Move to next chapter or next act
