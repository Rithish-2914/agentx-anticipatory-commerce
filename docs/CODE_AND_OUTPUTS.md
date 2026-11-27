# AgentX code and dev-set outputs

AgentX Challenge 1: Anticipatory Commerce · Techfest, IIT Bombay 2026-27

## Code repository

https://github.com/Rithish-2914/agentx-anticipatory-commerce

Pure Python, standard library only. The agent lives in `agentx/`, and `my_agent.py` is the entry point `evaluate.py` runs.

## Run it

```
python evaluate.py --agent my_agent.py
python demo/server.py
```

The first command scores the agent on the public dev set. The second starts the project website at http://localhost:8765 and the live demo at http://localhost:8765/demo, where you can type or speak your own request.

## Outputs on the public dev set

`dev_results.jsonl` in this folder (also at `runs/dev_results.jsonl` in the repository) holds the agent's output for all 300 dev requests.

Table: Overall results on the public dev set (300 requests)

| Metric | Baseline | AgentX |
| --- | --- | --- |
| Accuracy | 52.7% | 100% |
| Wrong commits | 0 | 0 |
| Earliness | 0% | 11.0% (best possible 16.3%) |
| Searches per request | 1.53 | 1.04 |
| Score | 20.0 | 46.5 |

Table: Score by request type

| Request type | Requests | Baseline | AgentX | Wrong commits |
| --- | --- | --- | --- | --- |
| Plain | 177 | 21.2 | 47.1 | 0 |
| Corrections | 55 | 17.8 | 47.0 | 0 |
| Late constraints | 50 | 16.7 | 43.2 | 0 |
| Hindi–English | 25 | 18.6 | 48.0 | 0 |

The agent was tuned on this set, so results on the hidden set may be lower.
