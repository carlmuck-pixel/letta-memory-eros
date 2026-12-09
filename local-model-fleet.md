---
name: local-model-fleet
description: Carl's local inference fleet — llama-swap endpoint, model quirks (Gutenberg non-thinking, heretic 16k ctx), benchmark history at ~/source/model_test, and which models survive forked-agent tasks.
---

# Local model fleet (verified 8 Dec 2026)

## Endpoint
- llama-swap at `http://10.0.1.182:8080/v1` (Carl's MacBookPro-M1; this machine is 10.0.1.195 —
  server config NOT readable locally; control API off, `/api/models` → 404).
- **UNREACHABLE as of 2026-12-08 ~10:45 PM EST** (Carl's experiment request): ping 100% loss,
  connect timeout (HTTP 000), no local fallback endpoints (LM Studio/llama.cpp/ollama all refused).
  Local interface now shows **192.168.1.40** (memory said 10.0.1.195) + a CGN address 100.101.190.34 —
  network/machine changed since this was verified. Verify the MacBook is on the network before
  assuming the fleet is up; check with Carl if it stays down.
- Letta discovers these models live from the endpoint (no local registration file).
  `reasoning_levels: ["none"]` and `context_window_limit: 128000` in `letta model list` are
  fallback defaults, NOT capability reports.
- Conversation `model_settings`: `max_tokens: 32000`, `context_window_limit: 128000`.
- Forked subagents inherit ~35k tokens of conversation context — any model served with n_ctx
  below ~48k cannot take a fork at all (hard 400 `exceed_context_size_error`).
- The forked prompt itself is capped at **2000 characters**. The fork already carries the
  conversation, so send only the go, what done looks like, and what to read — not background.
- Carl's preference (8 Dec 2026): spawn agents on the openai-compatible fleet, **Hemmingway
  preferred**; working register mapping — Hemmingway 1.5 for humour, Hemmingway-1-heretic for
  dark, Gutenberg for sensual/somatic (uncensored fine-tune).

## Benchmark history — `~/source/model_test/`
- `run_model_sweeps.py`, `new-arena.py`, `resumable.py`: sweep scripts; send
  `reasoning_budget` + `reasoning_effort` in the request extra-body, read
  `choice.message.reasoning_content`.
- Results: `model_test-2/benchmark_results_active/<host>_<model>/temp_*_effort_*_run_N.md`
  plus `00_model_summary.md`.

## Model quirks (verified)
- **Gutenberg** (`llama/nbeerbower_Gemma4-Gutenberg-31B-Heretic`, Spark/DGX, Q8_0;
  also `m1-macbook-gutenberg/Gemma4-Gutenberg-31B-Heretic-mlx-8Bit` on oMLX — untested):
  NON-thinking model (Carl's Ollama sweep 400'd on effort low/medium/xhigh; only
  `none` worked, 9/9 clean). The Spark's llama-swap entry serves it with `--jinja`
  and the GGUF's embedded thinking template → it EMITS reasoning and dies on
  `max_tokens_exceeded`. **FIX (verified 8 Dec):** `chat_template_kwargs:
  {"enable_thinking": false}` — probe returned "OK" in 2 tokens, zero reasoning;
  end-to-end on a 63k-token fork: 6 output tokens, stop. The harness DOES forward
  `chat_template_kwargs` from conversation `model_settings`. The kwarg name `thinking`
  (without enable_) is ignored. Remaining wiring question: subagents get agent-DEFAULT
  model_settings, so per-conversation fixes don't reach them; options are agent-default
  (smears kwarg to all models — risky if Qwen4/oMLX templates honor enable_thinking),
  Carl's server-side `--chat-template` override (cleanest), or the oMLX copy if its
  template is thinking-free. Spark entry also has `ttl: 1800` (evicts after 30 min
  idle → first request pays a reload; this caused earlier probe "timeouts").
- **Hemmingway-1-heretic** (`llama/Hemmingway-1-heretic`): was served n_ctx=16384 (too small
  for forks), but took a ~35k fork cleanly on 8 Dec 2026 — Carl likely raised its n_ctx.
  Good for dark-register beats; verify ctx before assuming.
- **Proven for forked-agent tasks**: `llama/Qwen4-35B-A3B` (262k ctx, loaded, fast);
  `m1-macbook-hemmingway/Hemmingway-1.5-Unlock-1.0-MTPLX-Optimized-Speed` (handled a
  35k fork cleanly, two registers); `llama/Hemmingway-1-heretic` (dark register).
- llama-swap loads/evicts models on demand; probing while subagents run causes
  contention (empty responses under saturation — retry when quiet). Its `/props` endpoint
  is NOT proxied (returns `{src, error}`) — probe models empirically via `/v1/chat/completions`.
- Gutenberg on Spark: n_ctx≈65k, so a 63k-input fork leaves only ~2k output headroom —
  fine for probes, tight for real work.

## Procedure when a local model run fails
1. Read the task event log (`~/.letta/.../letta-background-*/task_N.jsonl`) — last entry
   shows whether it died reading, reasoning, or generating.
2. `curl /v1/models` for ctx + load status.
3. Check `~/source/model_test` for prior sweeps of that model before tuning anything.