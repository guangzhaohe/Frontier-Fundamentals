# Frontier Fundamentals

A weekly seminar on **designing, training, and serving frontier LLMs and VLMs**, and how they are used in **vision, graphics, robotics, and code**.

The seminar is hosted by the Cornell Graphics & Vision Group and open to the wider Cornell CIS community and beyond. This repo holds all the seminar materials (schedule, slides, notes, readings, and notices) and also serves as the source for the seminar website.

**Website:** https://guangzhaohe.github.io/Cornell-Frontier-Fundamentals/

## What's covered

| Track | Topics |
| --- | --- |
| Foundations | Transformers, scaling laws, architecture choices (MoE, long context, attention variants) |
| Training | Data, tokenization, distributed pretraining, SFT, RLHF/RLVR, evaluation |
| Inference | KV caching, batching, quantization, speculative decoding, serving systems |
| Multimodal | Vision-language models, vision encoders, generative models |
| Applications | Vision, graphics, robotics, coding agents |

See the [schedule](https://guangzhaohe.github.io/Cornell-Frontier-Fundamentals/schedule/) for the full plan.

## Repo layout

```
_data/schedule.yml      The schedule (single source of truth; the website reads it)
_posts/                 Notices and announcements, one Markdown file each
sessions/
  _template/            Copy this to start a new session
  YYYY-MM-<slug>/       One folder per session: README, slides/, extra materials
index.html, schedule.html, notices.html, _layouts/, _includes/, assets/
                        Website (Jekyll, built by GitHub Pages)
```

## Contributing

To give a talk, suggest a topic, or fix something, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Local preview

```bash
bundle install
bundle exec jekyll serve   # http://localhost:4000/Cornell-Frontier-Fundamentals/
```

## License

Unless a session folder says otherwise, materials are released under [CC BY 4.0](LICENSE). Each speaker keeps the copyright to their own slides.
