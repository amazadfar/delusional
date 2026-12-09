# delusional

[![skills.sh](https://skills.sh/b/amazadfar/delusional)](https://skills.sh/amazadfar/delusional)

> "your prompts should feel a little delusional" (Lauren Tan, [@poteto](https://x.com/poteto))

An agent skill that makes your AI agent hunt for the breakthrough instead of the consensus answer. It works in any domain: code, research, writing, product, strategy, management, life.

Left alone, a model gives the most probable answer, and the most probable answer is what everyone already does. `delusional` pulls it off that path. The agent:

1. assumes a radically better answer exists and writes the headline that experts would call impossible
2. bans the consensus answer as its main bet (it stays as the floor)
3. maps every "impossible" wall and tags which are laws and which are only assumptions, habits or effort
4. attacks from 11 lenses (delete the problem, invert it, change its representation, steal from another field, assume effort is free, and more), at least 12 ideas, many of them ones its first instinct rejects
5. bets on upside times cheapness of test, not on probability
6. actually tests the crazy ideas, and pushes through the first failures
7. lands a real breakthrough, or tells you "it can't be done this way" with the evidence

"100x" is read the way people mean it: not a number to measure, but a target so far away that tuning the current approach can't get there.

## Install

```bash
npx skills add amazadfar/delusional
```

Works with Claude Code, Cursor, Codex, OpenCode, Copilot and the other agents the [skills CLI](https://github.com/vercel-labs/skills) supports.

## Use

```
/delusional our checkout API p95 is 900ms. make it 100x faster.
be delusional: our classifier has been stuck at 81% for four months.
moonshot mode: 300 users to 30k without the usual ads and SEO playbook.
first principles: why does this pipeline cost $18k a month, and how could it cost $180?
```

It also triggers on "think out of the box", "go big", "blow my mind", "rethink from scratch", "we're stuck". On small tasks it runs a one-minute version and adds one bold option next to the work you asked for.

## What it looks like

| Ask | Consensus | Delusional |
|---|---|---|
| Make our API 100x faster | profile, cache, add indexes | Delete the request: precompute every answer and serve files from the edge |
| Our classifier is stuck at 81% | tune, add data, bigger model | Invert: the eval is the bottleneck; fix the wrong labels or change what is predicted |
| Get from 300 to 30k users | ads, SEO, content | Delete acquisition: give away the tool your users' customers need |
| Fewer meetings | no-meeting Wednesdays | Delete the reason: move the decisions into a written log with owners |

## The key idea for agents

Most of what people call "impractical" was priced for human effort. An agent can read a field in an hour, write thousands of lines, run dozens of experiments in parallel and build the tool it wishes existed. The skill tells it to re-price effort for itself.

## Guardrails

Delusional about what is possible, never about what is true. No faked results or unsupported claims. Destructive, costly or public actions still need your yes. With money, health, career or relationships it tests bold ideas in small reversible steps. It does not trigger on mental-health questions about delusions, or when you ask for a sober risk review.

## Layout

```
skills/delusional/
├── SKILL.md                    the loop
├── references/lenses.md        11 lenses with prompts and cross-domain examples
└── references/reality-tests.md cheapest real test by domain
evals/                          5 test cases and a 20-query trigger set (kept out of installs)
```

## Evaluate it

The test cases live outside the skill folder so installs stay clean. They use the format `claude plugin eval` reads, which runs each case with and without the skill:

```bash
cp -r evals skills/delusional/ && cd skills/delusional && claude plugin eval . --allow-tools Write,Edit,Bash
```

`evals/trigger-evals.json` holds 10 prompts that should trigger the skill and 10 near misses that should not, for tuning the description.

## Credits

Inspired by Lauren Tan's tweet. The lenses draw on inversion, first-principles thinking, working backwards from the headline, TRIZ contradiction resolution and provocation techniques.

## License

MIT
