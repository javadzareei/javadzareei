## Hi, I'm Javad

I build open-source tools that tell you when a result can't be trusted.

### Start here: is your best backtest just luck?

You tried many versions of a trading strategy and kept the best one. **[overfit-audit](https://github.com/javadzareei/overfit-audit)** estimates how much of that result is luck, and answers in plain words.

**[Try it in your browser](https://javadzareei.github.io/overfit-audit/try/)**: nothing to install, and your file stays on your computer. Or run it yourself:

```bash
pip install overfit-audit
overfit-audit example trials.csv   # made-up returns of 40 rules without any skill
overfit-audit audit trials.csv     # RESULT: this could be luck.
```

### Also useful

- **[vintagelog](https://github.com/javadzareei/vintagelog)**: what did this data say on the day you would have traded? Keeps every revision in plain Git.
- **[drive2git](https://github.com/javadzareei/drive2git)**: keeps a copy of every Google AI Studio chat in a private GitHub repository, automatically.
- **[review-ledger](https://github.com/javadzareei/review-ledger)**: two AI models review your code, and you read only what still needs a person.

Smaller tools, maintained with fixes: [rawseal](https://github.com/javadzareei/rawseal) (find gaps and damage in recorded event files), [reprojob](https://github.com/javadzareei/reprojob) (record exactly what a job ran with) and [coordledger](https://github.com/javadzareei/coordledger) (a "may I run this?" check for agents that share a machine).

### How these are made

AI coding assistants write part of the code. I decide what goes in, and the statistics in overfit-audit are tested against published values or an independent implementation. If a number looks wrong to you, please [open an issue](https://github.com/javadzareei/overfit-audit/issues).

### Tried one?

[Tell me where you got stuck](https://github.com/javadzareei/overfit-audit/issues/10). That helps more than a star.

I write about these problems on [dev.to](https://dev.to/javadzareei).
