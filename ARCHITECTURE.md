# AgentX architecture note

AgentX Challenge 1: Anticipatory Commerce (Techfest, IIT Bombay 2026-27)

## Pipeline

<!-- figure:pipeline -->
```
word -> Parser -> one counted search -> local narrowing -> confidence >= 0.95 ? commit : wait
finish() -> re-parse the full request -> check the answer against every filter
```

## Parser

`agentx/parser.py` is rule-based and uses the standard library only. It re-reads the prefix on every word. Brands and sizes come from the catalogue; synonyms and English/Hindi number words are hand-written. The latest mention of a field wins, which resolves corrections. Fields that the next word may change ("two thousand…") are *pending* and are not used to commit.

## Retrieval

`agentx/agent.py` runs one counted search once the category is settled, using category plus any known brand and colour, with k = 200. Later words filter those results locally. A correction to a fetched filter triggers a new search. Largest dev result set: 89; mean: 23. If results may be capped, an exact search confirms uniqueness. `AGENTX_MAX_SEARCHES` limits early searches.

## Confidence

If some product meets the whole request, late constraints only narrow a unique match; a correction can overturn it. With one match, confidence is the smoothed dev rate, (right + 1) / (total + 2), for the situation.

Table: Confidence by situation when exactly one product fits

| Situation | Right on dev | Confidence |
|---|---|---|
| Mid-flow | 179/179 | 0.99 |
| Closing phrase started | 90/90 | 0.99 |
| Already corrected | 52/52 | 0.98 |
| Next word may qualify it | 114/123 | 0.92 |
| Just after a comma or full stop | 18/30 | 0.59 |

## Threshold and results

With share e of the request left, a commit breaks even near p = 1 / (1 + 0.6e). Dev commits average e = 0.13, giving 0.93; we chose 0.95 on dev for margin. At 0.90, dev has 9 wrong commits and scores 45.8. Scores by tag: plain 47.1, corrections 47.0, late constraints 43.2, Hindi–English 48.0.

Table: Results on the public dev set (300 requests)

| Metric | Baseline | AgentX |
|---|---|---|
| Accuracy | 0.527 | 1.000 |
| Wrong commits | 0 | 0 |
| Earliness | 0% | 11.0% (best possible 16.3%) |
| Searches per request | 1.53 | 1.04 |
| Score | 20.0 | 46.5 |


## Limits

Rules, rates and threshold were tuned on these 300 requests, so hidden-set results may be lower. Unfamiliar synonyms can be missed. A late budget that rules out every match makes an early commit wrong. Second corrections are not specially guarded against. The synthetic regression test (9 × 300 requests, score 47.4–48.3, 0 wrong commits) shares the parser's vocabulary and is not held out.
