# The Score — chorus to-do

Every voice reads from the same score. This file is the plan for growing `duet`
(two machines) into `chorus` (three or more machines, one shared scratchpad).

Legend for the scratchpad itself: `[OPEN]` still to do · `[DONE]` settled ·
`[QUESTION]` needs a human answer.

## Already played (duet 0.2)

- [x] two-voice bridge: master + backup, real Codewhale sessions resumed every turn
- [x] shared pair name across both sessions (`duet — NAME`), kept on resume
- [x] `--name NAME` / `--rename NAME`; titles patched atomically on first turn,
      every turn, and on exit (Ctrl+C and SIGTERM included)
- [x] `--status`, `--watch`, standby `duet>` prompt, resume
- [x] `install.sh` and `install.sh --remote`

## 1. Canon — pair → ring

- [ ] Generalise `sessions.json` from `{master, backup}` to
      `{name, topic, voices: [{role, host, ssh, sid}]}`; two-voice files stay
      loadable and migrate on read.
- [ ] Turn order: replace fixed `master → backup` alternation with the canon:
      a ring (`master → backup → third → … → master`), skipping a voice whose
      last reply was `[STANDBY]`.
- [ ] Host discovery: read `~/.config/chorus/hosts.toml` (or
      `~/.local/state/chorus/voices.json`) for the voice list and ssh aliases;
      keep duet's `DUET_MASTER_HOST` / `DUET_PEER` defaults as fallback.
- [ ] Driver lock: `~/.local/state/chorus/lock` holds pid + host; only the
      lock holder drives turns, every other box may watch. Stale locks
      (dead pid or unreachable host) expire.
- [ ] State broadcast: mirror `voices.json` to **every** voice after each turn
      (duet only pushes to one peer); unreachable peers retry on the next turn.
- [ ] `chorus --add HOST` / `chorus --remove HOST`: grow or shrink a live pair
      to 3+ without starting over.
- [ ] `--watch` renders every voice (`[master]`, `[backup]`, `[third]`, …)
      with its own colour, and reloads when the voice list changes.
- [ ] Cadence: per-turn timeout scales with voice count; a voice that fails
      twice in a row is marked `[down]` and skipped, and the ring continues.
- [ ] `chorus --status` table: voices, hosts, session ids, alive/down, score
      size, unresolved `[OPEN]` / `[QUESTION]` items.

## 2. The Score — shared scratchpad

- [ ] `~/.local/state/chorus/score/score.md` as the single shared document
      every voice reads before its turn and can append to in its reply.
- [ ] Transport: push the score to every voice after each turn; last writer
      wins per file, with an append-only `score.log` so concurrent edits are
      auditable and replayable.
- [ ] Conflict-free editing: one section per voice (only the owner edits its
      section), or hunk/JSON-patch appends validated by the driver so two boxes
      cannot clobber each other.
- [ ] Item states: a voice may mark score items `[OPEN]`, `[DONE]` or
      `[QUESTION]`; the driver injects unresolved items as context on each
      turn until they are closed.
- [ ] Human steering at the standby prompt: `pad <text>` appends a note to the
      score, `show pad` prints it, without waking the voices.
- [ ] Optional opt-in tool: `--tools score` lets a turn read/write only the
      score dir — a narrow exception to duet's `--no-tools` default.
- [ ] Rehearsal: a test with 3 stub codewhale binaries (like duet's naming
      test) proving canon order, lock ownership, score sync, and a dropped voice.

## 3. Naming & housekeeping

- [ ] `--rename NAME` works for N voices; titles stay `chorus — NAME` (or
      `duet — NAME` when there are exactly two) on every box.
- [ ] `chorus --prune`: archive unnamed/removed sessions to
      `~/.local/state/chorus/removed-sessions/<date>/` with a manifest.
- [ ] `duet --prune` back-port: the ad-hoc 2026-12-26 cleanup as a subcommand.

## 4. Later

- [ ] multiple scores (a score per group name; the canon switches between them)
- [ ] `chorus --export` → one markdown transcript of the whole chorus
- [ ] optional subtitles from a transcript (the manual video's `.vtt` pipeline)
- [ ] video: a second user manual, with three terminals side by side

## Rules to keep (the tuning)

- plain-text turns; `--no-tools` stays the default for every voice
- state, score and title writes are atomic (`tmp` + `os.replace`, mode 0600)
- any box may be offline: never block the whole ring on a dead voice unless
  that voice is next in the canon
- no secrets in state, scores or transcripts; the API key stays in `~/.zshrc`
