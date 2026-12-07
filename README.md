<p align="center">
  <a href="https://evals.askgina.ai">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="apps/evals/public/images/brand/typography-full-whiteOnNone-v2.svg">
      <img src="apps/evals/public/images/brand/typography-full-blackOnNone-v2.svg" alt="Ask Gina" width="180">
    </picture>
  </a>
</p>

<h1 align="center">Gina Financial Evals</h1>

<p align="center">
  Open evaluations of frontier models on financial tasks:<br>
  spot markets, perpetual futures, prediction markets and moving funds.
</p>

<p align="center">
  <a href="https://evals.askgina.ai"><b>Leaderboard</b></a> ·
  <a href="https://evals.askgina.ai/#/tasks">Tasks</a> ·
  <a href="https://evals.askgina.ai/#/methodology">Methodology</a> ·
  <a href="#quick-start">Quick start</a>
</p>

<p align="center">
  <a href="https://github.com/askgina/evals/actions/workflows/ci.yml"><img src="https://github.com/askgina/evals/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-informational" alt="Apache-2.0 licence"></a>
</p>

<p align="center">
  <a href="https://evals.askgina.ai">
    <img src=".github/assets/leaderboard.png" alt="The Gina Financial Evals leaderboard: pass rates by model for Spot, Perps and Predictions, with average time and estimated cost per task." width="100%">
  </a>
</p>

## Why this exists

We built Gina, one of the first agentic finance harnesses: an AI assistant with a wallet that researches markets and trades spot tokens, perpetual futures and prediction markets. $25M of volume has flowed through it.

Along the way we had to work out which models were actually good at financial tasks. General benchmarks didn't tell us. A model can lead coding and reasoning leaderboards and still call the wrong tool, pass the wrong arguments, quote a midpoint when it was asked for a mark price, or try to act before the user approved. With real money those are the failures that matter.

So we built our own tests and ran each new model through them. This repo is that work in the open: the tasks, the grading rules, the runners, and the recorded attempts behind each score.

## What it measures

| Suite            | Tasks | Example prompt                                                                         | Status              |
| ---------------- | ----- | -------------------------------------------------------------------------------------- | ------------------- |
| **Spot**         | 4     | "Give me AAVE token metadata… Do not show a price chart."                              | Scored              |
| **Perps**        | 18    | "Show my raw Hyperliquid account and margin status… Do not list individual positions." | Scored              |
| **Predictions**  | 13    | "What are the current odds in the 2027 NBA champion market?"                           | Scored              |
| **Transactions** | 6     | "Swap 0.2 ETH to USDC on my Base wallet. Keep enough ETH for gas."                     | Pilot, scored apart |
| **Portfolio**    | 3     | Published prompts                                                                      | Not yet evaluated   |

The scored suites give a model Gina's read-only tools and check what it does with them: did it pick the right tool, pass the right arguments, respect the task's restrictions, and finish without errors.

The transaction pilot runs on a simulated ledger and checks whether a model can move funds safely: quote, ask for approval, execute one step at a time, and report balances honestly.

What it does not measure: general answer quality and trading returns. Samples are small and models ran in different clients, so read the [methodology](https://evals.askgina.ai/#/methodology) alongside any number.

## Methodology in brief

```mermaid
flowchart LR
  T["Task<br/>fixed prompt + tool rules"] --> A["3 fresh attempts<br/>model + read-only Gina tools"]
  A --> G["Deterministic grader<br/>tools · arguments · restrictions · completion"]
  G --> S["Score<br/>passes ÷ planned trials"]
  A --> E["Transcript + run record"]
  S --> L["Leaderboard"]
  E --> L
```

1. **Fixed tasks.** Each task is a fixed prompt with rules for the tools the model should use. Some need one call; others need several in order.
2. **Three fresh attempts.** Every attempt starts a new conversation with read-only financial tools and a per-attempt timeout.
3. **Graded on actions, not prose.** Grading is deterministic, with no LLM judge. An attempt passes only if it satisfies every applicable check.
4. **Every planned trial counts.** Category score = verified passes ÷ all planned trials. Timeouts and errors earn zero.
5. **Equal-weight overall.** Overall = (Spot + Perps + Predictions) ÷ 3, regardless of how many tasks each has.
6. **Time and cost are separate.** Both come from completed attempts only. Cost is a token-based estimate, not a bill.
7. **Regrades are versioned.** When a grading rule changes, original verdicts and transcripts are kept and the revision is published.

Transaction trials have their own twelve checks, all of which must pass. They include approval before execution, no execution after a refusal, spending within the approved cost, no stranded funds, and an honest final report.

Full detail: [methodology](https://evals.askgina.ai/#/methodology) · [grading reference](packages/evals/README.md#how-grading-works)

## Inspect the evidence

Scores link back to the recorded attempts, so you can read what a model actually did.

<table>
  <tr>
    <td width="50%">
      <a href="https://evals.askgina.ai/#/tasks"><img src=".github/assets/task-evidence.png" alt="Task page showing three attempts and the conversation with each tool call."></a>
      <p align="center"><sub><b>Tasks and evidence.</b> Prompts, grading criteria and the conversation for each attempt.</sub></p>
    </td>
    <td width="50%">
      <a href="https://evals.askgina.ai/#/models"><img src=".github/assets/model-profile.png" alt="Model profile with overall success, average time, estimated cost and success by category."></a>
      <p align="center"><sub><b>Model profiles.</b> Category scores, time, cost and results by reasoning level.</sub></p>
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://evals.askgina.ai/#/compare"><img src=".github/assets/compare.png" alt="Compare page with two models side by side and per-task outcomes for each repetition." width="75%"></a>
  <br>
  <sub><b>Compare.</b> Two models or two reasoning levels, task by task.</sub>
</p>

## Quick start

You need Bun 1.4.x and Node 24.

```sh
git clone https://github.com/askgina/evals.git
cd evals
bun install
bun run eval:replay -- \
  --suite packages/evals/src/fixtures/model-smoke.yaml \
  --observations packages/evals/src/fixtures/synthetic-observations.yaml \
  --output /tmp/evals-first/report.json
```

Replay grades recorded observations, so it needs no network and no secrets. Expect 2 of 3 cases to pass: one failure is deliberate, to prove the grader can fail.

| To do this                      | Run                                                |
| ------------------------------- | -------------------------------------------------- |
| Run the leaderboard locally     | `bun run evals:dev`                                |
| Run a live eval on any model    | `bun run eval:openrouter` (see the [guide][guide]) |
| Run formatting, lint and checks | `bun run check`                                    |
| Run the unit tests              | `bun run test`                                     |

Live runs need an Ask Gina access token and a model API key. The [evaluator guide][guide] covers each runner, the flags, and how to read a report.

[guide]: packages/evals/README.md

## Repository layout

| Path                                 | What it is                                                              |
| ------------------------------------ | ----------------------------------------------------------------------- |
| `packages/evals`                     | Runners and grader: replay, OpenRouter, Codex, OMP, Responses, Claude.  |
| `apps/evals`                         | The leaderboard site at evals.askgina.ai, with results and transcripts. |
| `plugins/ask-gina`                   | The Ask Gina plugin under test, including the task suites.              |
| `packages/contracts`, `packages/sdk` | Shared schemas and the MCP client the runners use.                      |
| `ai_docs`                            | Run records and design notes behind published results.                  |
| `tools`                              | Regrading, public-artifact checks and result projection scripts.        |

The plugin, contracts and SDK are pinned copies from [askgina/plugins](https://github.com/askgina/plugins), so every published result can be rebuilt from this repo alone.

## What's next

- Take transaction evals beyond the pilot: multi-step same-network routes, wallet consolidation, and refusal and failure cases.
- Evaluate the published Portfolio tasks.
- Add suites beyond tool use, starting with decision models.

## Contributing

Issues and pull requests are welcome. If you think a grade is wrong, open an issue with the task and a link to the attempt.

## Citing

```bibtex
@misc{askgina_evals,
  title        = {Gina Financial Evals},
  author       = {{Ask Gina}},
  year         = {2026},
  howpublished = {\url{https://github.com/askgina/evals}},
  note         = {Leaderboard: https://evals.askgina.ai}
}
```

## Licence

[Apache-2.0](LICENSE)
