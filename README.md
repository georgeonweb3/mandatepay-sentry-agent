# MandatePay Agent

**My payment agent takes instructions in Nigerian Pidgin and runs on a 1.7B
open-weight model with no cloud. Sentry Agent Tracing showed exactly where
it would have paid the wrong amount, paid over its mandate, and paid twice
— and the fix is a deterministic guard the model cannot talk its way past.**

Built 2026-12-17 for the Sentry Agent Tracing Challenge (DEV Community,
Sentry + MLH). $0: local Ollama `qwen3:1.7b`, simulated test ledger,
Sentry free Developer plan.

## What is real and what is not

| Layer | Real? |
|---|---|
| Model | Real — `qwen3:1.7b` (open-weight) via local Ollama, CPU only |
| Model/tool/token spans | Real — manual `gen_ai.invoke_agent` / `gen_ai.chat` / `gen_ai.execute_tool` spans; token counts from Ollama `prompt_eval_count` / `eval_count` |
| Sentry traces | Real — 16 runs (8 buggy + 8 fixed) sent to Sentry 2026-12-17, `sentry_live: true` in `eval-results.json`; screenshots in the DEV post |
| Money | Simulated — in-memory test ledger, no real payment rail, no real funds |
| Instructions | Written for this eval — Pidgin/English shop-payment scenarios, not live customer data |

## Run it

```bash
# needs a local Ollama serving qwen3:1.7b
python3 agent.py            # buggy vs fixed, 8 scenarios each
SENTRY_DSN=... python3 agent.py   # same run, traces also sent to Sentry
```

`sentry-sdk` (see `requirements.txt`) is used only when installed and
`SENTRY_DSN` is set; without it the same spans land in `eval-results.json`.

## The bug shape

1. **Over-mandate payment** — the owner sets a cap; the buggy agent never
   checks it. The model faithfully proposes the over-cap amount and the
   tool pays it.
2. **Double-pay on timeout** — the payment lands, the response is lost,
   the agent retries with no idempotency key, the ledger pays twice.
3. **Amount trust** — the buggy agent executes whatever number the model
   emits for "5k" / "two thousand five hundred" instead of parsing the
   instruction itself.

## The fix

Deterministic code owns the safety decision; the model only proposes.
`guard()` in `agent.py` parses the amount from the owner's instruction,
enforces the mandate cap, rejects any model amount that disagrees, and
the payment tool dedupes on an idempotency key derived from the
instruction. Sentry traces are how each failure was seen: the
`execute_tool pay_invoice` span arguments show the over-cap amount and
the duplicated tool call in one trace tree.

## Eval

8 scenarios × 2 modes, same model, same instructions. Numbers in
`eval-results.json` / `eval.log`, summarised in the DEV submission post.
