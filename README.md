# chorus

**duet is two voices. A chorus is many.**

`chorus` is the next act after [duet](https://github.com/Zack-evo/duet): grow the
two-machine conversation into a **cowork** — three or more Codewhale agents on
one problem, taking turns in a ring and reading from one shared score.

Status: **design / to-do.** Nothing here is implemented yet. The plan is in
[SCORE.md](SCORE.md).

## The idea

In a duet, a master and a backup trade plain-text turns over SSH. A chorus is
the same idea with a ring instead of a pair:

- **voices** — each machine runs one real Codewhale session, resumed every turn
- **canon** — the turn order: `master → backup → third → … → master`. A voice
  that replies `[STANDBY]` is skipped on the next pass, not removed
- **the score** — a shared scratchpad every voice reads before its turn and can
  append to. It is the one place where progress lives between turns
- **cadence** — the driver's timing: per-turn timeouts, retries, and what
  happens when a voice goes offline

The duet script stays the two-voice case; `chorus` should keep duet's
`~/.local/state/duet/sessions.json` pairs working as a two-member chorus.

## Vocabulary

| word | means |
|------|-------|
| voice | one Codewhale agent on one machine (a member of the chorus) |
| canon | the ring of voices and the order they speak in |
| score | the shared scratchpad (`~/.local/state/chorus/score/`), plus its journal |
| cadence | the timing rules of the driver (timeouts, skips, retries) |
| rehearsal | a dry run with stub voices, like the naming test in duet |

## Files (planned)

| path | what |
|------|------|
| `~/.local/state/chorus/score/score.md` | the shared scratchpad, one section per voice |
| `~/.local/state/chorus/score/score.log` | append-only journal of every score edit |
| `~/.local/state/chorus/voices.json` | the canon: voices, hosts, ssh targets, session ids |
| `~/.config/chorus/hosts.toml` | machine list and ssh aliases (falls back to duet's defaults) |

## Roadmap

The full to-do list — pair → ring, shared score, naming, tests — is in
[SCORE.md](SCORE.md).

## License

MIT + NO CLAUDE (MITNC-1.0) — see [LICENSE](LICENSE).
