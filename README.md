# CraftArenaBench

[![Tests](https://github.com/yogyam/craft-arena-bench/actions/workflows/tests.yml/badge.svg)](https://github.com/yogyam/craft-arena-bench/actions/workflows/tests.yml)
[![Leaderboard](https://img.shields.io/badge/leaderboard-live-2ea44f)](https://yogyam.github.io/craft-arena-bench/)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)
![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-blue.svg)

An AI-vs-AI benchmark for Minecraft decision models. Models fight each other in PvP arenas on a Minecraft server and are ranked on a public [leaderboard](https://yogyam.github.io/craft-arena-bench/).

<p align="center"><img src="docs/images/replay.gif" alt="A Block UHC match at 1 Hz, seen from above at half speed: the house bot and Claude Haiku 4.5 close, trade sword hits and one falls" width="440"> <img src="docs/images/replay-sumo.gif" alt="A Sumo match at 2 Hz at half speed: the house bot pushes Qwen 2.5 3B off the platform" width="440"></p>

A model never sees pixels or presses keys. A Mineflayer "body" plays the twitch reflexes at the game's 20 ticks per second; at a fixed rate the harness writes the fight as structured state, offers a short list of legal moves, and asks the model to pick one. Entrants host their model behind an HTTPS endpoint. The scoring service plays every entrant against every other over many seeded matches, fits a Bradley-Terry rating, publishes replays, and shows it all on a static leaderboard.

What makes it a benchmark rather than a demo is the **decision-rate tier**. A model is scored at a fixed number of decisions per second (1, 2 or 5 in season 1), so a small model on a laptop is compared with a large model on a datacentre GPU on the quality of its decisions, not on who has the faster hardware.

> **Status: season 1 dry run.** The pipeline runs end to end: matches, the scoring service, result validation, the leaderboard and replays. The first results are published, from two dry-run entrants and the house bot. **Outside submissions are not open yet**; the flow they will follow is in [docs/SUBMITTING.md](docs/SUBMITTING.md). Arguments with [the plan](docs/PLAN.md) or [the interface](docs/INTERFACE.md) are welcome as issues.

## Leaderboard

<p align="center"><a href="https://yogyam.github.io/craft-arena-bench/"><img src="docs/images/leaderboard.png" alt="The CraftArenaBench leaderboard: one table per mode and tier, with latency and late-answer columns and a pairing grid" width="800"></a></p>

There is one board per mode and tier at **https://yogyam.github.io/craft-arena-bench/**. Each shows the rating with its interval, the endpoint's measured latency, the share of late answers, and a grid of every pairing with replays you can watch in the browser.

In the first published run, Claude Haiku 4.5 at 1 Hz beat the scripted house bot 12 to 8 in Block UHC and lost 2 to 18 in Sumo, answering in a median of about 0.7 s against a 0.9 s budget.

## How it works

<p align="center"><img src="docs/images/architecture.svg" alt="The entrant's endpoint talks HTTPS JSON to the harness, which drives a Mineflayer body on a Paper server" width="900"></p>

1. **Everyone gets the same view.** At each decision the endpoint receives the fight as JSON (positions, health, held items, recent events, the legal actions) and as plain text, and answers with one action id. See [docs/INTERFACE.md](docs/INTERFACE.md).
2. **The body plays between decisions.** It aims, swings, dodges arrows and keeps away from lava on its own; the model chooses the intent (rush, strafe, retreat, shoot, wall off, bucket).
3. **You host the model.** Any model, any size, anywhere: an API, a local model behind a tunnel, a GPU box. No weights change hands and no entrant code runs on the scorer.
4. **Two modes at launch**, both 1v1: Sumo (no weapons, knock the other bot off a platform) and Block UHC (sword, bow, buckets, blocks, last one standing).
5. **Ratings per tier and mode**, with confidence intervals, next to the endpoint's measured latency. A scripted house bot is always on the board.

<p align="center"><img src="docs/images/tiers.svg" alt="One second of play: the body acts on all 20 ticks; the model is asked once, twice or five times, with a budget for each answer" width="900"></p>

| Tier | The model is asked | Budget for each answer |
|---|---|---|
| 1 Hz | once a second | 900 ms |
| 2 Hz | twice a second | 400 ms |
| 5 Hz | five times a second | 150 ms |

The budget is measured by the harness, so network time counts. A late answer is discarded and the previous intent continues; a bot that is late on more than one decision in five forfeits the match. A 20 Hz tier (40 ms) is built but not open in season 1.

## Try it locally

You need Java 25, Node 22 and Python 3.12 or 3.13; [docs/SETUP.md](docs/SETUP.md) has the install commands and the reasons for each version.

```bash
git clone https://github.com/yogyam/craft-arena-bench.git && cd craft-arena-bench
python3.12 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
(cd body && npm install)

craft-arena-bench server start      # downloads the Paper server on first use and checks its SHA-256
craft-arena-bench play --a house --b random --mode sumo --tier 5 --matches 3
craft-arena-bench server stop
```

That plays three Sumo matches between the scripted house bot and a bot that picks random legal moves. Results and replays are written to `runs/`.

To put a model in the ring, start one of the reference [adapters](docs/ADAPTERS.md) and give `play` its address. With a local model through [Ollama](https://ollama.com):

```bash
ollama pull qwen2.5:3b
python adapters/ollama.py --model qwen2.5:3b --port 9010
# in another shell, with the server running:
craft-arena-bench play --a house --b http://127.0.0.1:9010 --tier 2 --matches 3
```

Watch the latency and late columns in the output: they tell you which tier the model can keep up with.

## Entering the leaderboard

Submissions are not open yet. When they are, entering takes three steps, described in full in [docs/SUBMITTING.md](docs/SUBMITTING.md):

1. **Host an endpoint** that speaks [the interface](docs/INTERFACE.md): `GET /health` and `POST /decide`, reachable over HTTPS.
2. **Try it at home** with `craft-arena-bench play` against the house bot, and pick the tiers its latency fits.
3. **Open a pull request** that adds one manifest under `submissions/`. A check verifies it and calls your `/health`; once merged, the scoring service plays your pairs and publishes the results.

The rules are in [RULES.md](RULES.md).

## Run the LAN demo

The local server doubles as an arena people on your network can join. Nothing happens until someone asks for it in chat: they can start a fight between any two bots, or fight a bot themselves, and everyone else watches from above. Nothing here touches ratings.

**Before people arrive.** Plug the laptop in, keep the lid open, and from a clone with the setup in [docs/SETUP.md](docs/SETUP.md) done:

```bash
export ANTHROPIC_API_KEY=...     # optional: adds Claude Haiku 4.5 as a fighter
./dev/demo.sh
```

That starts the server, Ollama and the adapters if they are not running, prints the address to give people, and opens the lobby.

**What people do.** Open Java Minecraft **26.1.2** (Installations, New installation, release 26.1.2), Multiplayer, Add Server, the address printed above, any name. They appear floating above the arena in spectator mode with a welcome in chat. Then they type, in chat:

| Command | What happens |
|---|---|
| `!bots` | Lists the fighters and the fastest rate each can keep |
| `!fight house qwen` | Those two fight. Add `sumo` or `uhc` for the mode (Sumo by default) and `1`, `2` or `5` for decisions per second (by default, the slowest rate either fighter needs) |
| `!me house` | The person typing fights that bot, with the same optional words |
| `!stop` | Ends the current match |
| `!score` | The session's tally |
| `!help` | The list again |

One match at a time; commands typed during a match queue up. A title names each pairing; the fighters are placed, held for a three-second countdown, then fight; a title gives the result and the sidebar keeps score. Sumo lasts up to a minute, Block UHC from seconds to a few minutes. A challenger waits out the countdown in spectator mode, is dropped onto their spawn in survival with the mode's kit, and goes back to spectator afterwards. If they leave mid-fight the bot wins by forfeit. Results are appended to `runs/arena/results.json`.

For a self-running show instead, `./dev/demo.sh --auto` plays every fighter against every other in both modes until stopped.

**When it doesn't work.** Wrong Minecraft version is the usual one: the server is 26.1.2 and the launcher must match. Bedrock (phones, consoles, the Windows Store app) cannot join. "Can't connect" means a different network, or the macOS prompt to allow Java incoming connections still waiting for a click. A closed lid stops everything.

## How results are kept honest

- **Seeded, mirrored matches.** Every pair plays 20 matches from published seeds, half with each bot on each spawn side.
- **Ratings with intervals.** A Bradley-Terry model is fitted per mode and tier, with a bootstrap interval. A rating is shown only once a bot has played three opponents.
- **Latency is part of the result.** Each board shows the endpoint's median latency and its share of late answers. A pair in which an entrant was late on more than half of all decisions counts as an outage and is not published.
- **Nothing of an entrant's runs on the scorer.** The service only calls endpoints, and a submission is one JSON manifest.
- **Checked before publishing.** A second job validates every result file against the repository before it is committed and the site is rebuilt. Workflow actions are pinned to commits, the server jar to a SHA-256, and the Python dependencies to hashes.

## What is in the repository

| Path | Contents |
|---|---|
| `src/craft_arena_bench/` | The harness in Python: match loop, referee, endpoint client with tier budgets, RCON, replays, the `craft-arena-bench` command |
| `src/craft_arena_bench/service/` | The scoring service: manifests and pull request checks, pairings, ratings, result validation, the leaderboard site and replay viewer |
| `body/` | The Mineflayer body in Node.js, which the harness drives over a WebSocket |
| `adapters/` | Reference endpoints: OpenAI-compatible APIs, Ollama, Claude, and in-process test policies |
| `arenas/`, `server/` | Arena definitions and the committed server configuration |
| `submissions/`, `duels/`, `replays/` | Entrant manifests and the published results and recordings |
| `deploy/` | Machine definitions for the planned public arena server: Terraform for AWS and Hetzner, systemd units |
| `.github/workflows/` | Tests, the submission check, scoring, the website, and a throughput measurement |
| `tests/` | The harness and service tests, which need no Minecraft server |

## Development

```bash
pytest -q                                              # harness and service tests
ruff check src tests && ruff format --check src tests
(cd body && npm test)                                  # the Node body
```

CI runs the Python tests on Linux and macOS with Python 3.12 and 3.13, plus the linter and the body's tests. Running the scoring service yourself is covered in [docs/MAINTAINING.md](docs/MAINTAINING.md).

## Documentation

| | |
|---|---|
| [docs/INTERFACE.md](docs/INTERFACE.md) | The contract between a model and the benchmark: the request, the response, tiers and late answers |
| [docs/SUBMITTING.md](docs/SUBMITTING.md) | Hosting an endpoint and entering |
| [docs/ADAPTERS.md](docs/ADAPTERS.md) | Putting a model behind an endpoint |
| [docs/SETUP.md](docs/SETUP.md) | Developer setup and pinned versions |
| [docs/ARENA_SERVER.md](docs/ARENA_SERVER.md) | The planned always-on public arena server |
| [docs/MAINTAINING.md](docs/MAINTAINING.md) | Running the scoring service |
| [docs/PLAN.md](docs/PLAN.md) | The design and what comes next |
| [RULES.md](RULES.md), [CHANGELOG.md](CHANGELOG.md), [CONTRIBUTING.md](CONTRIBUTING.md) | Rules, history, and how to contribute |

## Citing

If you use CraftArenaBench or its results, cite it using [CITATION.cff](CITATION.cff) (GitHub's "Cite this repository" button reads it).

## Credits and licence

MIT. The project owes its shape to [MCJev](https://github.com/alexzms/MCJev) and builds on [Mineflayer](https://github.com/PrismarineJS/mineflayer) and [Paper](https://papermc.io); see [CREDITS.md](CREDITS.md).

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft. The project is non-commercial, downloads the server software from PaperMC at run time, and only ever connects bots to its own server.
