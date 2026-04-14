# 🔬 research-searcher

A [WorkBuddy](https://www.codebuddy.cn/) Skill that helps researchers find solutions from arXiv papers using [DeepXiv SDK](https://github.com/DeepXiv/deepxiv_sdk).

一个 WorkBuddy Skill，帮你从 arXiv 论文中搜索技术方案。

## ✨ Features

- **Problem Decomposition** — Automatically breaks your question into 3-5 targeted English sub-queries (hard cap: 5)
- **Multi-angle Search** — Searches arXiv via DeepXiv SDK with hybrid (semantic + keyword) matching
- **Layered Filtering** — Merges, deduplicates (by arxiv_id), and ranks by weighted score (relevance × 0.6 + citation × 0.4)
- **Applicability Analysis** — Analyzes how each paper's method applies to your specific problem
- **Obsidian Output** — Saves detailed reports as Markdown files to your note directory
- **Robust Execution** — No temp scripts, strict JSON parsing, parallel brief calls (max 5), error recovery

## 🚀 Quick Start

### Prerequisites

1. Install DeepXiv SDK:
   ```bash
   pip install "deepxiv-sdk[all]"
   ```

2. Copy `SKILL.md` to your WorkBuddy skills directory:
   ```bash
   # User-level (available across all projects)
   cp SKILL.md ~/.workbuddy/skills/research-searcher/SKILL.md

   # Or project-level
   cp SKILL.md .workbuddy/skills/research-searcher/SKILL.md
   ```

3. Edit the config section in `SKILL.md` to set your paths:
   ```yaml
   deepxiv_cli: deepxiv          # or full path to deepxiv executable
   output_dir: ~/research-reports/  # or your Obsidian vault path
   ```

### Usage

Just tell your AI assistant in natural language:

```
帮我在论文里找方案：我有 90 万小时粤语数据，要训练 1.7B 的 ASR 模型，怎么设计训练策略？
```

You can also specify a time range:

```
帮我在一年内的论文找方案：CTC 和 Transducer 哪个更适合方言 ASR？
```

**Trigger phrases**: "帮我在论文里找方案", "论文里怎么做的", "有没有论文做过", "搜一下论文", "找找论文"

## 📋 Workflow

```
Your question (Chinese)
   ↓
Auto-decompose into 3-5 English sub-queries (max 5)
   ↓
DeepXiv search (default: last 2 years, 10 results per query, JSON format)
   ↓
Merge & deduplicate (by arxiv_id) → weighted rank → Top 10 → get brief info
   ↓
Applicability analysis against your specific problem
   ↓
Generate report → save to output directory
```

## 📄 Output Example

Each run generates a Markdown report containing:

1. **Search Strategy** — Sub-queries used, parameters, time range
2. **Paper Table** — Title, year, citations, core method, relevance rating
3. **Top 5 Analysis** — Method summary + applicability to your problem
4. **Action Items** — Which papers to read first, which tricks to try

## 💰 API Cost

| Operation | API Calls |
|-----------|-----------|
| Search (3-5 sub-queries) | 3-5 |
| Brief (Top 10) | 10 |
| Deep read (optional, 2-3 papers) | 2-3 |
| **Standard total** | **~13-15** |
| **With deep read** | **~16-18** |

Free tier: 1,000 calls/day (anonymous) or 10,000 calls/day (registered).

## 📝 Changelog

### v2.0 (2026-04-14)

Fixed 4 root causes from v1.0 field testing:

| # | Issue | Fix |
|---|-------|-----|
| 1 | Search result parsing crash (wrote temp Python scripts) | Enforce `--format json`, parse in AI context, ban temp scripts |
| 2 | 3 temp `.py` files created to workaround parsing | Added explicit "prohibited actions" list + merge/dedup rules |
| 3 | Sub-queries inflated from 2-4 to 7 | Hard cap at 5, stronger wording |
| 4 | Missing CLI parameter docs | Added full CLI parameter reference + JSON output schema |

Also added: error handling strategy, parallel brief calls (max 5 per batch), serial search recommendation.

### v1.0 (2026-04-14)

Initial release.

## 🔧 DeepXiv Search Engine

This skill uses [DeepXiv SDK](https://github.com/DeepXiv/deepxiv_sdk) as its search backend:

| Feature | Details |
|---------|---------|
| Data sources | arXiv + Semantic Scholar + PubMed Central |
| Search modes | `hybrid` (semantic + keyword), `bm25`, `vector` |
| Filters | Date range, min citations, arXiv categories |
| Paper reading | Progressive: brief → section → full text |
| Output format | Structured JSON for programmatic use |

## 📝 License

[MIT](LICENSE)
