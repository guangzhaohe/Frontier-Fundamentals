# Frontier Fundamentals

**Deep-dive lectures on how frontier LLMs and VLMs are built, trained, and served, taught from first principles using open models.**

This is a weekly teaching seminar hosted by the Cornell Graphics & Vision Group. It is open to the wider Cornell CIS community, and the materials are public for anyone.

**Website:** https://guangzhaohe.github.io/Cornell-Frontier-Fundamentals/

## What this is (and isn't)

This is **not a paper-reading group**. Each session takes **one building block** of a frontier model and teaches it in depth, for example:

> *Positional encoding*: why Transformers need it; sinusoidal, learned, and ALiBi positions; RoPE derived from scratch; how NTK scaling and YaRN extend the context window; what current open models set `rope_theta` to and why; and a RoPE implementation you check against `transformers`.

The goal is to bring people from vision, graphics, robotics, and other areas up to speed on how frontier models are actually trained and deployed, including the newest techniques.

**Our sources are public.** We can't see inside closed models, so we learn from open-weight models (their configs, code, and technical reports) and from open-source training and inference frameworks. Every session separates what is *known* from what is *inferred*.

## Curriculum

| Module | Example topics |
| --- | --- |
| 1. Architecture | Tokenization, positional encoding, attention variants (GQA/MLA), the modern Transformer block, MoE |
| 2. Pretraining | Data pipelines, scaling laws, optimizers and stability, distributed training, long context |
| 3. Post-training | SFT, preference optimization, RL for reasoning, distillation, tool use and agents |
| 4. Inference | KV caching and serving, quantization, speculative decoding, test-time compute |
| 5. Multimodal | Vision encoders, VLM architecture and training, video and any-to-any models |
| 6. Applications | Vision and 3D, robotics (VLAs), code |

The full list of topics and dates is in [`_data/schedule.yml`](_data/schedule.yml) and on the [website](https://guangzhaohe.github.io/Cornell-Frontier-Fundamentals/schedule/).

## Session format

Every session follows the [template](sessions/_template/README.md):

1. **Motivation**: what problem it solves
2. **First principles**: the derivation and the intuition
3. **What frontier open models do**: concrete choices, each with a cited source
4. **Hands-on**: a minimal implementation you can run, plus exercises
5. **Trade-offs and open questions**

## Repo layout

```
_data/schedule.yml      Curriculum and schedule (single source of truth; the website reads it)
_posts/                 Notices and announcements
sessions/
  _template/            Copy this to start a new session
  <topic-slug>/         One folder per topic: README (lecture notes), slides/, code/
index.html, schedule.html, notices.html, _layouts/, _includes/, assets/
                        Website (Jekyll, built by GitHub Pages)
```

## Teaching a session

Claim a topic by opening an issue. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Local preview

```bash
bundle install
bundle exec jekyll serve   # http://localhost:4000/Cornell-Frontier-Fundamentals/
```

## License

Unless a session folder says otherwise, materials are released under [CC BY 4.0](LICENSE). Each speaker keeps the copyright to their own slides.
