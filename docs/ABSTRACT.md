# AgentX Abstract: Anticipatory Commerce Agent

Techfest, IIT Bombay 2026-27 · AgentX Challenge 1

## Impact

Today's shopping assistants wait for the full request, then search. AgentX reads each word as it arrives and shows a product once it is confident enough. On the 300-request public dev set it commits with 11.0% of the request still to come on average (best possible 16.3%), with 100% final accuracy and zero wrong commits. For a store, results appear sooner, and shoppers are less likely to see a wrong product.

## Innovation

If some product meets the whole request, a late constraint can only narrow a unique match. Only a correction can overturn it. So the commit decision becomes: is a correction coming?

- **Pending-aware parsing.** Every word re-reads the prefix and marks values that may still change: "two thousand…" could become 2,500. Pending values never trigger a commit.
- **Situation-based confidence.** Once one product fits, confidence is how often that product was right in the same situation on dev: 0.99 mid-flow, 0.59 just after a comma or full stop. The score weights give a break-even near 0.93; we chose 0.95 on dev for margin.
- **One search, local narrowing.** A search runs once the category is clear. Later words filter those results locally, with a new search only if a correction invalidates them.

## Build summary

AgentX is pure Python with no dependencies: an incremental parser, a retrieval layer and a confidence-based commit policy. It handles synonyms, English and Hindi numbers, Hindi–English requests, corrections and late constraints. The final answer is checked against the full request.

Table: Results on the public dev set (300 requests)

| Metric | Baseline | AgentX |
| --- | --- | --- |
| Accuracy | 52.7% | 100% |
| Wrong commits | 0 | 0 |
| Earliness | 0% | 11.0% |
| Searches per request | 1.53 | 1.04 |
| Score | 20.0 | 46.5 |

The agent was tuned on this set, so hidden-set results may be lower. A synthetic regression test of 2,700 requests scored 47.4–48.3 per 300-request run with zero wrong commits, but it shares vocabulary with the parser and does not measure unseen wording.

## Cost estimate

There are no LLM calls or paid services. With local search, 1,000 requests took 2.2–2.7 CPU-seconds on a laptop. Search averages 1.04 calls per request, 32% fewer than the baseline, and a configurable budget limits early searches. With a hosted search service, expect about 1,040 calls per 1,000 requests, plus that service's fees and network latency.

Code: https://github.com/Rithish-2914/agentx-anticipatory-commerce
