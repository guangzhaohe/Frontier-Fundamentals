# Contributing

## Giving a talk

1. Open an issue that includes the proposed title, a short abstract, and dates that work for you.
2. When the date is confirmed, add or update your entry in [`_data/schedule.yml`](_data/schedule.yml).

## Adding a session's materials

1. Copy the template folder:
   ```bash
   cp -r sessions/_template sessions/YYYY-MM-<short-slug>
   ```
2. Fill in `README.md` with the abstract, speaker, readings, and links.
3. Put the slides in `slides/`. PDF is preferred so they display on GitHub and the website. Keep each file under about 50 MB; for anything larger, upload it elsewhere and add a link.
4. Set `folder:` (and optionally `slides:`, `notes:`, `recording:`) on the session's entry in `_data/schedule.yml`.
5. Open a pull request.

## Posting a notice

Add a file `_posts/YYYY-MM-DD-short-title.md` like this:

```markdown
---
title: Room change for next week
---

Body text in Markdown.
```

The notice shows up on the website's home page and on its Notices page.

## Conventions

- Folder names: `YYYY-MM-<slug>`, all lowercase, words separated by hyphens.
- In the schedule, `track` is one of `foundations`, `training`, `inference`, `multimodal`, `applications`, or `special`.
- Don't commit large binaries (videos, checkpoints). Link to them instead.
