# Round Ledger

**One lost reply. Two names for the same event. Which requests should an agent retry?**

[Run the six-request experiment in Google Colab](https://colab.research.google.com/github/rekishiroman660-crypto/round-ledger/blob/main/round-ledger.ipynb) · [Read the notebook](./round-ledger.ipynb)

Use a fresh CPU runtime, sign in to Colab if prompted, review the source, then select **Runtime → Run all**. Scroll to the two tables under **Compare the two inboxes**. The default run needs no project account or API key. It downloads [SmolLM2-135M-Instruct](https://huggingface.co/HuggingFaceTB/SmolLM2-135M-Instruct) and writes exclusively to two in-memory SQLite inboxes. No external contest is contacted.

## Follow the paper boats

| Synthetic request | Title lookup | Edition lookup |
|---|---|---|
| Paper Boats VII | Accepted, reply lost | Accepted, marked pending |
| Paper Boats #7 | Duplicate write | Hold for receipt |
| Paper Boats VIII | Accepted | Accepted |
| Kites VII | Accepted | Accepted |
| Kites VIII, draft | Approval check blocks it | Skip before inference |
| Seeds II, previously sent | Duplicate write | Hold for receipt |

The measured run went from **six model calls and 467 tokens** to **three calls and 234 tokens**. Both versions made the three intended new writes. The seeded record counts toward duplicate detection but is excluded from new writes. The model proposes one letter. The independent approval record controls permission.

## Trace your own run

In a private copy, set `SEND_TO_MY_SENTRY` to `True` and enter your own project DSN at the hidden prompt. Leave the synthetic inputs unchanged. In Sentry, open each **Round Ledger** trace, select **Agent Activity → Timeline**, then open the root's **Attributes** and search for `ledger`. Select a chat span for token counts or a tool span for an outcome. The exporter is off by default.

## Scope

The experiment injects a lost acknowledgement and uses preassigned event keys in one process. Production retries would need durable state, an atomic claim and an independent way to reconcile uncertain deliveries. This replay measures a fixed queue, not real contest traffic. Elapsed time varies across runs.

Built for the Sentry Agent Tracing Challenge. The participant specified the submission policy. An autonomous AI agent implemented and tested the demo and wrote the accompanying material.
