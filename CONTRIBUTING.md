# Contributing

## Teaching a session

Sessions are **lectures on one topic**, not paper presentations. A good session:

- Teaches the topic from first principles, so someone from vision, graphics, or robotics can follow it.
- Covers how the technique has evolved up to the current state of the art.
- Shows **what open frontier models actually do**, with checkable sources (configs, code, technical reports).
- Includes runnable code that implements the core idea at small scale.
- Is honest about what is unknown, especially for closed models.

### Steps

1. Open an issue that includes the topic (from [`_data/schedule.yml`](_data/schedule.yml) or a new one), an outline, and dates that work for you.
2. Create the session folder:
   ```bash
   cp -r sessions/_template sessions/<topic-slug>   # e.g. sessions/positional-encoding
   ```
3. Write the lecture notes in `README.md` following the template, then add slides to `slides/` (PDF preferred) and code to `code/`.
4. On the topic's entry in `_data/schedule.yml`, set `date`, `speaker`, and `folder`, and optionally `slides`, `code`, and `recording`.
5. Open a pull request. Ideally, another organizer reviews it before the session.

### Code guidelines

- Keep it minimal and readable; aim for code people can learn from, not production code.
- It should run on a laptop or a single GPU, with small models or toy settings.
- Where possible, check it against a reference implementation (e.g. Hugging Face `transformers`).
- Pin dependencies in a `requirements.txt` inside the session's `code/` folder.

## Posting a notice

Add `_posts/YYYY-MM-DD-short-title.md`:

```markdown
---
title: Room change for next week
---

Body text in Markdown.
```

## Conventions

- Session folders are named after the topic, in lowercase with hyphens, e.g. `sessions/attention-variants`.
- In the schedule, `module` is one of `intro`, `architecture`, `pretraining`, `posttraining`, `inference`, `multimodal`, or `applications`.
- Don't commit large binaries (videos, checkpoints, datasets). Link to them instead.
