---
name: prompting-fable-5
description: >-
  Best practices for prompting Claude Fable 5 and Claude Mythos 5. Use this skill whenever you
  are writing, reviewing, refactoring, or debugging a prompt, system prompt, agent harness, skill,
  or scaffolding that will run on Fable 5 or Mythos 5 — including migrating prompts or skills built
  for Opus 4.8, Sonnet, or earlier models. Also use it to troubleshoot Fable 5 behavior: over-planning
  or surveying options it won't pursue, unrequested refactoring or cleanup at high effort, verbosity
  or dense arrow-chain shorthand in final messages, fabricated or inflated progress reports, taking
  actions nobody asked for, stopping early with "I'll now run X" but no tool call, asking permission
  too often, worrying about context budget, or under-using subagents. Trigger even when the user
  doesn't name a pattern — if they are tuning how Fable 5 behaves or how to prompt it, use this skill.
  Covers effort levels, instruction-following, long-horizon autonomy, memory, and scaffolding changes.
---

# Prompting Claude Fable 5

Fable 5 (and its larger sibling Mythos 5) is a step-change in capability: it sustains long autonomous
runs, follows instructions tightly, and one-shots complex, well-specified work that used to take days
of iteration. Prompts written for earlier models misfire on it because they compensate for weaker
instruction-following — Fable 5 doesn't need that compensation, and the leftover scaffolding actively
hurts. So the core move here is as often subtractive as additive: **say what you want briefly, say
why, set the effort, and remove the scaffolding the model no longer needs.**

## How to use this skill

Work out which of three situations you're in, then apply the matching patterns. The ready-to-paste
prompt blocks live in `references/pattern-catalog.md`. Open it and copy the exact wording rather than
paraphrasing — Anthropic's phrasings are tuned, and the part that does the work is easy to lose in
paraphrase.

1. **Writing a new prompt, harness, or skill for Fable 5.** Start from intent, not enumeration. State
   the task and the reason behind it (`Give the reason` in the catalog), choose an effort level, and
   add only the boundaries the task genuinely needs. Pull in patterns as the shape of the work calls
   for them.
2. **Migrating a prompt or skill from Opus 4.8 / Sonnet / earlier.** Treat the capability jump as a
   reason to *remove* instructions, not pile on new ones. See `references/migration-and-refusals.md`
   for the audit and the refusal gotcha that fails silently.
3. **Troubleshooting a specific misbehavior.** Match the symptom in the table below to its pattern,
   then grab that pattern's block from the catalog.

Before writing any fix, check whether the real lever is **effort** — several things that look like
prompt problems are effort mismatches, and turning a dial is cheaper than adding instructions.

## Symptom → pattern map

| If Fable 5 is… | Reach for | Catalog section |
|---|---|---|
| Over-planning; surveying options it won't pursue; re-deriving settled facts | Act when you have enough to act | Act when ready |
| Adding refactors, helpers, error handling, or abstractions nobody asked for (worst at high effort) | Scope discipline | Scope discipline |
| Verbose; elaborating past what's needed; comments that narrate the next line | Lead with the outcome | Brevity |
| Pausing or asking permission when it already has what it needs | Checkpoint only when it matters | Checkpoints |
| Reporting progress that isn't backed by a tool result | Ground progress in evidence | Progress grounding |
| Doing things unasked (drafting an email, backup branches, fixing when only asked a question) | State the boundaries | Boundaries |
| Working serially where independent subtasks could run in parallel | Dispatch parallel subagents | Subagents |
| Repeating past mistakes; not carrying lessons across runs | Give it a memory | Memory |
| Ending a turn with "I'll now run X" and no tool call | Autonomy / anti-early-stop reminder | Early stopping |
| Suggesting a new session, offering to hand off, trimming its own work | Reassure on context budget | Context budget |
| Misreading what you actually want | Give the reason behind the request | Give the reason |
| Final message is dense shorthand, arrow-chains, or unexplained jargon | Readability addendum | Readability |
| A long async agent can't surface content you must see verbatim mid-run | Add a send-to-user tool | Send-to-user tool |
| Long build drifting from spec with no checkpoint | Explicit interval self-verification | Self-verification |

## Effort is your main dial

Effort is the primary control for the intelligence / latency / cost trade-off on Fable 5. Reach for
it before you reach for prompt text.

- Default to **high**. Use **xhigh** for the most capability-sensitive work, and **medium** or **low**
  for routine tasks.
- Lower effort on Fable 5 still performs well and frequently beats *xhigh* on prior models. When a
  task completes correctly but takes longer than you'd like, turn effort **down** — don't paper over
  it with "be quick" instructions.
- High effort is where you get the best self-verification and reasoning, and also where unrequested
  tidying and over-deliberation show up. If you see that, try one lever at a time: lower the effort,
  or add the scope-discipline block — not both at once. Start with the dial.

## Principles that make every Fable 5 prompt better

- **Give the reason, not only the request.** Fable 5 connects a task to the right context when it
  knows *why* you're asking; without intent it has to guess. One sentence of "this is for X, who
  needs it to do Y" routinely lifts quality.
- **Steer with intent, not enumeration.** A short instruction that names the outcome ages far better
  than a checklist of cases. If you catch yourself writing a checklist, collapse it into the intent.
- **Ground long runs in evidence.** Tell the model to audit each progress claim against an actual
  tool result. This nearly eliminates fabricated status reports.
- **Write the final message for someone who didn't watch.** Terse shorthand between tool calls is
  fine — that's thinking out loud. The closing summary is the user's first look at the work; open
  with the outcome, drop the working vocabulary.
- **Prefer removing an instruction to adding one.** When behavior is off, first ask whether some
  existing instruction is causing it.
- **Don't tell the model to reproduce its reasoning.** Instructions to echo, transcribe, or explain
  internal reasoning as response text can trip a refusal classifier on Fable 5. If you need reasoning
  visibility, read structured `thinking` blocks instead.

## References

- [`references/pattern-catalog.md`](references/pattern-catalog.md) — the full catalog of behavioral
  patterns. Every prompt block is verbatim from Anthropic's official
  [Prompting Claude Fable 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5)
  doc; the Symptom / Why prose around each block is editorial commentary.
- [`references/migration-and-refusals.md`](references/migration-and-refusals.md) — the Opus 4.8 →
  Fable 5 migration audit, effort mapping, scaffolding upgrades, and the refusal/fallback gotchas.

Not affiliated with Anthropic. See the repo README for install, license, and full attribution.
