# sentiment-basic-docs

MkDocs Material documentation site for the
[`sentiment-basic`](https://crates.io/crates/sentiment-basic) Rust crate —
lightweight lexicon-based sentiment analysis for short text, scoring positive
/ negative / neutral polarity with a tiny, deterministic word list.

**Live docs:** <https://theluckystrike.github.io/sentiment-basic-docs/>

The crate powers the tone checker in the
[BeLikeNative AI writing assistant](https://belikenative.com/).

## Build locally

```bash
pip install -r requirements.txt
mkdocs serve
# → http://127.0.0.1:8000
```

## Publish

The site is built and deployed automatically by GitHub Actions
(`.github/workflows/ci.yml`) on every push to `main`. GitHub Pages serves the
build artifact directly (Pages build type = workflow).
