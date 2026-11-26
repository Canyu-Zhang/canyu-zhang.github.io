---
layout: page
title: "SAGE: Benchmarking and Improving Scientific Literature Retrieval for Deep Research Agents"
importance: 3
category: paper
---

**Preprint** &nbsp;|&nbsp; Under review at ACL Rolling Review &nbsp;|&nbsp; Sep. 2025 – Feb. 2026

*Research assistant. With Prof. Chen Zhao.*

<a href="https://arxiv.org/abs/2602.05975" target="_blank" class="btn btn-sm z-depth-0" role="button">arXiv</a>

---

### Overview

Deep research agents have emerged as powerful systems for addressing complex queries, yet the role of retrieval remains underexplored. We introduce **SAGE**, a benchmark for scientific literature retrieval.

---

### Contributions

- Built **SAGE**, a benchmark for reasoning-intensive scientific literature retrieval with **1,200 reasoning-intensive queries across four domains** over a **190K-paper corpus**, supporting short-form and open-ended questions.
- Evaluated **seven** frontier deep research agents, finding that BM25 outperforms embedding-based retrievers by **~8%** due to keyword-oriented sub-query generation.
- Proposed a **query–corpus joint augmentation framework** that rewrites agent sub-queries and enriches paper chunks, letting embedding retrievers surpass BM25 by **+10.5% EM** on short-form and **+2.3% weighted recall** on open-ended questions; retriever finetuning adds a further +2% / +0.7%.
