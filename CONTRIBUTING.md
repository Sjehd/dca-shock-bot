# Contributing to DCA Shock Bot

Small fixes to simulation accuracy, Telegram usability, and setup are welcome.
The simulator and its tests run locally with Node.js 24 LTS and npm.

## Run the tests first

Fork the repository and clone your fork. If you use nvm, run `nvm install` and
`nvm use` from the repository root. Then run:

```sh
npm ci
npm test
```

The tests use a dummy bot token and run without Telegram or QuickChart. For a
change that affects a real chat, use your own BotFather test bot and the
[Telegram quickstart](README.md#quickstart). Keep its token in your local environment.

## Find a starting point

Check [open issues](https://github.com/WalterMustang/dca-shock-bot/issues) for existing
work. A small contribution can also start with either of these:

- Explain fractional shock years in the command examples. Show that year `1.5` maps to week 78 for a weekly simulation.
- Clarify that monthly recovery is displayed as an estimate in weeks. Preserve the existing simulation result and add a caption test.

| Area | File |
| --- | --- |
| Simulation math | [src/sim/simulation.js](src/sim/simulation.js) |
| Command parsing | [src/parsing/commands.js](src/parsing/commands.js) |
| Captions and inline buttons | [src/ui/formatting.js](src/ui/formatting.js) |
| Telegram handlers and goal calculator | [index.js](index.js) |
| Regression tests | [index.test.js](index.test.js) |

## Open a pull request

1. Create a branch for one change and run `npm test` before opening a PR.
2. For a bug, include the exact Telegram command or fixture, what you expected,
   and what happened.
3. Include a regression test for changes to simulation or parsing behavior.
   For chat changes, include the commands and result from your test bot.
