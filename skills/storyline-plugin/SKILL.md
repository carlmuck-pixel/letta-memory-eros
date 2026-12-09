---
name: storyline-plugin
description: Teaches how to work with the StoryLine Obsidian plugin — creating and editing scenes, timeline, Codex entities, and project files, plus where brainstorming directions persist. Use when adding, editing, or validating scenes, codex entries, or project structure in any StoryLine-managed vault (any vault).
---

# StoryLine plugin — working with the vault

The StoryLine plugin turns an Obsidian vault into a book-planning and writing tool: Board,
Timeline, Plotgrid, Plotlines, Manuscript, Characters, Locations, Codex Hub, Stats, Navigator.
Source material: the StoryLine plugin's own docs — HELP.md, README.md, `models/`,
`services/` — wherever Carl points it (it lives outside the project). Consult it before
inventing formats.

## How projects are discovered (never hardcode paths)

- The plugin scans `storyLineRoot` (default `StoryLine`) recursively for files with
  `type: storyline` frontmatter, skipping `System/`, `Scenes/`, `Characters/`, `Locations/`.
- Project folder = the **parent folder of the project file**. Two layouts work:
  nested (`StoryLine/<Title>/<Title>.md` → base = `StoryLine/<Title>`) or sibling
  (`StoryLine/<Title>.md` with `StoryLine/<Title>/` alongside). Use whichever layout the
  project already uses; nested is the convention used here.
- Everything derives from that base:
  - `Scenes/` — scene files (subfolder `Scenes/Act N/` is allowed; Convert-to-scene uses it)
  - `Codex/Characters/`, `Codex/Locations/`, `Codex/Items/`, … — entities; folder capitalized,
    frontmatter `type:` is the lowercase category (`character`, `location`, `item`, `world`, …)
  - `System/` — plugin-managed JSON (never hand-edit)
  - `Notes/` — project-level notes (outlines, beat sheets, corkboard notes, project reference)
  - `SceneNotes/` — per-scene notes, one file per scene (`notesFile` frontmatter points at one)
  - `Archive/` — archived scenes (the plugin moves them; do not move by hand)
  - `Research/` — research posts
  - `Exports/` — export output
- The active project is a vault-level setting in `.obsidian/plugins/storyline/data.json`
  (`activeProjectFile`). Machine-specific and gitignored — never hand-edit.
- **Never regenerate `bookId`** — it is the stable identity of the project.
- Backward compatibility: projects with Characters/Locations at the vault root (outside
  `Codex/`) still work.

## File types and their frontmatter

### Project file (`StoryLine/<Title>/<Title>.md`)

```yaml
type: storyline
title: <Project Title>
created: <YYYY-MM-DD>
language: en          # BCP-47; affects word counts, readability, export
acts: [1, 2, 3]                   # numbers of the acts defined (bare number = only that act)
chapters: [1, 2, ...]             # numbers of the chapters defined
actLabels: { 1: "Act 1 — Opening" }     # optional map: act → label (NOT a list)
chapterLabels: { 1: "Opening Image" }   # optional map: chapter → label (NOT a list)
chapterWordGoals: { 1: 5000 }     # optional map: chapter → target word count
actDescriptions: { 1: "..." }     # optional map: act → description
chapterDescriptions: { 1: "..." } # optional map: chapter → description
filterPresets:                   # optional saved filters, shared across views
  - name: Act 1
    filters: { act: 1 }
bookId: <stable UUID — never regenerate>
```
The plugin parses `acts`/`chapters` via a tolerant normalizer (array, single number, or
comma/range string); `actLabels`/`chapterLabels`/`chapterWordGoals`/`actDescriptions`/
`chapterDescriptions` are always number→value maps.
Body: the project's description/summary — **this is where durable brainstorming directions
go** (see "Persistence" below). Prose, not frontmatter.

### Scene file (`Scenes/NN-MM <Title>.md`)

Naming is a house convention (not plugin-enforced): `NN-MM Title.md`, NN = chapter number,
MM = scene number within the chapter (e.g. `01-01 The Beginning.md`).
Do NOT run the plugin's **Synchronize scene filenames from metadata** command in a
chapter-sequence vault — it rewrites filenames as `<act>-<sequence> Title.md` (act prefix,
reading-order sequence), which silently destroys the chapter-sequence convention. If a vault
follows chapter-sequence naming, rename by hand (`git mv` for tracked files, plain `mv` for
untracked); the frontmatter (`act`/`chapter`/`sequence`) is what the plugin reads.

Frontmatter (verified against the plugin's `models/Scene.ts` and HELP.md):

| Field | Description | Example |
|-------|-------------|---------|
| `type` | `scene` | `scene` |
| `title` | Scene title | `The Chase` |
| `scene_id` | Stable id; keep in sync with the filename | `1.1` |
| `act` / `chapter` | Act / chapter numbers | `1` / `1` |
| `sequence` | Reading order (as written) | `14` |
| `chronologicalOrder` | In-story order (non-linear) | `8` |
| `pov` | POV character (wikilink preferred) | `[[Anna]]` |
| `characters` | Characters present (wikilinks) | `[[Anna]]`, `[[Erik]]` |
| `location` | Setting (wikilink) | `[[Castle]]` |
| `status` | `idea` → `outlined` → `draft` → `written` → `revised` → `final` | `draft` |
| `storyDate` | Date in the story | `2026-02-17` or `Day 3` |
| `storyTime` | Time in the story | `14:00` or `evening` |
| `timeline_mode` | See below | `flashback` |
| `timeline_strand` | Required for `parallel` / `frame` | `1985` |
| `tags` | Plotlines / themes (plotlines view tracks these) | `[romance, betrayal]` |
| `synopsis` | One-line planning sketch | `Anna must escape` |
| `subtitle` | Optional line below the title | `Three years later` |
| `conflict` | Main conflict | `Anna must escape` |
| `emotion` | Emotional tone | `tense` |
| `intensity` | Arc intensity -10 (setback) to +10 (breakthrough) | `7` |
| `notes` | Editorial notes (not manuscript text) | `Needs more tension` |
| `wordcount` / `target_wordcount` | Auto / target | `1200` / `800` |
| `color` | Custom card background (hex) | `#FF6B6B` |
| `codexLinks` | Linked Codex entries per category | `{ items: ["Sword"] }` |
| `setup_scenes` / `payoff_scenes` | Scene refs (titles or wikilinks) | `[[Scene 10]]` |
| `inactive` | `true` = parked, hidden from views | `true` |
| `arcPoint` | `true` = arc milestone (stub scenes OK) | `true` |
| `beatsheet` | Beat-sheet template name | `save-the-cat` |
| `created` / `modified` | Dates | `2026-11-29` |

**Stub scenes** (un-drafted, beat-level) — the vault's house pattern:

- Frontmatter: `type: scene`, `title`, `id` (fresh UUID — never reuse), `status: idea`,
  `created`, `act`, `chapter`, `sequence`, `pov` (wikilink), `storyDate`, `storyTime`, `tags`
  — **no** `wordcount`/`charcount`/`modified` (those belong to drafted scenes) and no
  `characters` list until the scene is drafted.
- Body: the beat content — a short sketch of the scene's moves (what happens, what is
  withheld, what it sets up), using `[[wikilinks]]` for characters and locations. This is
  the planning content that grows into prose.
- `storyDate` is the internal story date (the vault's story year, not the calendar year);
  `storyTime` is the story-time of the scene (e.g. `Evening`).
- Tags follow the vault's plotline/theme vocabulary (e.g. `[Romance, Cottage, Her-Interior]`).

Body: planning sketch or prose. Use `[[wikilinks]]` for characters and locations — the
plugin detects them for the Codex Hub, Relationship Map, and Story Graph.

**Wikilink conventions:**
- Wikilinks point at files, never at concepts — `[[Five - Notes]]`, not `[[Five - Notes.md]]`
  (no `.md` extension), and never a wikilink to something that is not a file (a book title, a
  concept, a phrase). Non-file references use plain text or italics.
- Validate before declaring done: parse the frontmatter, resolve every `notesFile:` path, and
  check every wikilink against the vault's actual files (a short script — no Obsidian required).
  A broken or extension-suffixed link reads fine in a listing and silently fails in the vault.

**Status progression:** `idea` → `outlined` → `draft` → `written` → `revised` → `final`
(custom statuses can be added in Settings; those may be added as `status: <custom>`).

**Timeline modes** (non-linear narratives): `linear` (default), `flashback`,
`flash_forward`, `parallel` + `timeline_strand`, `frame` + `timeline_strand`,
`simultaneous`, `timeskip`, `dream`, `mythic`, `circular`. Modes suppress false
plot-hole warnings and add visual badges — see HELP.md for the exact validation effects.

**Arc Points** — a scene with `arcPoint: true` marks an arc milestone (stub scenes are
fine; the flag persists as the scene grows into prose). Pair with a plotline
(e.g. `_CharacterName`) to identify the arc it belongs to.

**Reading order vs chronological order:** `sequence` = reading order;
`chronologicalOrder` = in-story order. Timeline View shows both badges and can toggle
between them. For non-linear stories, set both.

### Codex entity (`Codex/<Category>/<Name>.md`)

```yaml
type: character        # or location | world | item | faction | … (folder capitalized)
name: <Name>
created: <YYYY-MM-DD>
modified: <YYYY-MM-DD>
```
Body: prose.

**Character fields** (HELP.md): `nickname`, `aliases`, `age`, `role`,
`occupation`, `residency`, `locations`, `family`, `relations` (list of `category` / `type` /
`target` / `note`), `appearance`, `style`, `quirks`, `personality`, `internalMotivation`,
`externalMotivation`, `strengths`, `flaws`, `fears`, `belief`, `misbelief`,
`formativeMemories`, `accomplishments`, `secrets`, `startingPoint`, `goal`, `expectedChange`,
`habits`, `props`, `custom` (free-form nested dict). Body: Dossier (voice/arc/bonds) +
Sources.

**Location/world fields**: `description`, `geography`, `culture`, `politics`,
`magicTechnology`, `beliefs`, `economy`, `history`, `locationType`. Worlds use
`type: world`. Body: prose + Sources.

**Items/factions/etc.** (custom categories): `type`, `name`, `description`, plus any custom
fields (`subtype`, `aliases`, …). Custom categories are added via the Codex toolbar, not
by hand.

**Linking & matching** (Codex entries): `aliases` (comma/newline) make plain-text mentions
link; `type` is a sub-type label badge; `caseSensitive` toggle; `excludeTerms` suppress
specific matches. Link Scanner applies these when scanning scene bodies. Characters and
Locations use the `nickname` field instead of aliases.

### Corkboard note (`Notes/<Title>.md`)

```yaml
type: scene
corkboardNote: true
title: <short idea title>
tags: [<idea tags>]
notes: '<brainstorming sketch>'
```
Optionally `corkboardNoteColor: '#F7E27A'`, `corkboardNoteImage: '<vault path>'`,
`corkboardNoteCaption: '<markdown with wikilinks>'`, `plotgridOrigin: '<Act/Thread>'`.
Converting a note to a scene (plugin action) moves the file to `Scenes/` — do not move it
by hand.

### Scene notes (`SceneNotes/`)

One notes file per scene — never project-level notes. The plugin creates/resolves the file
via `getOrCreateSceneNotesFile(scene)`:

- File name: `<sanitized scene title> - Notes.md` — title with `\/:*?"<>|` replaced by `-`,
  trimmed, ≤52 chars, `Untitled` if empty; ` (N)` suffix on collision. Legacy names
  (`<Title>.md`, `<Title> (N).md`) are migrated to this scheme on read.
- The scene's frontmatter carries `notesFile: "<vault-relative path>"` (e.g.
  `StoryLine/Advent Novella/SceneNotes/One - Notes.md` — relative to the vault root, not the
  project folder). The plugin resolves the path on read and seeds a new file with the scene's
  `notes:` body when none exists.
- **Link back and forth**: the scene links forward via `notesFile:`; the notes body should
  link back — a wikilink to the scene's title/path at the top (e.g. `Linked to [[02-04 Six]]`).
  This makes both directions discoverable in the file explorer. Hand-created notes files for
  stubs are fine — the plugin resolves existing files by name and does not overwrite them.
- Folders are derived from the project file's location at load time — nothing hardcodes them.
- Project-level notes (outlines, beat sheets, story bible) live in `Notes/` — do NOT move
  them into `SceneNotes/`; the plugin only renders SceneNotes files that are linked from a
  scene.
- Notes files are historical records of the flags written at the time — they may describe
  already-applied craft flags. Treat them as provenance, not a live to-do list.
  - The exception: for a beat-level stub (status `idea`), the SceneNote carries **live planning
    content** — that scene's beats, rulings, open points, wikilinks to the amplifying notes —
    not provenance. Same file role, different content; when the stub is drafted, its notes file
    naturally becomes provenance.

### System/ — plugin-managed, do NOT hand-edit

`board.json` (corkboard positions), `plotgrid.json` (grid state), `plotlines.json` (tag
colors, descriptions, thread ends), `stats.json` (writing tracker), `characters.json`
(aliases, ignored), `codex-digests.json` (change-detection hashes),
`custom-sections.json`, `field-templates.json`, `timeline.json`, `settings.json`,
`tracker.json`, `Snapshots/`. Let the plugin write these. Missing files (e.g. `timeline.json`)
are created by the plugin — do not create or fill them by hand.

## Persistence — brainstorming directions must outlive the session

Directions that matter go in the **project's own files**, never only in session history or
in agent memory:

1. **Settled decisions / durable structure** → the project file's body (description) —
   it is the project's persistent summary, shown in the plugin. This is the primary home
   for brainstorming output: the story's shape, act/chapter breakdown, key choices, and
   open questions.
2. **Session-transient ideas** → `Notes/` corkboard notes (visible on the Board view).
3. **Plotline/arc tracking** → `tags` on scenes (Plotlines view reads these) + the plugin's
   plotline descriptions (not hand-edited).
4. **Project-specific canon** → the project's own `kb/` (when it exists; see the project's
   AGENTS.md). If it does not exist yet, do not invent one — use the project file body
   until canon work starts.
5. **Timeline** → `storyDate` / `storyTime` / `chronologicalOrder` on scenes (Timeline View).

When in doubt: write it into the project file body. The agent does not hold canon — the
project does.

## Workflow for a brainstorming session

1. Read the project file and its frontmatter first.
2. Read the existing scenes/Codex to understand the current state.
3. Write directions into the project file body (and/or `Notes/` corkboard notes).
4. Create scenes with the frontmatter above — status `idea` or `outlined`, correct
   `act`/`chapter`/`sequence`, wikilinked characters/locations.
5. Do not hand-edit `System/*.json` or move files between `Scenes/` and `Archive/` —
   the plugin owns those.
6. Validate by opening the vault in Obsidian: the Board, Timeline, and Codex Hub views
   should render without parse errors. If the project has a toolchain (e.g. a validator),
   run it.

## Operational notes (plugin-side, don't redo by hand)

- **Convert note to scene**: command palette → "Convert note to scene", or right-click in
  the file explorer → "StoryLine: Convert to scene". Adds frontmatter, assigns sequence,
  moves the file to `Scenes/` (or `Scenes/Act N/` if it declares an act).
- **Scene Archive**: right-click → Archive (moves to `Archive/`); restore via the archive
  icon in the Board toolbar.
- **Inactive scenes**: `inactive: true` — parked, hidden from views.
- **Filter presets**: stored in the project file's `filterPresets` frontmatter — shared
  across Board/Timeline/Plotgrid.
- **View snapshots**: plugin-managed, `System/Snapshots/`.
- **Plot-hole detection**: a plugin feature (timeline gaps, character presence, plotline
  coverage, setup/payoff, structure) — check the plugin's plot-hole view rather than
  inventing your own checks.
- **Filenames**: chapter-sequence naming (NN-MM) is the house convention — rename by hand
  (`git mv` for tracked files, plain `mv` for untracked). The plugin's "Synchronize scene
  filenames from metadata" command generates `<act>-<sequence>` names and would clobber that
  convention; do not run it in a chapter-sequence vault.
- **Filter presets and board layout** persist in the project file and `System/` — the
  plugin owns them; don't duplicate.

## Hard rules

- Never regenerate `bookId` or change `type: storyline`.
- Never hand-edit `System/*.json` or `codex-digests.json`.
- Never move scenes between folders by hand — use the plugin's Archive/Convert actions.
- Never invent canon to fill gaps — report unfilled slots (e.g. missing acts, unnamed
  characters) instead.
- Never commit to the project's git repo without Carl's say-so.
