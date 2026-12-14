# Contributing

## Adding your talk

1. [Sign up](https://github.com/guangzhaohe/Cornell-Frontier-Fundamentals/issues/new?template=present.yml) for a week.
2. Append your talk to [`_data/talks.yml`](_data/talks.yml):
   ```yaml
   - date: 2027-01-27
     title: "Positional encoding, from sinusoids to RoPE and YaRN"
     speaker: "Your Name"
     summary: "One or two sentences on what people will learn."
   ```
3. To share materials, copy `talks/_template` to `talks/YYYY-MM-DD-short-title/`. Add your notes, put your slides (PDF preferred) in `slides/`, and put any code in `code/`. Then add `folder: talks/YYYY-MM-DD-short-title/` to your entry. Alternatively, link to your materials with `slides:`, `code:`, or `recording:`.
4. Open a pull request.

Please don't commit videos or large files. Link to them instead.

## Posting a notice

Add `_posts/YYYY-MM-DD-short-title.md`:

```markdown
---
title: No seminar next week
---

Short message.
```
