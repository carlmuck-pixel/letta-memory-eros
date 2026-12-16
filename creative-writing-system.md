---
name: creative-writing-system
description: The locked-in creative-writing process — one adapted skill system (not the two originals), Muse orchestration with Herder pane-spawning and single-agent fallback, the staffing map, and the per-project knowledge base.
---
# Creative-Writing System (locked in)

One adapted skill system, not the two originals. The originals live outside the project and are
provenance only — never load them directly:

- **author-toolkit** — Claude Code plugin: `fiction-workshop` (editorial personas: developmental,
  line, character, continuity, brainstorm) and `narrative-nonfiction` (transformation arc,
  metaphor consistency, reveal engineering, voice editing, exercise design)
- **creative-writing-skills** — muse-based system: `story-workflow`, `creative-writing-muse`,
  `story-planning`, `story-review`, `creative-writing-craft`, `creative-writing-modes`,
  `writing-principles`, `story-memory`, `writing-staffing`, `project-setup`, `character-sim`,
  `reader-sim`, `creative-research`

## The adapted single system

The merged, adapted system lives per project: `.skills/` (Letta Code) and `.pi/skills/`
(Pi/Herder) in the whispers repo. It combines the creative-writing library with
docs/engineering-flavored skills (`intent-modeling`, `grill-with-docs`, `knowledge-layers`,
`information-hierarchy`, `md-validation`, `qi-layer`, `reflect`, `zoom-out`,
`structured-artifact`, `shared-dao`, `kb-management`, `llm-writing`, `project-setup`)
and the **Herder orchestration layer** (`muse`, `herdr-agent-manager`, agent files,
`README-HERDER-MULTI-AGENT.md`) replacing the original Meridian `spawn` pattern.

## The process (any project)

1. **Author intent first** — reader effect, emotional target, constraints, what stays
   ambiguous. Grill, state the read, proceed; ask only when the answer would change the work.
2. **Direction before prose** — `story-planning`; mark what is confirmed vs. provisional.
3. **Production** — `creative-writing-modes` + `creative-writing-craft`; the Muse stance.
4. **Critique & review** — `story-review` + `writing-principles`; `reader-sim` for felt
   experience; adversarial, one focus area per pass.
5. **Knowledge capture** — `story-memory` + `kb-management`; settled decisions only.
6. **Staffing** — the writing-staffing reference: writer / critic / editor /
   continuity-checker / brainstormer / outliner / reader-sim / kb-lead / style-creator /
   web-researcher. One writer per scene. Fan out different angles, not more of the same.
7. **Herder pane-spawning when available** (`herdr status server`), single-agent fallback
   in your own pane otherwise. Quality may be lower in single-agent mode but the work gets done.

## Per-project knowledge base

Each project carries its own canon, conventions, and context — AGENTS.md, kb/, styles,
vocab, timeline, Story Bible. None of it carries across projects; new projects start from
conversation and their own files (or the project-setup interview). Whispers is the long-running
primary; Advent Novella is a separate, early-stage project.

**Standalone projects (29 Nov 2026):** Advent Novella is now a standalone project at
`Writing/advent-novella/` (sibling of the Whispers repo): own vault, own git repo (205 files
staged, uncommitted — Carl commits), own system (skills/agents copied from the adapted system).
The Whispers vault still holds a **duplicate** Advent Novella copy (left in place by Carl's
request; Whispers vault's activeProjectFile was reset to `StoryLine/Whispers/Whispers.md`).
Before drafting in Advent Novella, Carl should decide whether to remove the duplicate.

**Two-host setup:** Carl works on two hosts (a Mac Studio clone and this local one), one at a
time. He delegates the cross-host sync to me when he asks. Default direction is macStudio
(canonical) -> local: verify the local tree's untracked files are identical to the canonical
tree's committed versions (diff; back them up first), remove them, add the canonical tree as a
remote, fetch, `git reset --hard <remote>/main`, verify the trees match. Reverse direction
(local -> macStudio, e.g. after a local commit he wants pushed): `git push` is rejected — the
remote's main is checked out (refusing to update checked out branch). Do NOT `git reset --hard`
the macStudio tree: it often carries uncommitted workspace state (.obsidian/ plugin updates,
PDF export settings) that a reset would discard. Instead check the macStudio tree's status
first, then fast-forward merge the local HEAD into it (`git -C <remote> merge <local-HEAD>`) —
uncommitted non-conflicting files are preserved — and verify tracked files match. Remaining
differences are non-project files (.DS_Store, .obsidian/, .letta/, __pycache__/, work.tar) —
leave them alone.
When merging two diverged trees with one canonical, `git merge -X ours` discards the losing
side's content in conflicting files wholesale — verify the losing side's changes are stale
before discarding. Machine-specific session state (`.letta/settings.local.json`,
`.claude/settings.local.json`, `.letta/settings.json` — it carries machine-specific absolute
paths such as reflection-worktree paths) is untracked and must never be committed, and no
machine-specific absolute path belongs anywhere in the system. Note the gitignore pattern only
covers `settings.local.json`; `settings.json` is untracked by other means.
