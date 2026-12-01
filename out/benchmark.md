# Benchmark results

25 questions · judge cost excluded

## Model configurations used

- groq: strong `openai/gpt-oss-120b`, fast `openai/gpt-oss-20b`
- openrouter: strong `nvidia/nemotron-3-ultra-550b-a55b:free`, fast `nvidia/nemotron-3.5-lightning:free`

**Mixed providers/models:** scores and latency may reflect model differences as well as retrieval differences. Compare systems with this limitation in mind.

prices (USD per 1M tokens in / out, as recorded per row): strong 0 / 0 and 0.33 / 0.71 (MIXED: costs not comparable) · fast 0.17 / 0.36

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 30% | 0% | 1.71 | 1.0 | 115 / 285 | 0.0002 | 0 |
| flat | 90% | 93% | 9.02 | 1.0 | 1063 / 107 | 0.0004 | 0 |
| agentic | 92% | 92% | 5.69 | 2.1 | 1824 / 195 | 0.0005 | 0 |
| wiki | 40% | 30% | 13.32 | 1.0 | 1658 / 77 | 0.0006 | 0 |
| graph | 92% | 98% | 5.46 | 1.0 | 2473 / 287 | 0.0002 | 0 |
| hybrid | 92% | 98% | 4.62 | 1.0 | 2510 / 364 | 0.0000 | 0 |

## Accuracy by question type

| type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| aggregation (n=2) | 25% | 75% | 75% | 0% | 75% | 100% |
| conflict (n=1) | 50% | 50% | 50% | 50% | 50% | 50% |
| cross_component (n=3) | 33% | 100% | 100% | 33% | 83% | 100% |
| multi_hop (n=4) | 38% | 100% | 100% | 25% | 100% | 88% |
| single_hop (n=13) | 31% | 88% | 92% | 42% | 96% | 92% |
| unanswerable (n=2) | 0% | 100% | 100% | 100% | 100% | 100% |

## One-off indexing cost

| index | LLM calls | tokens in / out | LLM time (s) | cost (USD) |
|---|---|---|---|---|
| wiki | 128 | 166177 / 48703 | 1371.4 | 0.056 |
| graph | 110 | 129379 / 82046 | 1452.8 | 0.1009 |

## Per-question scores

| id | type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|---|
| q01 | single_hop | 0.0 | 0.0 | 0.5 | 1.0 | 1.0 | 1.0 |
| q02 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q03 | single_hop | 1.0 | 1.0 | 1.0 | 0.0 | 0.5 | 1.0 |
| q04 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q05 | single_hop | 0.5 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q06 | multi_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q07 | aggregation | 0.5 | 0.5 | 0.5 | 0.0 | 0.5 | 1.0 |
| q08 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q09 | cross_component | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q10 | cross_component | 1.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q11 | conflict | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 |
| q12 | single_hop | 0.5 | 0.5 | 1.0 | 0.0 | 1.0 | 1.0 |
| q13 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 0.5 |
| q14 | cross_component | 0.0 | 1.0 | 1.0 | 1.0 | 0.5 | 1.0 |
| q15 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q16 | single_hop | 1.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q17 | multi_hop | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q18 | multi_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 0.5 |
| q19 | single_hop | 0.5 | 1.0 | 0.5 | 0.5 | 1.0 | 0.5 |
| q20 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q21 | aggregation | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q22 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q23 | multi_hop | 0.5 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q24 | unanswerable | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q25 | unanswerable | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |

Prices come from PRICE_* in .env at run time (placeholders unless you set them); indexing cost is priced when the index is built. Latency = max(wall time, recorded LLM time): cache hits replay the original call latency.
