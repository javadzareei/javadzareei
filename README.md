## Hi, I'm Javad

I build small, tested open-source Python tools for honest backtests, reproducible research and safe work with AI agents.
Each one answers a single question, has a quick start that runs offline in a minute or two, and is MIT licensed.

[![dev.to](https://img.shields.io/badge/dev.to-javadzareei-0A0A0A?logo=devdotto&logoColor=white)](https://dev.to/javadzareei)
[![Hashnode](https://img.shields.io/badge/Hashnode-javadzareei-2962FF?logo=hashnode&logoColor=white)](https://javadzareei.hashnode.dev)
[![Medium](https://img.shields.io/badge/Medium-javadzareei4-000000?logo=medium&logoColor=white)](https://medium.com/@javadzareei4)
[![PyPI](https://img.shields.io/badge/PyPI-javadzareei-3775A9?logo=pypi&logoColor=white)](https://pypi.org/user/javadzareei/)

### Tools

| Tool | The question it answers | Get it |
| --- | --- | --- |
| [overfit-audit](https://github.com/javadzareei/overfit-audit) | How much of my best backtest is luck? Deflated Sharpe, PBO, SPA/StepM and look-ahead checks. | [![PyPI](https://img.shields.io/pypi/v/overfit-audit?label=PyPI)](https://pypi.org/project/overfit-audit/) |
| [vintagelog](https://github.com/javadzareei/vintagelog) | What did this data say on the day I would have traded? A point-in-time store in plain Git. | [![PyPI](https://img.shields.io/pypi/v/vintagelog?label=PyPI)](https://pypi.org/project/vintagelog/) |
| [rawseal](https://github.com/javadzareei/rawseal) | Is my recorded event stream complete and unchanged? A crash-safe, hash-chained archive. | [![PyPI](https://img.shields.io/pypi/v/rawseal?label=PyPI)](https://pypi.org/project/rawseal/) |
| [reprojob](https://github.com/javadzareei/reprojob) | Exactly what ran, and with which inputs? A manifest for every job, with optional Kaggle offload. | [![PyPI](https://img.shields.io/pypi/v/reprojob?label=PyPI)](https://pypi.org/project/reprojob/) |
| [review-ledger](https://github.com/javadzareei/review-ledger) | Which parts of an AI code review do I need to read? A second model checks the first. | [![PyPI](https://img.shields.io/pypi/v/review-ledger?label=PyPI)](https://pypi.org/project/review-ledger/) |
| [coordledger](https://github.com/javadzareei/coordledger) | May this agent run this risky command now? A fail-closed gate for shared machines. | [![PyPI](https://img.shields.io/pypi/v/coordledger?label=PyPI)](https://pypi.org/project/coordledger/) |
| [drive2git](https://github.com/javadzareei/drive2git) | Where is a copy of my Google AI Studio chats that I control? Backups to a GitHub branch. | [Apps Script](https://github.com/javadzareei/drive2git#install-in-google-apps-script-once-10-minutes) |

**[Take the tour](TOUR.md)** to see what each tool is for, with a quick start that uses made-up data and needs no account or API key.

### Try one in a minute

```bash
pip install overfit-audit
overfit-audit example trials.csv   # made-up returns of 40 rules without any skill
overfit-audit audit trials.csv     # RESULT: this could be luck.
```

### Get involved

- **Tried a tool?** [Tell me where you got stuck](https://github.com/javadzareei/overfit-audit/issues/10). No pull request needed.
- **Use Freqtrade?** The [offline demo](https://github.com/javadzareei/overfit-audit/blob/main/docs/freqtrade.md#run-the-offline-demo) audits a Hyperopt run without an install, keys or market data.
- **Like a puzzle?** [Can you spot the quiet day](https://github.com/javadzareei/rawseal/discussions/39) in a synthetic sensor feed?
- **Into the maths?** [Work through one tied-rank example](https://github.com/javadzareei/overfit-audit/issues/7) for overfit-audit.
- **Want to contribute?** Every repository has good first issues that fit in one pull request.

<sub>All seven tools are MIT licensed and tested in CI. Parts of them were written with AI coding assistants; each README says how.</sub>
