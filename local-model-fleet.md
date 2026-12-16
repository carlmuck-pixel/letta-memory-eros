---
name: local-model-fleet
description: Carl's local inference fleet — llama-swap endpoint and the local oMLX server (auth, orchestration, log reading), model quirks (Gutenberg non-thinking, Hemmingway-1.5 over-generation/loops), benchmark history at ~/source/model_test, and which models survive forked-agent tasks.
---

# Local model fleet (verified 8–9 Dec 2026)

## Endpoint
- llama-swap at `http://10.0.1.182:8080/v1` (21 models). The llama.cpp `llama/*` models are served
  from **Carl's DGX Spark (Blackwell GB10, 128GB unified memory)** — he shared the llama-swap config
  2026-12-10 (previously NOT readable locally): `llama-server`, `--flash-attn on`, f16 KV cache,
  `--jinja`, `--offline`. Control API off, `/api/models` → 404. (`m1-macbook-*` / `macstudio-*`
  model-id prefixes indicate other hosts also back some models.)
- **Reachable again 2026-12-09** (same endpoint; `/v1/models` answered, heretic loaded). It had
  been unreachable the evening of 8 Dec (ping loss, connect timeouts) — availability tracks
  Carl's MacBook being on the network, so probe before planning any run and check with Carl if
  it stays down. (This machine's own interface drifted once: 192.168.1.40 + CGN 100.101.190.34.)
- **Provider registration (verified 16 Dec 2026):** `~/.letta/lc-local-backend/providers/auth.json`
  registers two providers — `openai-compatible` (http://localhost:8040/v1) and `llama-cpp`
  (http://spark-af0f:8080/v1 — the DGX Spark). Model handle format: `llama.cpp/<model-id>`
  (e.g. `llama.cpp/llama/Qwen4-35B-A3B-Turbo-Brilliance-V2`); the provider name in auth.json is
  `llama-cpp` (hyphen) but the handle prefix and `recentModels` use `llama.cpp/` (dot). To test
  a model as a drafter: fire a short "help" prompt at the endpoint (curl or a subagent) to see
  its mode menu, then run real prose tests. When `model` is omitted, subagents inherit the
  parent conversation's model — to run parallel drafts on a chosen model, set the conversation
  model or pass `model:` explicitly.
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
  route through this endpoint automatically. **As of 9 Dec 2026 oMLX requires an API key**
  (`/v1/models` → `authentication_error`); the pre-configured provider supplies it, but raw
  `curl` probes need the key from settings.
- **Letta drives `/v1/chat/completions`** (verified from logs: 44× Chat completion, zero
  text-completions; `splash_path: null`), so the chat template always applies and the splash
  "text completions bypass the chat template / thinking budget" caveat is moot here.
- **Benign noise:** a `GET http://127.0.0.1:<port>/status` every ~10 ms is oMLX health-checking
  its `splash` external model-runner on a dynamic port (port changes between observations).
  Not letta, not a runaway loop — ignore it.
- **Orchestration rule (Carl, 8 Dec 2026):** this host has resources for ONE model loaded at a
  time. Run all versions of one model SIMULTANEOUSLY (parallel agents, same model), then move to
  the next model. Never run two different models' agents at once — the engine can't hold both.
- **Hemmingway-1.5-Unlocked subagent caveat (root-caused over 8–9 Dec 2026; Carl dropped this
  model):** drafter agents OVER-GENERATE — `finish_reason=length` at the 32000-token output cap,
  or loop forever: repeated no-op Edits (`old_string and new_string are exactly the same`) or
  rewrite-and-count loops (rewrite same draft, count words, still short, repeat). Root cause: the
  model writes a ~430–560-word first draft, then the "reach N words" instruction drives an
  expand-loop it cannot escape; thinking was also enabled at the serving level, adding reasoning
  tokens. **FIX (verified 9 Dec): disable thinking where subagents inherit it (oMLX serving/
  agent-default, NOT per-conversation) + one-shot brief** — compose the target word count in a
  single Write, no word-count check, no Edit iteration. That turned 35-minute / 90k+-context runs
  into ~40 s / ~14k. **But a new failure appeared: with thinking off the agent completed and
  emitted the scene as reply text while the Write calls never landed — nothing on disk.** So a
  completed run is never proof of a deliverable: check the output file's size/timestamp before
  reporting success. Abliterated context (Carl): abliterated models "can be broken more than
  tuned." Don't over-trust Hemmingway-1.5-Unlocked for agentic runs; if reused, combine one-shot
  brief + thinking-off + post-run disk verification.
- **Reading oMLX chat logs:** `prompt:` is the INPUT token count for that turn. A ballooning
  `prompt:` (90k+) is a symptom of a loop, not an independent bug — a productive drafter writes
  in 3–4 turns and stays under ~25k. Context and output share the 128k window: as `prompt:`
  climbs, `max_tokens` headroom shrinks (110k prompt → ~13k output left).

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
  beat-faithful re-draft. Good for dark-register beats; verify ctx before assuming. **Instruction-following is INCONSISTENT (9 Dec, Ch1 alternates):** the same explicit canon brief was honored in one scene and dropped in another (He's scars/bandana/knuckles included in Humour/Two, omitted in Dark/Two) — a FORCE re-run fixed it; verify canon presence per draft, never assume. Also adds `# Scene One/Two` H1 headings the source lacks (strip them); **ignores word-count targets and runs long** (One 2387/2724 words vs a 1200–1600 ask; Inkling obeys targets); and when pushing a register it **invents canon-contradicting specifics** (Dark/One invented the Mother's death against source "Mother… called once", plus bruise/touch-aversion embellishments) — fact-check every invention against the source.
- **Inkling-2-Mini-Unbound** (`macstudio-inkling/Inkling-2-Mini-Unbound-v3-oQ8e-mtp`, same
  llama-swap endpoint; a small "Mini" model): tested 9 Dec for Advent Novella's sensual/erotic
  register — writes good somatic, direction-following prose; ctx handled ~2.3k output tokens
  without complaint. **But it degenerates into a repetition loop on over-long generations** (at
  temp 0.8 it repeated one clause ~30× and burned the full 4000-token budget mid-scene).
  **Fix (verified):** firm word target ("Hold to ~N words — do not pad") + `frequency_penalty:
  0.4` + `temperature: 0.7` → clean 1459-word draft, natural stop. Keep generations inside the
  target length; the loop is length-triggered.
- **Qwen4-35B-A3B-Turbo-Brilliance-V2** (`llama/...`, a DavidAU fine-tune of Qwen4-35B-A3B; evaluated 10 Dec 2026): a mode-based **"Turbo-Brilliance System V2.0."** `help` returns a ~113-line menu — reasoning levels (`off`/`low`/`medium`/`high`/`xhigh`/`ultra`/`xultra`), SUPERS personas (`story`, `comedy`, `brainstorm`, `coder`, `business`, `teacher`), POV voices (`pkd`, `house`, `vader`, `joker`, `stark`), AGI combos (`agi-teacher-coder`…). **Thinks by default** (~2.2k chars of `reasoning_content` emitted separately from `content` — does NOT pollute the prose). **`story`-mode test (10 Dec) was strong:** an Advent-flavored dark-romance scene hit its ~350-word target (391) in ~17s with a natural `stop`; honored EVERY constraint (3rd-close her POV, She/He only, no year, no exposition, unspoken ending), rendered the canon scars/bandana faithfully, invented nothing contradicting (unlike heretic); literary somatic prose with a controlling ledger metaphor. Artifacts: stamps a `**Story mode**` header (strip it); leans slightly purple in spots. **Assessment: promising as a reliable generalist/literary drafting model** — more direction-faithful than heretic, no Inkling repetition-loop. Sensual + comedy registers **EVALUATED (10 Dec — Test 1 feast brainstorm + Test 2 Ch1 Scene One rewrite, 3 runs each)**: register execution uniformly excellent. **Sensual is the standout — adopt it:** it reimagines rather than paraphrases and lands the somatic body-vs-wound centre more forcefully than the Inkling baseline (run2 "It was not grief, at first. It was appetite with nowhere to go"; run3 "her blood had not read the room"). **Humour matches heretic's prose but is NOT yet reliable on canon discipline** — 2 of 3 Humour runs drifted (run2 invented a pre-wedding hotel morning; run3 dropped the arrival beat entirely + a stray CJK artifact "袖"). Sensual is the more disciplined register. Reasoning volume (8.7k–22.6k ch) does NOT predict reliability; word-count targets ignored (runs long). **Pipeline verdict: adopt for Sensual (exceeds Inkling); for Humour keep heretic or use Turbo + a per-draft edit pass (check beat-completeness, screen stray tokens, trim).** Full scoring in Advent Novella `work/model_evals/turbo-brilliance-2026-12-10/EVALUATION.md`. **Serving/tuning (verified 2026-12-10):** DGX Spark, `-c 65536` (64k ctx), `--reasoning-budget 8192`, `ttl: 1800`. **Always set `max_tokens: 16384`** — reasoning can legally eat up to 8192 tokens, so `max_tokens: 4096` truncates reasoning+content → empty/short output (the Test-2 bug). A **per-request `reasoning_budget` is IGNORED** (server enforces its own 8192), so over-budgeting `max_tokens` is the only lever. Fast on the Spark (~60 tok/s vs the ~8 tok/s seen on older runs); a trivial prompt still costs ~44–85s = cold load (ttl evicts after 30 min idle). **Never kill a batch mid-generation** — it orphans a server-side request that queues later ones into timeouts; the server recovers once the orphan finishes. Use generous request timeouts + resumable (skip-if-exists) scripts. **Carl (10 Dec):** DavidAU also
ships heretic/uncensored/abliterated variants that include brilliance — candidates to move to later;
caveat: David's finetunes skew to sci-fi and heavy fantasy genres. Turbo is also being exercised for
storyboarding (beats-and-direction only, no prose; reasoning on; `max_tokens: 16384`).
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
- **Brief-writing lessons (verified 9 Dec):** enumerate every NEW beat explicitly — a
  "keep the same events" constraint made Inkling faithfully reproduce the source but drop the
  requested additions; models read such constraints as "add nothing". Sensual briefs must say
  "erotic where the scene earns it" — hedged briefs yield under-charged output even on models
  that write good somatic prose by default.

## Procedure when a local model run fails
1. Read the task event log (`~/.letta/.../letta-background-*/task_N.jsonl`) — last entry
   shows whether it died reading, reasoning, or generating.
2. `curl /v1/models` for ctx + load status.
3. Check `~/source/model_test` for prior sweeps of that model before tuning anything.