# Multi-Level Pipeline System - Usage Guide

## Overview

The multi-level pipeline system provides **4 hierarchical pipelines** for fiction writing, each with **4 stages** where you can choose manual work or AI-assisted execution.

---

## Pipeline Hierarchy

```
Story Pipeline (run once)
  ↓
Act Pipeline (run 4 times: Act 1, 2a, 2b, 3)
  ↓
Chapter Pipeline (run once per chapter)
  ↓
Scene Pipeline (run once per scene, most granular)
```

---

## Quick Start

### 1. Starting a New Story

```bash
# Step 1: Story-level planning
/project:pipeline:story bible/story-bible.md

# Step 2: Plan Act 1
/project:pipeline:act 1 bible/story-bible.md

# Step 3: Draft Chapter 1
/project:pipeline:chapter 1 1

# Step 4: Polish Scene 1 (optional, for granular control)
/project:pipeline:scene scene-01 1
```

### 2. Manual Planning, AI Drafting

```bash
# Skip Story Pipeline (you wrote the bible manually)

# Skip Act Pipeline Stage 1-2 (you wrote scene cards manually)

# Start Chapter Pipeline from Stage 2 (drafting)
/project:pipeline:chapter 1 1 --start-stage=2
```

### 3. AI Planning, Manual Drafting

```bash
# Run Story Pipeline to generate plan
/project:pipeline:story bible/story-bible.md

# Run Act Pipeline to generate scene cards
/project:pipeline:act 1 bible/story-bible.md

# Write chapter prose manually

# Run Chapter Pipeline from Stage 3 (QC only)
/project:pipeline:chapter 1 1 --start-stage=3
```

---

## Pipeline Details

### Story Pipeline

**Command**: `/project:pipeline:story {story-bible-path}`

**When to run**: Once at the beginning of the story

**Stages**:
1. **Planning**: Generate story promise and narrative arc
2. **Outlining**: Initialize relationship matrix and world rules
3. **Review**: Manual review of story foundation
4. **Rewrite**: Refine based on feedback

**Output**:
- Story bible with promise and arc
- Relationship matrix template
- World rules document

---

### Act Pipeline

**Command**: `/project:pipeline:act {act-number} {story-bible-path}`

**Act Numbers**: 1, 2a, 2b, 3

**When to run**: Once per act (4 times total)

**Stages**:
1. **Planning**: Define act promise, tension curve, emotional arc
2. **Outlining**: Generate scene cards for all scenes in act
3. **Review**: Verify pacing and continuity
4. **Rewrite**: Adjust scene cards based on feedback

**Output**:
- Act promise document
- Scene cards for all scenes in act
- Pacing and continuity reports

---

### Chapter Pipeline

**Command**: `/project:pipeline:chapter {chapter-number} {act-number}`

**When to run**: Once per chapter

**Stages**:
1. **Planning**: Refine chapter promise, map tension/emotional beats
2. **Drafting**: Draft all scenes in chapter
3. **Review**: Run 6 QC skills (character, dialogue, world, pacing, transitions, continuity)
4. **Rewrite**: Polish with 4 skills (line-tightening, micro-tension, AI-filter, final-polish)

**Output**:
- Chapter draft
- QC reports
- Polished chapter

---

### Scene Pipeline

**Command**: `/project:pipeline:scene {scene-id} {chapter-number}`

**When to run**: Once per scene (most granular control)

**Stages**:
1. **Planning**: Create scene card, map emotional/tension beats
2. **Drafting**: Draft scene prose with sensory grounding
3. **Review**: Run 5 QC skills (character, dialogue, world, micro-tension, continuity)
4. **Rewrite**: Polish and update relationship matrix

**Output**:
- Scene draft
- QC reports
- Polished scene
- Updated relationship matrix

---

## Stage Flexibility

### Starting Mid-Pipeline

Use `--start-stage=N` to skip earlier stages:

```bash
# Start Chapter Pipeline from Stage 3 (skip planning and drafting)
/project:pipeline:chapter 1 1 --start-stage=3
```

### Stopping Early

Use `--stop-stage=N` to stop before completion:

```bash
# Run Act Pipeline Stage 1-2 only (skip review and rewrite)
/project:pipeline:act 1 bible/story-bible.md --stop-stage=2
```

### Combining Flags

```bash
# Run only Stage 2 (outlining/drafting)
/project:pipeline:act 1 bible/story-bible.md --start-stage=2 --stop-stage=2
```

---

## State Management

Each pipeline tracks progress in `.pipeline-state/` directory:

```
.pipeline-state/
├── story-state.json
├── act-1-state.json
├── act-2a-state.json
├── act-2b-state.json
├── act-3-state.json
├── chapter-01-state.json
└── scene-01-state.json
```

**State file format**:
```json
{
  "current_stage": 2,
  "completed_skills": ["chapter-promise", "tension-curve"],
  "user_approved": false,
  "last_updated": "2026-01-18T17:00:00Z"
}
```

**Resuming interrupted pipelines**:
- If a pipeline is interrupted, rerun the same command
- It will automatically resume from the last incomplete stage

---

## Workflow Examples

### Example 1: Full AI-Assisted Workflow

```bash
# 1. Generate story foundation
/project:pipeline:story bible/story-bible.md
# → Review and approve story promise, arc, relationship matrix

# 2. Plan Act 1
/project:pipeline:act 1 bible/story-bible.md
# → Review and approve scene cards

# 3. Draft Chapter 1 (contains scenes 1-3)
/project:pipeline:chapter 1 1
# → Review draft, QC reports, approve polished chapter

# 4. Draft Chapter 2
/project:pipeline:chapter 2 1
# → Continue through all chapters in Act 1

# 5. Plan Act 2a
/project:pipeline:act 2a bible/story-bible.md
# → Continue through all acts
```

### Example 2: Hybrid Workflow (Manual Planning, AI Drafting)

```bash
# 1. Manually write story bible (skip Story Pipeline)

# 2. Manually write scene cards for Act 1 (skip Act Pipeline)

# 3. Use AI to draft Chapter 1 from your scene cards
/project:pipeline:chapter 1 1 --start-stage=2
# → AI drafts from your scene cards
# → Review draft, QC reports, approve polished chapter

# 4. Continue with remaining chapters
```

### Example 3: Scene-Level Control

```bash
# 1. Use Chapter Pipeline for planning only
/project:pipeline:chapter 1 1 --stop-stage=1
# → Get chapter promise, tension map, emotional beats

# 2. Draft each scene individually with Scene Pipeline
/project:pipeline:scene scene-01 1
# → Full control over Scene 1

/project:pipeline:scene scene-02 1
# → Full control over Scene 2

/project:pipeline:scene scene-03 1
# → Full control over Scene 3
```

---

## Skill Distribution by Pipeline

### Story Pipeline Skills
- `story-promise`
- `story-arc`
- `relationship-tracker` (initialize)
- `world-rule-consistency` (document)

### Act Pipeline Skills
- `chapter-promise`
- `tension-curve`
- `emotional-arc`
- `scene-architect`
- `scene-transition`
- `pacing-rhythm`
- `continuity-callback`

### Chapter Pipeline Skills
- `chapter-promise`
- `tension-curve`
- `emotional-arc`
- `voice-anchor`
- `scene-draft`
- `sensory-grounding`
- `character-truth`
- `dialogue-subtext`
- `world-rule-consistency`
- `pacing-rhythm`
- `scene-transition`
- `continuity-callback`
- `line-tightening`
- `micro-tension`
- `ai-filter-humanize`
- `final-polish`

### Scene Pipeline Skills
- `scene-architect`
- `emotional-arc`
- `tension-curve`
- `voice-anchor`
- `scene-draft`
- `sensory-grounding`
- `character-truth`
- `dialogue-subtext`
- `world-rule-consistency`
- `micro-tension`
- `continuity-callback`
- `line-tightening`
- `ai-filter-humanize`
- `final-polish`
- `relationship-tracker` (update)

---

## Tips & Best Practices

### 1. Start High, Go Low
- Always run Story Pipeline first
- Then Act Pipeline for each act
- Then Chapter or Scene Pipeline as needed

### 2. Use Chapter Pipeline for Speed
- Chapter Pipeline is faster for drafting multiple scenes
- Use Scene Pipeline when you need granular control

### 3. Skip Redundant Skills
- If `scene-draft` achieves good sensory balance, skip `sensory-grounding`
- If continuity is solid, skip redundant QC skills

### 4. Manual Override Anytime
- You can always skip stages with `--start-stage`
- You can always stop early with `--stop-stage`
- Mix manual and AI work as needed

### 5. Review State Files
- Check `.pipeline-state/` to see progress
- Delete state file to restart a pipeline from scratch

---

## Troubleshooting

### Pipeline won't resume
- Check `.pipeline-state/{pipeline}-state.json` exists
- Verify `current_stage` field is set correctly
- Delete state file to restart from Stage 1

### Skills not loading
- Verify skill folders exist in `.claude/skills/`
- Check SKILL.md files have correct YAML frontmatter

### Stage skipped unexpectedly
- Check `--start-stage` and `--stop-stage` flags
- Verify state file doesn't have `user_approved: true` for wrong stage

---

## Next Steps

1. **Run Story Pipeline** to establish your story foundation
2. **Run Act Pipeline** for each act to generate scene cards
3. **Choose Chapter or Scene Pipeline** based on desired granularity
4. **Iterate** through stages, reviewing and approving at each pause
