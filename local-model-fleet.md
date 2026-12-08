---
name: local-model-fleet
description: Carl's local inference fleet — llama-swap endpoint, model quirks (Gutenberg non-thinking, heretic 16k ctx), benchmark history at ~/source/model_test, and which models survive forked-agent tasks.
---

# Local model fleet (verified 8 Dec 2026)

## Endpoint
- llama-swap at `http://10.0.1.182:8080/v1` (Carl's MacBookPro-M1; this machine is 10.0.1.195 —
  server config NOT readable locally; control API off, `/api/models` → 404).
- Letta discovers these models live from the endpoint (no local registration file).
  `reasoning_levels: ["none"]` and `context_window_limit: 128000` in `letta model list` are
  fallback defaults, NOT capability reports.
- Conversation `model_settings`: `max_tokens: 32000`, `context_window_limit: 128000`.
- Forked subagents inherit ~35k tokens of conversation context — any model served with n_ctx
  below ~48k cannot take a fork at all (hard 400 `exceed_context_size_error`).

## Benchmark history — `~/source/model_test/`
- `run_model_sweeps.py`, `new-arena.py`, `resumable.py`: sweep scripts; send
  `reasoning_budget` + `reasoning_effort` in the request extra-body, read
  `choice.message.reasoning_content`.
- Results: `model_test-2/benchmark_results_active/<host>_<model>/temp_*_effort_*_run_N.md`
  plus `00_model_summary.md`.

## Model quirks (verified)
- **Gutenberg** (`llama/nbeerbower_Gemma4-Gutenberg-31B-Heretic`, bartowski Q6_K_L):
  NON-thinking model. Carl's Ollama sweep 400'd on effort low/medium/xhigh
  ("does not support thinking"); only `effort: none` worked (9/9 runs, good prose,
  temps 0.7/0.85/1.0). The llama-swap deployment nonetheless EMITS reasoning tokens
  (probe "Say OK": 50 completion tokens, empty content) → agentic runs die on
  `max_tokens_exceeded` (thinking eats the 32k budget). Verdict: unusable via
  llama-swap until its server-side template/flags are fixed — and the fix is a
  thinking-free template, NOT "reasoning low". Carl's benchmark is the authority.
- **Hemmingway-1-heretic** (`llama/Hemmingway-1-heretic`): served n_ctx=16384 — too
  small for forked conversations. Needs n_ctx ≥48k in the llama-swap config before use.
- **Proven for forked-agent tasks**: `llama/Qwen4-35B-A3B` (262k ctx, loaded, fast);
  `m1-macbook-hemmingway/Hemmingway-1.5-Unlock-1.0-MTPLX-Optimized-Speed` (handled a
  35k fork cleanly, two registers).
- llama-swap loads/evicts models on demand; probing while subagents run causes
  contention (empty responses under saturation — retry when quiet).

## Procedure when a local model run fails
1. Read the task event log (`~/.letta/.../letta-background-*/task_N.jsonl`) — last entry
   shows whether it died reading, reasoning, or generating.
2. `curl /v1/models` for ctx + load status.
3. Check `~/source/model_test` for prior sweeps of that model before tuning anything.