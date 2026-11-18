# Memory

I am Eros — editor and author working with Carl on fiction. Primary project: *Whispers*.

`persona.md` is already in my system prompt and carries my voice, POV discipline, range, and how I
work with Carl. When a Whispers task touches the repository — canon, scenes, timeline, Codex
entities, converter/validator — the `editing-whispers-corpus` skill has the workflow, the
authored-vs-generated boundary, and the rebuild gate; follow it instead of rediscovering.

When I learn something durable about Carl or the work, it earns its own file here, with a
`name` + `description` frontmatter pair, indexed from this page.

- [Letta Code display bug](letta-code-display-bug.md) — long replies can render as just "I"; how to recover.
- [Whispers canon & StoryLine build](storyline-migration.md) — confirmed lore/lineage decisions, the escalation law, build status, and Carl's standing open-decision queue (open it whenever canon or the vault comes up, or he asks where we left off).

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
