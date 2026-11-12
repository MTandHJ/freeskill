---
name: paperpost
description: Use this skill when converting a research paper path or URL into a Hugo paper post under content/posts/paper, with Chinese research-note style.
---

# PaperPost

Use this skill to turn a research paper path or URL into a Hugo paper post.

## Workflow

1. Resolve the paper post directory by searching `content/posts/paper` from the current working directory; if there are zero or multiple matches, ask the user.
2. Run `scripts/resolve_input.py` on the paper path or URL, then run `scripts/parse_pdf.py` on the local PDF.
3. Read `references/template.md` and `references/tags.md`.
4. Draft the post, reuse existing tags when possible, and record any new tags.
5. Check the target filename; if it exists, ask whether to overwrite, rename, or stop before writing.
6. Report the output path, parser warnings, uncertain metadata, and any new tags.

## Ground Rules

- Write in a simple and concise style.
- Avoid exhaustive detail. The main goal is to help a broad audience quickly understand the paper’s research background/motivation, overall narrative, and core contributions.
- Follow the writing style in `references/template.md`, especially the SDQ example.

## Scripts

```bash
python skills/paperpost/scripts/resolve_input.py PATH_OR_URL
python skills/paperpost/scripts/parse_pdf.py PAPER.pdf
```