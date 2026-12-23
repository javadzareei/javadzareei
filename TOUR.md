# A tour of my open-source tools

Seven small tools, each answering one question that kept tripping me up in research and in work with
AI agents. Every quick start below runs offline in a minute or two, with made-up data and no account or
API key. All seven are MIT licensed.

| Tool | The question it answers | Install |
| --- | --- | --- |
| [overfit-audit](#overfit-audit) | How much of my best backtest is luck? | `pip install overfit-audit` |
| [vintagelog](#vintagelog) | What did this data say on the day I would have traded? | `pip install vintagelog` |
| [rawseal](#rawseal) | Is my recorded event stream complete and unchanged? | `pip install rawseal` |
| [reprojob](#reprojob) | Exactly what ran, with which inputs, to produce this result? | `pip install reprojob` |
| [review-ledger](#review-ledger) | Which parts of an AI code review do I actually need to read? | `pip install review-ledger` |
| [coordledger](#coordledger) | May this agent run this risky command right now? | `pip install coordledger` |
| [drive2git](#drive2git) | Where is a copy of my Google AI Studio chats that I control? | Apps Script, no install |

The six Python tools need Python 3.11 or newer (reprojob 3.11.4, overfit-audit 3.10). Several quick starts use
example files that live in the repository, so they start with a `git clone`.

## Honest backtesting

### overfit-audit

**For:** anyone who tries many strategies or parameter sets and keeps the best one.

Every search produces a winner, even on data with no edge. overfit-audit takes the returns of every
variant you tried, including the bad ones, and tells you whether the winner is better than the best of
that many lucky tries: deflated Sharpe ratio, probability of backtest overfitting, Hansen's SPA and
Romano-Wolf StepM, plus look-ahead checks for signal functions and purged walk-forward splits.

```bash
pip install overfit-audit
overfit-audit example trials.csv   # made-up returns of 40 rules without any skill
overfit-audit audit trials.csv
```

The first line of the answer is `RESULT: this could be luck.`, which is right, because none of the 40
rules has any skill. Add `--strict` and it ends with PASS or FAIL and exit code 0 or 1, so a script or
CI job can stop on a lucky winner. Then run it on your own CSV file: one row per period, one column per
variant.

[Repository](https://github.com/javadzareei/overfit-audit) ·
[five-minute command-line guide](https://github.com/javadzareei/overfit-audit/blob/main/docs/command-line.md) ·
adapters for backtesting.py, vectorbt and Freqtrade · a Claude Code plugin

### vintagelog

**For:** backtests and models that use economic series, sentiment indices or API data that get
published late, revised or backfilled.

A "latest value" table quietly hands your backtest numbers from the future. vintagelog keeps every
observation in an append-only log in a plain Git repository, with no database or server, and answers
"what did the data say at this moment?".

```bash
pip install vintagelog
git clone https://github.com/javadzareei/vintagelog && cd vintagelog
vintagelog verify --store examples/quickstart-store
vintagelog asof --store examples/quickstart-store --series demo.index --at 2026-11-05T13:00:00Z
vintagelog asof --store examples/quickstart-store --series demo.index --at 2026-11-06T13:00:00Z
```

`verify` prints `manifest ok`. The first query returns `"value": "42"`, the value you could have known on
November 5. The second returns `"value": "45"`: the provider revised it the next day, and the earlier
value is kept under `"revises"`.

[Repository](https://github.com/javadzareei/vintagelog) · standard library only · optional Cloudflare
Worker that collects without a stored secret

### rawseal

**For:** anyone recording market data, telemetry or sensor feeds on one machine.

rawseal appends JSON lines with strictly increasing sequence numbers, survives a crash or power cut
without losing anything that was flushed, seals finished hours into Zstandard files and chains each
day's manifest to the one before it by hash. One command tells you whether anything is missing or
changed.

```bash
pip install rawseal
git clone https://github.com/javadzareei/rawseal && cd rawseal
DEMO_DIR="$(mktemp -d)"
python examples/record_feed.py --store "$DEMO_DIR"
rawseal seal --store "$DEMO_DIR" --level 3 --window-log 20
rawseal manifest --store "$DEMO_DIR" --day 2026-01-15 --required-stream control --strict
rawseal verify --store "$DEMO_DIR" --strict
```

The last line prints `checksums: ok (1 manifest day(s)); completeness: complete`. Flip one bit in a
sealed file and run it again: it names the damaged file and exits 1. Linux and macOS.

Already recording with something else? `rawseal check` finds gaps, damage and thin days in JSON Lines
files from any recorder.

[Repository](https://github.com/javadzareei/rawseal) ·
[check files from another recorder](https://github.com/javadzareei/rawseal#check-files-from-another-recorder)

## Reproducible results

### reprojob

**For:** research scripts and data pipelines whose results you need to defend later.

Run a job and get a manifest that proves what ran: SHA-256 hashes of the inputs, the outputs and the
environment, the Git commit, and whether the installed packages match your lock file. Jobs run locally,
in CI, or on a free private Kaggle kernel when they outgrow your machine.

```bash
pip install reprojob
git clone https://github.com/javadzareei/reprojob && cd reprojob
reprojob run smoke --jobs-dir examples/jobs --out out/reprojob-smoke
cat out/reprojob-smoke/manifest.json
```

It prints `job smoke: exit 0`, and the manifest records `"exit_code": 0` and
`"stdout_matches_expected": true`.

[Repository](https://github.com/javadzareei/reprojob) · standard library only

### drive2git

**For:** people who use Google AI Studio and want their chats in a Git repository they control.

A Google Apps Script that runs on a timer inside your own Google account and copies every new, edited or
renamed AI Studio chat from Drive to a branch of a GitHub repository. Unchanged files make no commits.
Try it offline first, with Node.js 22.12 or newer and nothing to install:

```bash
git clone https://github.com/javadzareei/drive2git && cd drive2git
node examples/local-demo.mjs
```

It syncs two synthetic chats with stand-ins for Google and GitHub, shows that a second run writes
nothing, and prints the rendered Markdown.

[Repository](https://github.com/javadzareei/drive2git) ·
[install in Apps Script, about 10 minutes](https://github.com/javadzareei/drive2git#install-in-google-apps-script-once-10-minutes)

## Working with AI agents

### review-ledger

**For:** anyone who uses LLMs to review code and is tired of reading every line of every answer.

One model reviews, a second model checks each finding against the same source files, and you read only
where they disagree, what could not be checked, and a repeatable random spot-check. Every brief and
answer is stored in Git with SHA-256 hashes, so you can show later exactly what was reviewed and said.

```bash
pip install review-ledger
git clone https://github.com/javadzareei/review-ledger && cd review-ledger
review-ledger triage triage examples/records/REV-001.findings.md examples/records/CHK-001.checks.md
```

The triage of the sample review puts four findings in front of you: one the checker disputes, one new
finding from the checker, one marked as decision-relevant and one random spot-check. This part runs
offline. Sending briefs needs a Gemini or xAI (Grok) API key today.

[Repository](https://github.com/javadzareei/review-ledger) · standard library only

### coordledger

**For:** several AI agents, or agents and people, sharing one machine.

Agent A wants to hard-reset a shared host while agent B is halfway through a migration on it.
coordledger gives every participant a place to announce risky operations, lets the others acknowledge or
object, records a named person's approval, and answers one question from the ledger alone: may this run
now? It fails closed: anything missing, stale or corrupt is a no.

```bash
pip install coordledger
git clone https://github.com/javadzareei/coordledger && cd coordledger
coordledger gate agent-a-20261014-api-deploy --ledger examples/two-agent-ledger --now 2026-10-14T14:05:00Z
```

It prints `gate agent-a-20261014-api-deploy: NO` with the reasons (the deploy is still only a proposal,
the other agent has not acknowledged it, and the clone is out of date) and exits 1. With the
[Claude Code hook](https://github.com/javadzareei/coordledger/blob/main/docs/HOOKS.md), risky commands are
refused until their operation is started. It helps cooperating agents avoid stepping on each other; it
is not access control.

[Repository](https://github.com/javadzareei/coordledger) · plain JSON files in Git, no server

## How they fit together

- **A backtest that does not lie to you:** vintagelog keeps external data as it was known at the time,
  rawseal keeps raw market data complete and unchanged, and overfit-audit tells you how much of the best
  result is selection luck.
- **A result you can defend:** reprojob records exactly what ran and with which inputs, and
  review-ledger keeps a hashed record of who reviewed the code and what they found.
- **Agents that do not trip over each other:** coordledger gates risky operations, review-ledger has a
  second model check the first, and drive2git keeps your AI Studio chats in Git.

## Help out

Each repository has good first issues that fit in one pull request, and trying a quick start and telling
me where you got stuck helps just as much. Comment on an issue before you start so two people do not
work on the same change.

[overfit-audit](https://github.com/javadzareei/overfit-audit/labels/good%20first%20issue) ·
[vintagelog](https://github.com/javadzareei/vintagelog/labels/good%20first%20issue) ·
[rawseal](https://github.com/javadzareei/rawseal/labels/good%20first%20issue) ·
[reprojob](https://github.com/javadzareei/reprojob/labels/good%20first%20issue) ·
[review-ledger](https://github.com/javadzareei/review-ledger/labels/good%20first%20issue) ·
[coordledger](https://github.com/javadzareei/coordledger/labels/good%20first%20issue) ·
[drive2git](https://github.com/javadzareei/drive2git/labels/good%20first%20issue)

Parts of these tools were written with AI coding assistants; each README says how.
