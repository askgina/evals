# Ask Gina Evals

Open evaluations for AI agents that work in financial markets. The public
leaderboard lives at [evals.askgina.ai](https://evals.askgina.ai).

The first suite measures the Ask Gina plugin: given Gina's skills and MCP
tools, does a model pick the right skill and tool, pass the right arguments,
and refuse what it must refuse? More suites, such as decision models, will sit
alongside it.

## Layout

| Path                                 | What it is                                                             |
| ------------------------------------ | ---------------------------------------------------------------------- |
| `packages/evals`                     | Runners and grader: replay, OpenRouter, Codex, Responses, Claude, OMP. |
| `apps/evals`                         | The leaderboard site deployed to evals.askgina.ai.                     |
| `ai_docs`                            | Execution-eval run records and design notes behind published results.  |
| `tools`                              | Regrading, public-artifact checks and result projection scripts.       |
| `plugins/ask-gina`                   | Snapshot of the Ask Gina plugin, the system under test.                |
| `packages/contracts`, `packages/sdk` | Snapshot of the shared schemas and MCP client the runners use.         |

The plugin, contracts and SDK came from
[askgina/plugins](https://github.com/askgina/plugins) with their history. They
are pinned here so every published result can be rebuilt from this repo alone.

## Quick start

Needs Bun 1.4.x and Node 24.

```sh
bun install
bun run eval:replay -- \
  --suite packages/evals/src/fixtures/model-smoke.yaml \
  --observations packages/evals/src/fixtures/synthetic-observations.yaml \
  --output /tmp/evals-first/report.json
```

Replay needs no network or secrets. The full guide, including live runners, is
in [packages/evals/README.md](packages/evals/README.md).

Run the site locally with `bun run evals:dev`.

## Checks

`bun run check` runs formatting, lint, type checks and the public-artifact and
grading checks. `bun run test` runs the unit tests.

## Licence

Apache-2.0
