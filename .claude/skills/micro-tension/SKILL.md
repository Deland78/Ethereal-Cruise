---
name: Micro Tension
description: Ensure every paragraph has forward momentum through line-level conflict, desire, or sensory pressure.
---

# Micro Tension Skill

Ensure every paragraph has forward momentum through line-level conflict, desire, or sensory pressure.

## Usage
```
/project:skills:micro-tension {scene_draft}
```

## Process

### Inputs
- **Required**: `scene_draft`
- **Optional**: `pov_character`

### Steps
1. Scan for paragraphs that only deliver exposition (no conflict/desire/obstacle)
2. Identify "flat" paragraphs (no forward momentum)
3. Add micro-conflict, sensory pressure, or internal question to flat spots
4. Verify every paragraph ends with slight escalation, question, or unease
5. Check that description serves tension, not just decoration

## Output Format
```markdown
## Micro-Tension Audit

### Flat Paragraphs (no forward momentum)
- [line numbers with current state and suggested fix]

### Tension-Carrying Paragraphs
- [count and examples]
```

## Quality Checks
- No paragraph exists only to inform reader (all description filtered through character desire/fear)
- Every paragraph has at least one element of: conflict, obstacle, desire, sensory pressure, or internal question
- Paragraph endings create slight forward pull (not closure)
- Description reveals character state, not just setting

## Integration with Pipelines

### Used In:
- **Chapter Pipeline**: Stage 3 (Review & QC) - Audit paragraph-level tension
- **Scene Pipeline**: Stage 3 (Review & QC) - Ensure every paragraph carries tension

### Consumes:
- Scene draft (from `scene-draft`)
- POV character profile (optional)

### Produces:
- Tension audit report
- Suggested edits for flat paragraphs
