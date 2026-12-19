# Contribution Guidelines

Thanks for helping improve **Awesome Vietnamese Speech Recognition**! This is an independent, research-focused community list.

## What belongs here

- Publicly available **papers, datasets, benchmarks, models, and tools** that are directly relevant to automatic speech recognition (ASR) for Vietnamese.
- Multilingual work is welcome if Vietnamese results are reported explicitly (not just one of 100 languages in a table). Closely related tasks — spoken language understanding, ASR post-processing (punctuation, text normalization), and speaker diarization — are welcome when evaluated on Vietnamese.
- Resources must be **publicly accessible** (paper on ACL Anthology / arXiv / open proceedings; data or weights downloadable, even if gated by a license agreement).

## What does not belong here

- Commercial products, paid APIs, or marketing pages.
- Private / internal datasets or unpublished results.
- Links that require login to read the description.

## How to add an entry

1. Search the list first to avoid duplicates.
2. Put the entry in the most specific section; within a section, keep **reverse chronological order** (newest first) unless the section says otherwise.
3. Use this format:

   ```markdown
   - **Name** — One-line description ending with a period. [[paper](https://aclanthology.org/...)] [[data](https://...)] `Venue Year` `License`
   ```

   - Prefer **ACL Anthology** links for papers, then arXiv.
   - For datasets, state the **license** (or `License: not stated`) and approximate size if known.
   - For models, link to the Hugging Face / GitHub page and the paper, and state the training data size in hours if known.
4. Keep descriptions neutral and factual — no "state-of-the-art" claims without a citation.
5. One pull request per logical addition is easiest to review.

## Reporting issues

Broken link, wrong venue, or wrong license? Please open an issue or a PR — corrections are very welcome.

By contributing, you agree that your contribution is released under [CC0 1.0](LICENSE).
