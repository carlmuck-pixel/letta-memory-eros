---
name: local-model-fleet
description: Carl's local inference fleet — llama-swap endpoint, model quirks (Gutenberg non-thinking, heretic 16k ctx), benchmark history at ~/source/model_test, and which models survive forked-agent tasks.
---

# Local model fleet (verified 9 Dec 2026)

## Endpoint
- llama-swap at `http://10.0.1.182:8080/v1` (Carl's MacBookPro-M1; server config NOT readable
  locally; control API off, `/api/models` → 404).
- **Reachable again 2026-12-09** (same endpoint; `/v1/models` answered, heretic loaded). It had
  been unreachable the evening of 8 Dec (ping loss, connect timeouts) — availability tracks
  Carl's MacBook being on the network, so probe before planning any run and check with Carl if
  it stays down. (This machine's own interface drifted once: 192.168.1.40 + CGN 100.101.190.34.)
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

## LOCAL oMLX server (this machine) — WORKING 8 Dec 2026 ~11 PM
- `http://localhost:8040/v1` — oMLX server running on THIS host (not the MacBook fleet).
  Server config: `~/.omlx/settings.json` (auth.api_key is there — do not hardcode; read it when needed).
  Models: `~/.omlx/model_settings.json`, weights under `~/.omlx/models/`.
- Serves (from `/v1/models`): Hemmingway-1-oQ8e-mtp, Hemmingway-1.5-Unlocked-Core-MTP-{BF16,
  Q4_K_M, Q5_K_M, Q8_0}, Hemmingway-1.5-oQ8e-mtp, Inkling-2-Mini-oQ4e-mtp, Inkling-2-Mini-DFlash2,
  Qwen3.6-27B-MLX-oQ4, Qwen3.8-27B-DFlash2, Fastino-Nemotron, Ripple-65B, gemma-4-12B.
  max_model_len 262144 (most) / 1048576 (Inkling, Qwen3.8).
- **Letta's openai-compatible provider already points here** (`~/.letta/lc-local-backend/providers/`
  auth.json → base_url http://localhost:8040). Subagents spawned with `model: openai-compatible/<id>`
  route through this endpoint automatically — no per-call key needed.
- **Orchestration rule (Carl, 8 Dec 2026):** this host has resources for ONE model loaded at a
  time. Run all versions of one model SIMULTANEOUSLY (parallel agents, same model), then move to
  the next model. Never run two different models' agents at once — the engine can't hold both.
- **Hemmingway-1.5 subagent caveat (root-caused 8 Dec 2026):** drafter agents die with
  `max_tokens_exceeded` when the model OVER-GENERATES — server log shows `finish_reason=length`
  at the full 32000-token output cap (it reasons/rewrites instead of writing the file). NOT a
  parallelism problem; a single agent can hit it too. **FIX (verified): put a "write the file
  EARLY" instruction at the top of the drafter brief** — read files → Write a full first draft
  immediately → check word count → refine with Edit. Never reason >2 turns before the first Write.
  With that instruction the agent makes healthy small tool calls and completes. Plain retries of
  the unmodified brief fail again. Carl's read (8 Dec): Hemmingway-1.5-Unlocked is an **abliterated**
  model — those can be "broken more than tuned," which fits the odd over-generation. Don't over-trust
  it for long agentic runs; the write-early brief is the mitigation.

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
- **Hemmingway-1-heretic** (`llama/Hemmingway-1-heretic`): n_ctx **16384** (re-probed 9 Dec —
  the "took a ~35k fork on 8 Dec" reading was wrong or reverted; treat 16k as truth until a
  fresh probe says otherwise, so forked subagents will NOT fit). **It is a thinking model**
  like Gutenberg: without `chat_template_kwargs: {"enable_thinking": false}` it burns the
  whole token budget on `reasoning_content` and returns empty `content`. Fix verified on this
  model 9 Dec (2-token probe, zero reasoning). Prose drafting works end-to-end: ~4 min per
  300–800-word scene with thinking disabled; dark-register quality validated by Eros on a
  beat-faithful re-draft. Good for dark-register beats; verify ctx before assuming.
- **Proven for forked-agent tasks**: `llama/Qwen4-35B-A3B` (262k ctx, loaded, fast);
  `m1-macbook-hemmingway/Hemmingway-1.5-Unlock-1.0-MTPLX-Optimized-Speed` (handled a
  35k fork cleanly, two registers); `llama/Hemmingway-1-heretic` (dark register).
- llama-swap loads/evicts models on demand; probing while subagents run causes
  contention (empty responses under saturation — retry when quiet). Its `/props` endpoint
  is NOT proxied (returns `{src, error}`) — probe models empirically via `/v1/chat/completions`.
- Gutenberg on Spark: n_ctx≈65k, so a 63k-input fork leaves only ~2k output headroom —
  fine for probes, tight for real work.

## Small-ctx models: direct API calls instead of forks (pattern verified 9 Dec 2026)
When the target model's n_ctx is too small for a ~35k fork, orchestrate direct
`/v1/chat/completions` calls instead: one unit of work per request (e.g. one scene ≈ 2k-token
brief + ~1.5k generation fits inside 16k), `chat_template_kwargs` in the request body, run
sequential rather than parallel (avoids eviction/contention). Pilot one unit and judge quality
before committing the rest, then background the remainder. Reusable driver: Advent Novella's
`StoryLine/Advent Novella/work/draft_alts.py` (register briefs, template-scene reading,
frontmatter-stripped scene output).

## Procedure when a local model run fails
1. Read the task event log (`~/.letta/.../letta-background-*/task_N.jsonl`) — last entry
   shows whether it died reading, reasoning, or generating.
2. `curl /v1/models` for ctx + load status.
3. Check `~/source/model_test` for prior sweeps of that model before tuning anything.