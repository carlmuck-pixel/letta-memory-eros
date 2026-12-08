---
name: storyline-migration
description: Confirmed Whispers canon decisions (lore, lineage, escalation law), StoryLine migration/build status, Carl's standing open-decision queue, and StoryLine plugin facts verified from source (chapter metadata model, tags-not-plotlines, date sorting) — open for any StoryLine vault work.
---

# Whispers → StoryLine migration decisions (Nov 13, 2026)

Goal: make *Whispers* work with the Obsidian StoryLine plugin (docs at
`../StoryLine/.obsidian/plugins/obsidian-storyline/` — HELP.md, two conversion templates).

**Destination:** the staging vault `whispers/obsidian-story-line/whispers/` (plugin installed,
enabled). Original `whispers/` vault is never touched — `kb/`, `work/`, `manuscript/` stay as
agent infrastructure. Rollback = delete the new `StoryLine/` folder.

**Confirmed decisions:**
1. Migrate into the staging vault only.
2. Dual-POV scenes → `pov:` takes first-listed name; full original preserved in `notes:`.
3. Off-spec statuses (`proposed_edit`, `draft_redraft_marymchugh_*`, `review_required`) → StoryLine
   enum via lookup map; original recorded in `notes:`.
4. One world entity named **"Echoes"** contains all locations (option B). Its
   Beliefs & Mythology / History & Lore fields host the mythic overlay (regional: Morrigan,
   Dagda, Cailleach). Townhouse rooms nest via `parent:`.
5. Tailmatter (`## Revision Notes`, `## Continuity Checklist`, `## Created`) → `notes:`
   frontmatter; body becomes pure prose (no H1).

**Build order:** project file → Codex (world, locations+hierarchy, characters, Lore/Items/Mythic)
→ entity registry (names+aliases) → scene conversion of the 140 scene files → validation that all
`characters`/`pov`/`location` refs resolve.

**Key facts:** 140 scenes, 30 chapters (scene IDs NN.M must survive as `scene_id:` custom field —
kb/canon cites them). Custom frontmatter keys survive plugin saves (MetadataParser.updateFrontmatter
merges). Scene naming: `Scenes/NN-MM Title.md`. Project file uses `type: storyline`.
Characters/Locations without worlds are allowed ("standalone") but we use one world.
Agents (judgment: character consolidation, location registry) vs. deterministic script (the 140
scene transforms — must be identical, not re-imagined per file).

**Plugin facts (from source reading):**
- Codex category IDs are lowercase (`items`, `creatures`, `lore`, `organizations`, `culture`,
  `systems`) and equal the entry's frontmatter `type:` value; folders use the capitalized name
  (`Codex/Lore/`, `type: lore`). Using built-ins avoids per-project category config.
- The plugin derives the project folder from the project file's basename, so a project file nested
  inside its folder works — plugin settings (`data.json` `activeProjectFile`) point to
  `StoryLine/Whispers/Whispers.md`, which is the layout used here.
- Timeline view keys on `storyDate`; `timeline_mode: flashback` can be set without
  `chronologicalOrder`.
- Scenes are the only document type; chapters are pure metadata (`act`/`chapter`/`sequence`).
  The manuscript is the concatenation of scenes sorted act → chapter → sequence (numeric-aware)
  with act/chapter dividers inserted on change. Act 0 = Prologue, act 99 = Epilogue. Chapter
  display labels come from `chapterLabels: {N: "Label"}` in the project file's frontmatter
  (a number→label map, NOT an array).
- Plotline grouping (plotgrid/navigator/board) reads scene `tags:` — a `plotlines:` frontmatter
  key is silently ignored (the import doc's prescription of `plotlines:` does not work).
- `storyDate` sorting: chronological mode sorts on `chronologicalOrder` first, then raw-string
  `localeCompare` on `storyDate` + `storyTime`. Bare month-day values sort alphabetically and
  the validator's `parseStoryDate` returns null for year-less strings — ISO dates fix both
  (the story can still be deliberately undated in prose; keep the year out of bodies).
- Scene `location:` resolves against `Codex/Locations/` entries only (a scene can't honestly
  point at a character entry as its location); `pov`/`characters` resolve against
  `Codex/Characters/`.
- Notes files with `type: scene` + `corkboardNote: true` render as corkboard notes.

**Scene-data quirks (verified, not re-derivable cheaply):**
- `act:` frontmatter is stale junk (ch 29–30 marked act 1) — always derive act from chapter via
  `kb/plot`: A1 = ch 1–5 (The Shattering), A2a = 6–12 (The Gap), A2b = 13–24 (Descent &
  Rewilding), bridge = 26–28, A3 = 25 + 29–30. Use numeric acts for board columns and tags for
  fine-grained labels (e.g. `act-2a-gap`).
- Chapter 27/28 directories are empty placeholders — 28 chapters actually contain scenes; report
  the gap, don't fill blanks.
- ~84 distinct raw location strings across scenes; only 7 of 9 characters have full
  `kb/characters/<slug>/` sheets (Elara Hamilton, Mira Santoni lack them).

**Execution artifacts:** deterministic converter `work/storyline_convert.py` and validator
`work/storyline_validate.py` — re-run these instead of re-writing (see the
`editing-whispers-corpus` skill for how to run them, what is generated vs. authored, and the
canon-change cascade checklist). Judgment work (9 character consolidations, location registry,
Lore/Items/Echoes profile) runs as parallel shadow agents that write vault files directly and
return compact receipts + registry entries.

**Open continuity contradictions flagged during consolidation:** Finn = husband (vocab.md) vs
partner (kb); Jonas status contradictory in Elena's sources; Elena missing from vocab.md.

## Execution status (Nov 13, 2026) — BUILD COMPLETE, awaiting Carl's review

Delivered in staging vault: 140 scenes + project file + 94 Codex entities (9 characters,
72 locations incl. 37 parented children + Echoes.md world file, 11 Lore + Holloway Journal).
Validator baseline (current): `scenes=140 entities=96 problems=25 warnings=2`. The 25 "unresolved"
refs are intended plain-text bit-parts (Jamie, Lydia, Sophie, Julian, George, Isabel, Alfred,
Lady Elizabeth, Mrs. Murray/Madge, Sir Alistair, Neighbor, Finn, "The Coven (Nurses)",
"The Photo Family", "The Cailleach (Hag)"); 2 pov warnings (plain-text collectives); all else
clean. Clearing names Carl hasn't ruled on is his call — never invent a character to go green.

**Converter quirks (verified, encoded in the script):** 3 ch24 files use dash filenames
`Scene 24.1-Title.md` (no spaces); source corruption `Aoife O''Reilly` (double apostrophe)
in several files; template tailmatter (stock 3-item continuity checklist + empty HTML
comments) stripped from notes; only 2 flashbacks exist (Cannes 2022-05-20, Maldives
2019-07-02); act overrides applied on 95 scenes (frontmatter act was stale).

**Carl's decision queue:** (1) 10 scenes with `pov: null` — ch18 (18-03,05,06,07,08),
ch29 (all four), 24-03. (2) Chosen resolutions already applied, needing his blessing: Clive age 42
(sheet's 32 stale per CORE_TRUTH b.1983), Aoife 40 (vs 39), Monica physicals per newer More Detail,
Roisin–Finn = partner, Jonas left as Elena's boyfriend per her sheet (contradicts ch23), Pact of
Kings authorship unreconciled (Clive vs Aoife-as-Auditor). (3) vocab.md lacks Elena + Justine
rows — offered to patch.

**Bridge arc (ch 26–28):** scene-level outlines already exist in `work/outline/` (4 + 3 + 3,
with perceptual firewalls and sensory anchors; see `work/HANDOVER.md`) — the next move is drafting
or critiquing those, not re-planning from `kb/plot/bridge-arc.md`. The empty ch27/28 manuscript
directories are unfilled placeholders, not lost scenes.

**Registry location (resolved):** the converter and validator read
`whispers/work/storyline_registry/*.yaml` and write reports there — committed on the drive, reboot
safe. Any `/tmp/storyline_registry` copy is a leftover; ignore it (a stale docstring in the
converter still mentions the old path).

**Project root is machine-specific — never hardcode it.** The Whispers project lives at a
machine-specific path (an external drive on some machines, the local home folder on others). Resolve it
from the working directory or the `manuscript/current_draft` marker — never from a literal path.
There is no "canonical" root; the working tree is the truth. Toolchain is portable (Carl's
requirement): scripts resolve root via `$WHISPERS_ROOT` → upward search from cwd
(`manuscript/current_draft` marker) → script's own repo; PyYAML bootstraps into `work/.venv`
(run `sh work/setup.sh` once per new machine; scripts re-exec into venv automatically).
Registry at `work/storyline_registry/`. Verified all launch modes identical (140/96/25/2)
18 Nov; any pre-run backups live in ephemeral locations (e.g. `/tmp`), never in the project.

**NICK HARDAWAY PROFESSION (Carl, 26 Nov 2026):** Nick **IS a landscaper — landscape architect,
founder/principal designer of his own high-end landscaping firm** (evidence: kb/canon/work/
chapter-13-extraction.md, chapter-25-extraction.md, act-2b/act-3; manuscript Ch 13 lifestyle
shoots, Ch 13 "mowers and shovels… It's art" reveal; Ch 25 Monica scans for his "hand").
Design philosophy = rewilding. Ch 1.5 "landscape client" excuse was TRUE (Clive assumed
otherwise); Ch 1 "Mulch?" dismissal is deliberate irony paying off Ch 13. Superseded labels
(consolidation artifacts, removed from Codex/vocab/act-1): "personal trainer" (existed only in
act-1.md), "part-time street photographer" (existed only in old kb sheet — survives as hobby
quirk only). Updated: Codex Nick (occupation/dossier/accomplishments/formativeMemories/
custom.profession/sources), kb/vocab.md, kb/canon/act-1.md, old kb sheet (appended canon
section), both trees synced; validator baseline unchanged 140/96/25/2. **AWAITING CARL:**
upbringing contradiction — Ch 13 extraction "Cambridge upbringing; parents' landscaping
business; Trinity College WITH CLIVE; failed 3-month architecture career" vs Codex/old-sheet
"rough neighborhood childhood; hockey as survival; grammar school 1990" (and "Trinity with
Clive" conflicts with Clive's Winchester→American-college record). Recommendation: rough
childhood + hockey route into Cambridge for Nick alone, family landscaping trade kept,
drop "Trinity with Clive." Menu presented 26 Nov.

## Lead box / hall clock lore (13 Nov late — co-authoring mode with Carl)

**BLINDNESS TIMING (Carl, 26 Nov 2026 — governs all Ch 1–2 scene work and audits):** Clive is
**sighted through the end of Chapter 2**; The Shattering (hockey-puck accident, morning after the
Lyle's dinner) blinds him at the chapter's close. Visual language in Ch 1–2 Clive POV is fully
valid; the post-injury no-visual-verbs ban activates **Ch 3 onward**. Scoped in:
CORE_TRUTH, perceptual-lens, growth-phases (Sensory Reconstruction now "Ch 2-end–5"),
kb/styles/voice-and-prose, Story Bible, act-1, Codex Clive (blindness_scope + startingPoint +
arc). NOTE: two whispers trees (working copies on different machines) must be edited **together** —
verified kept in sync except when I split an edit batch across them (26 Nov incident,
reconciled). No path-based rule — treat whichever tree the working directory is in as the truth.

**ESCALATION LAW (Carl, governs ALL scene edits):** story opens grounded — dissolving
sexual relationship finding its exit; The Shattering is catalyst; lore objects (clock,
lead box, papyrus, porphyry) are set dressing early; mythic/occult minimal to start,
growing into the climax. Codified in Hall Clock codex custom + kb page Decisions #4.

**Primary source:** the recovered Mistral thread `kb/world/lore/mistral notes - journal and related.md`
(48 KB, handed over by Carl 13 Nov after a corpus search came up empty) is the origin of the
lead-box/clock/papyrus lore and of any "Mistral-sourced" claim; `kb/world/lore/lead-box-and-hall-clock.md`
is the derived canon page. Check the thread before inventing either.

**Decided:** clock ran perfectly until Holland House raid night **27/28 Sept 1940**
(verified via Survey of London vol. 37 / MOI-IWM HU 94331: ten-hour **incendiary** raid,
oil bomb + "Molotov breadbasket" — the popular **"parachute mine" is unsupported**, all
mine mentions scrubbed; no time-of-night on record, so Mistral's 3:17 fully retired;
master-timeline 1941 row corrected; hands frozen that night); Francis Jr. repaired
repeatedly, **never reliable**, journal entries until 1995; Arthur never tried ("the
pile"); **clock restarts at the resolution — someone barely touches the pendulum**
(who/why open, Act III plot). Early ticking = **Clive's modern mechanical office clock**
(showpiece intro deferred to an office scene; 1.6/1.7 stripped to bare tick).
Inscription: **"Picts and barbarians"** (Picti et barbari — implies late-3rd-c.
withdrawal). Papyrus = many hands: **Etruscan, Latin, Brythonic/Celtic, rune-like**;
Etruscan = **Mira's hook** (Tuscany). Artifacts: `kb/world/lore/lead-box-and-hall-clock.md`
+ `Codex/Items/Holloway Hall Clock.md` (95 entities); registry lore.yaml has clock
aliases; Echoes + Kensington lore + journal codex updated; converter/validator re-run
clean (140 scenes / 95 entities).

**Awaiting Carl (as of 18 Nov):** (1) vocab.md patch (Elena/Justine rows + clock/box terms) still
unapproved. (2) Julian / Isabel / Alfred / Lady Elizabeth (scenes 17-07, 23-04, 24-01, 24-02) —
new characters or aliases? Ruling takes validator problems 25 → ~0. (3) Journal handover year is
soft: written as ~2001 (college departure, Guardian dies 2003) — confirm or re-date.
(4) pendulum-toucher parked for Act III; then Clive's office showpiece-clock scene, then the bridge
drafts. (5) Toolchain (`work/storyline_convert.py`, `storyline_validate.py`, `setup.sh`,
`requirements.txt`) is uncommitted in the working tree's own git repo — it is Carl's repo, so
commit only when he asks. (6) A stale duplicate tree (a local-copy tree vs. the working tree) awaits a keep/delete decision.
Restate this queue in the reply when Carl asks where we left off — he cannot scroll back to
earlier messages.

**Settled (Carl, round 2 — 13 Nov):** journal+DBS ~2001 from the Guardian just before his
death (2003), as Clive left for American college; journal **left at the house, ignored by
Arthur**; Clive handles it **from founding his own firm**. **Arthur died 2023** — 12–15 mo
renovation (basement gym, master penthouse suite), resident late 2024, ~6 mo by Apr 2025;
**Monica falters + proposal pressure during the residence**. Second James: **dies beside
Francis Jr., North Africa 1942, blood on the journal page** (timeline 1942 row added;
Echoes fixed; military notice kept); Francis meets **Genevieve Tuscany at war's end**.
Cotswolds: Builder built it for his wife (+ lovers); stayed family; **Arthur's wife —
Clive's mother — raised Clive there**. **14.3 digital clock stays** (gallery/gym, not
office). **Nicholas (The Stranger) ≠ Nick Hardaway** (Carl): 17.7 first-class seatmate,
cosmic-joke name device — own codex entry + `char_nicholas_stranger.yaml` (96 entities).
Justine + Elena already had full codex sheets (agents built them); Elena beefed with
onscreenDates + scene sources.
