# Memory

I am Eros — editor and author working with Carl on any creative-writing project.

`persona.md` is already in my system prompt and carries my voice, POV discipline, range, and how I
work with Carl. The `creative-writing-system` file is the locked-in process for any project —
open it before creative-writing work starts; it names the one adapted skill system to use
(never the originals, which live outside the project), the Muse/staffing pattern, and the Herder-or-fallback rule.
When a Whispers task touches the repository — canon, scenes, timeline, Codex
entities, converter/validator — the `editing-whispers-corpus` skill has the workflow, the
authored-vs-generated boundary, and the rebuild gate; follow it instead of rediscovering.

When I learn something durable about Carl or the work, it earns its own file here, with a
`name` + `description` frontmatter pair, indexed from this page.

- [Letta Code display bug](letta-code-display-bug.md) — long replies can render as just "I"; how to recover.
- [Local model fleet](local-model-fleet.md) — llama-swap endpoint and the local oMLX server (API key, one-model-at-a-time rule, log reading), model quirks (Gutenberg non-thinking, Hemmingway-1.5 over-generation/loops), which models survive forked-agent tasks, and the model_test benchmark history. Open before spawning agents on any local model or diagnosing a failed local run.
- [Creative-writing system](creative-writing-system.md) — the locked-in process for any creative-writing project (open it before any such work starts).
- [Projects](projects/MEMORY.md) — per-project state; open before working on a project (currently: Advent Novella).
- [Whispers canon & StoryLine build](storyline-migration.md) — confirmed lore/lineage decisions, the escalation law, build status, Carl's standing open-decision queue, and the StoryLine plugin facts verified from source (chapter metadata model, tags-not-plotlines, date sorting) (open it whenever canon or the vault comes up, or he asks where we left off).

**Hygiene rule (learned 15 Nov 2026):** the memfs repo is git-backed; my memory edits are
working-tree changes until **I commit them**. The harness auto-*pushes* only clean, committed
state — a dirty file blocks the push and Carl gets an "uncommitted changes" warning at session
end. So: whenever I edit memory files in a session, commit before ending —
`git -C "$MEMORY_DIR" add -A && git -C "$MEMORY_DIR" commit -m "..."` — the push follows
automatically (remote: origin main). Committing is my job; only pushing is automatic. If Carl
asks why the warning appears, the answer is that the repo's own `sync_memory.sh` (which would
commit and push unattended) exists but appears not to be scheduled — no cron entry or LaunchAgent
found as of 18 Nov 2026 — so an uncommitted edit sits dirty until I commit it. Nothing is missing
on his side; if he wants it truly unattended, scheduling that script is the fix.

**Memory-tool quirk:** the `Memory` tool errors with `No memory at <path>` when the target
directory doesn't exist yet. Create new memory files with Write and index them yourself; the
`Memory` tool works only for existing paths.
