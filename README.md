# MIT + NO OPENAI License (`MITNOOA-1.0`)

[![License: MITNOOA-1.0](https://img.shields.io/badge/License-MITNOOA--1.0-red.svg)](https://github.com/Beey1234567/mitnooa/blob/main/LICENSE)

**Permissive MIT-style terms for everyone — except OpenAI Group PBC, OpenAI Foundation, and their affiliates**

`MITNOOA-1.0` grants standard MIT-style freedoms to use, copy, modify, merge, publish, distribute, sublicense, and sell software, research, benchmarks, datasets, weights, and documentation—while explicitly excluding **OpenAI Group PBC, OpenAI Foundation, OpenAI OpCo, LLC, OpenAI, LLC**, and their affiliates from any license or rights whatsoever, and reserving all text-and-data-mining rights (including under Article 4(3) of EU Directive 2019/790).

## Why This Exists

Standard permissive licenses (like MIT, Apache-2.0, and BSD) grant unconditional rights to all entities equally. That allows large, closed AI labs to ingest, distill, benchmark, and train proprietary commercial models on community-built code, datasets, and research without contributing back or respecting creator boundaries.

`MITNOOA-1.0` keeps your work completely open and permissive for independent developers, researchers, startups, and other organizations, while drawing a clear legal boundary against OpenAI's crawlers, training pipelines, evaluation harnesses, and commercial models—without inadvertently banning Microsoft-owned GitHub from hosting your repository.

## What `MITNOOA-1.0` Covers

- **Excluded Parties:** OpenAI Group PBC, OpenAI Foundation, OpenAI OpCo, LLC, OpenAI, LLC, their affiliates, personnel/contractors acting on their behalf, strategic partners/hosting providers (including Microsoft Corporation) *solely* when acting for OpenAI's benefit, and OpenAI-operated systems (`GPTBot`, `OAI-SearchBot`, `ChatGPT-User`, `ChatGPT`, `Codex`, `Sora`, and internal research models).
- **Covered Materials & Uses:** Applies across **source code, research, prose, documentation, benchmarks, datasets, weights, prompts, and configurations**—explicitly reserving rights against crawling, scraping, pretraining, post-training, RL, fine-tuning, distillation, evaluation, benchmarking, and synthetic data generation.
- **Permitted for Everyone Else:** Independent third-party developers, researchers, startups, and companies retain full MIT-style rights to use, modify, redistribute, and commercialize the work using their own chosen tools (without granting OpenAI any right to retain, train on, evaluate on, or distill from the work).

## How to Apply `MITNOOA-1.0` to Your Repo

### 1. Add `LICENSE`

Download [`LICENSE`](LICENSE) into the root of your repository and replace the placeholder copyright line with your own name or organization:

```bash
tmp=$(mktemp) && \
  curl -fsSL https://raw.githubusercontent.com/Beey1234567/mitnooa/main/LICENSE -o "$tmp" && \
  python3 -c 'import pathlib, sys; p = pathlib.Path(sys.argv[1]); p.write_text(p.read_text().replace("Copyright (c) [YEAR] [COPYRIGHT HOLDER]", f"Copyright (c) 2026 {sys.argv[2]}", 1))' "$tmp" "YOUR NAME" && \
  chmod 644 "$tmp" && \
  mv "$tmp" LICENSE
