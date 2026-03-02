---
license: cc-by-4.0
task_categories:
  - text-classification
  - feature-extraction
language:
  - en
tags:
  - ai-news
  - media-analysis
  - nlp
  - sentiment-analysis
  - entity-extraction
  - hype-detection
  - journalism
pretty_name: Viqus Data Drops
size_categories:
  - 1K<n<10K
---
<p align="center">
  <img src="https://viqus.ai/datadrops/img/datadrops.png" alt="Viqus Data Drops" width="80">
</p>

# Viqus Data Drops



Quarterly, structured datasets of AI industry news — enriched with NLP analysis, dual-axis scoring (Hype vs Impact), and entity extraction.

Produced by [Viqus](https://viqus.ai), an AI intelligence platform that tracks and scores the global AI news cycle.

## Dataset Description

Each record is an AI news article that has been processed through Viqus' analysis engine to produce:

- **AI-refined headline and summary** — cleaned up from the original source
- **Category classification** — Language Models, Ethics & Society, Hardware & Chips, Generative Imagery, Business & Funding, Science & Robotics
- **Sentiment analysis** — Positive, Neutral, or Negative
- **Entity extraction** — companies, people, and technologies mentioned
- **Viqus Verdict** — dual-axis scoring separating Media Hype (1–10) from Real Impact (1–10) with explanatory reasoning

## Usage

```python
from datasets import load_dataset

ds = load_dataset("viqus/data-drops", split="train")
print(ds[0])
```

Or load directly from JSONL:

```python
import json

records = []
with open("viqus_export.jsonl") as f:
    for line in f:
        records.append(json.loads(line))

# Filter high-impact stories
high_impact = [r for r in records if r["analysis_json"]["viqus_verdict"]["impact_score"] >= 8]
```

## Schema

| Field | Type | Description |
|---|---|---|
| `id` | `int` | Unique record identifier |
| `title` | `string` | Original article headline |
| `link` | `string` | Source URL |
| `source_name` | `string` | Publisher (e.g. "TechCrunch AI") |
| `date_published` | `ISO 8601` | Publication time |
| `sentiment` | `enum` | Positive / Neutral / Negative |
| `entities` | `json string` | [{name, type}] array |
| `keywords` | `json string` | Topic tags |
| `analysis_json.headline` | `string` | AI-refined title |
| `analysis_json.category` | `enum` | Viqus category |
| `analysis_json.key_points` | `string[]` | Key takeaways |
| `analysis_json.viqus_verdict.hype_score` | `int 1-10` | Media amplification |
| `analysis_json.viqus_verdict.impact_score` | `int 1-10` | Real-world significance |
| `analysis_json.viqus_verdict.title` | `string` | Verdict label |
| `analysis_json.viqus_verdict.ai_analysis` | `string` | Score reasoning |

## Releases

| Drop | Records | Period | Date |
|---|---|---|---|
| 001 | 2,063 | Aug 2025 – Feb 2026 | Feb 2026 |

## Use Cases

- **Hype vs Reality research** — study the gap between media amplification and actual impact
- **Sentiment analysis** — pre-labeled training data for media sentiment models
- **Entity tracking** — monitor company and technology mentions over time
- **Fine-tuning / RAG** — enriched context for AI news Q&A systems
- **Trend dashboards** — category and source distribution analysis

## Source

- **GitHub:** [github.com/viqus/data-drops](https://github.com/viqus/data-drops)
- **Documentation:** [viqus.ai/datadrops](https://viqus.ai/datadrops)
- **Archive:** [viqus.ai/datadrops/archive](https://viqus.ai/datadrops/archive)

## License

CC-BY 4.0 — free for any use with attribution.

**Attribution:** Data provided by [Viqus](https://viqus.ai).
