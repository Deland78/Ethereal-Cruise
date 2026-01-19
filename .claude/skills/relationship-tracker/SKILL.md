---
name: Relationship Tracker
description: Update the character relationship matrix after each scene is finalized.
---

# Relationship Tracker Skill

Update the character relationship matrix after each scene is finalized.

## Usage
```
/project:skills:relationship-tracker {scene_file} {relationship_matrix_file}
```

## Process

### Inputs
- **Required**: `scene_file` (path to finalized scene, e.g., `chapters/scene-01-final.md`)
- **Required**: `relationship_matrix_file` (path to relationship matrix, e.g., `bible/relationship-matrix.md`)

### Steps
1. Read the finalized scene
2. Identify all characters who appear in the scene
3. For each character pair (A, B):
   - Extract what Character A learned about Character B
   - Extract what Character A thinks/feels about Character B
   - Note key dialogue or moments
   - Note first impressions (if first meeting)
4. Update relationship matrix cells with new information
5. Add scene number to update log
6. Preserve existing relationship information (append, don't replace)

## Output Format

Updates `relationship-matrix.md` with new information in the following format:

```markdown
| From ↓ / About → | Character A                                           | Character B                                           |
| ---------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| **Character A**  | —                                                     | [Existing info]. Scene X: [New info from this scene]. |
| **Character B**  | [Existing info]. Scene X: [New info from this scene]. | —                                                     |
```

**Update Log Entry**:
```markdown
**Scene X**: Character A meets Character B; Character C learns about Character D
```

## Quality Checks
- All character interactions from the scene are captured
- Matrix cells are updated (not replaced—preserve prior information)
- Update log includes scene number and brief summary
- No characters are missed (cross-reference scene outline)
- Asymmetric knowledge is captured (A knows B, but B doesn't know A)

## Integration with Pipelines

### Used In:
- **Story Pipeline**: Stage 2 (Outlining/Drafting) - Initialize relationship matrix
- **Scene Pipeline**: Stage 4 (Rewrite) - Update matrix after scene finalization

### Consumes:
- Finalized scene file
- Existing relationship matrix

### Produces:
- Updated relationship matrix
- Update log entry

### Consumed By:
- `scene-draft` - Checks matrix before drafting to see if characters have met
- `continuity-callback` - Verifies scene interactions match matrix relationships

## When to Run

- **Story Pipeline Stage 2**: Initialize empty matrix template
- **Scene Pipeline Stage 4**: Update after final-polish, before git commit
- Run AFTER all revision skills (this is the final documentation step)

## Notes

- This skill documents relationships, it doesn't validate them (that's continuity-callback's job)
- If a character appears but doesn't interact with others, note their presence: "Scene X: Present at [location], no direct interaction"
- Track POV character's observations even if not reciprocated (e.g., Noel notices Grace's trembling hand, but Grace doesn't know Noel noticed)
