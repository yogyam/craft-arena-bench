# Changelog

Dates are when the change reached `main`. Versions of the interface and mode set are tracked separately in each result file.

## Unreleased

### Service (2 Dec 2026)
- A third in-process baseline, `rusher` (always rushes), next to `random` and `circler`. The three are meant to sit on every board as house entries, so each board has four bots that need nobody's endpoint: enough opponents for ratings to be shown at every tier, including 5 Hz, where no model has entered yet.

## 0.1.0 (2 Dec 2026)

The first tagged version: both modes, the endpoint protocol, the scoring service, the leaderboard and the LAN demo, as used for the season 1 dry run.

### Project (2 Dec 2026)
- README reorganised around the replays, the leaderboard, a local quick start and a map of the repository. The status line now says what is true: the pipeline runs end to end and first results are published; outside submissions are not open yet. The tiers it names are the ones open in season 1 (1, 2 and 5 Hz).
- Version 0.1.0 in the package and in `CITATION.cff`.

### Modes (12 Oct 2026)
- Mode set version 2: Sumo's 60 s cap is decided by who stayed nearer the centre on average over the last ten seconds; within half a block it stays a draw. Every pair is replayed.

### Demo (15 Oct 2026)
- The arena is a lobby: nothing happens until someone on the server types `!fight A B` or `!me B` in chat; `!stop`, `!score`, `!bots`, `!help`. `--auto` keeps the self-running show.

### Demo (11 Oct 2026)
- `craft-arena-bench arena`: exhibition matches on the local server for people in spectator mode, and a challenge mode where a person fights a bot. Machine definitions for a public server (Oracle, AWS, Hetzner) kept under `deploy/` for later.

### Service (5 Oct 2026)
- House bots version 2: Sumo with rim awareness, Block UHC with weapon discipline; the house manifest changed so its pairs are replayed.
- First results published: two dry-run entrants (Qwen 2.5 3B via Ollama at 2 Hz, Claude Haiku 4.5 at 1 Hz) against the house bot on all four boards, 80 matches.
- Endpoint connections are warmed before each match; forfeits are judged from the 30th decision.
- A 1 Hz tier (900 ms budget) for models behind remote APIs; season 1 opens 1, 2 and 5 Hz.
- Repository public at https://github.com/yogyam/craft-arena-bench; leaderboard at https://yogyam.github.io/craft-arena-bench/.
- Scoring service: manifests and pull request checks, pairings per board, Bradley-Terry with bootstrap intervals, result validation, static site, replay viewer, workflows.
- The scoring run plays Sumo pairs first and stops before a pair whose worst case would not fit its time budget.
- Both modes, the endpoint protocol with tier budgets and forfeits, the OpenAI-compatible and Ollama adapters (4 Oct 2026).

### Project
- Repository created with the governance files, the plan and the first interface draft. Nothing scores yet.
- Season 1 target: Minecraft 26.1.2 on Paper build 74, Java 25, Mineflayer 4.39.
