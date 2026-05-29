# IELTS Learning

IELTS Speaking Part 2 preparation materials based on reusable speaking cards.

Live site:
[https://ww-shan.github.io/IELTS_learning/](https://ww-shan.github.io/IELTS_learning/)

## Files

- `index.html`: GitHub Pages entrypoint.
- `ielts-speaking-cards-view.html`: searchable browser view with print/PDF support.
- `ielts-speaking-speaking-cards.md`: main speaking-card notes.
- `ielts-speaking-story-packs.md`: earlier long-form story-pack draft.
- `SKILL.md`: local workflow notes for IELTS speaking material generation.

## Run Locally

```bash
python3 -m http.server 8765
```

Then open:

```text
http://localhost:8765/ielts-speaking-cards-view.html
```

The root `index.html` redirects to the rendered card view, so the live GitHub Pages URL opens the same experience.
