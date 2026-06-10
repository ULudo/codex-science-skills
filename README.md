# Codex Science Skills

Codex Science Skills is a collection of Codex skills for scientific writing, manuscript review, citation auditing, and public peer-review-style assessment.

The skills are designed for agents that help produce or evaluate peer-review-ready scientific manuscripts while preserving claim-evidence traceability. They emphasize scientific rigor, reproducibility, uncertainty discipline, and verified references rather than polished but unsupported prose.

## Included Skills

- `scientific-manuscript-drafter`: drafts manuscripts from supplied evidence, notes, figures, tables, code outputs, and verified references.
- `scientific-structure-reviewer`: reviews manuscript structure, scientific story, contribution framing, section order, and paper-type fit.
- `technical-reviewer`: checks technical correctness, claim-evidence support, methodology, results, interpretation, and reproducibility.
- `citation-reference-reviewer`: audits BibTeX, citations, DOI/URL validity, fabricated sources, missing keys, duplicate sources, and IEEE-style citation consistency.
- `writing-reviewer`: improves peer-review-ready scientific prose without strengthening unsupported claims.
- `scientific-referee-reviewer`: writes an independent scientific assessment ending in a binary `Accept` or `Reject` decision.

Shared guidance lives in `skills/_shared/scientific-paper-common.md`.

## Layout

```text
skills/
  _shared/
  citation-reference-reviewer/
  scientific-manuscript-drafter/
  scientific-referee-reviewer/
  scientific-structure-reviewer/
  technical-reviewer/
  writing-reviewer/
```

## Use

Copy the desired skill folders into your Codex skills directory, for example:

```bash
mkdir -p ~/.codex/skills
cp -R skills/scientific-manuscript-drafter ~/.codex/skills/
cp -R skills/technical-reviewer ~/.codex/skills/
```

To install the full set:

```bash
mkdir -p ~/.codex/skills
cp -R skills/* ~/.codex/skills/
```

After copying, restart or reload Codex so the new skills are discovered.

## Citation Inventory Tool

The citation reviewer includes a deterministic helper:

```bash
python skills/citation-reference-reviewer/scripts/citation_inventory.py --root . --out citation_inventory.json --md citation_audit.md
```

It scans LaTeX and BibTeX files for citation keys, missing entries, uncited references, duplicate keys, DOI issues, and likely duplicate sources.
