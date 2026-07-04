# Migrating to Fable 5, and the refusal gotchas

> **Source attribution.** The refusal-classifier list, API-parameter changes, and the specific claims
> about `stop_reason: "refusal"` and fallback behavior on this page come from Anthropic's
> [Prompting Claude Fable 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5)
> and the linked [Introducing Claude Fable 5 and Claude Mythos 5](https://platform.claude.com/docs/en/about-claude/models/introducing-claude-fable-5-and-claude-mythos-5)
> page. The migration audit prose (the "walk the existing prompt and look for each of these" checklist)
> is editorial commentary — it distils Anthropic's guidance into a scannable checklist and is not
> from Anthropic. Prefer the source pages when in doubt.

Read this when you're moving a prompt, skill, or harness from Opus 4.8 / Sonnet / an earlier model onto
Fable 5 or Mythos 5, or when a migrated prompt is behaving worse than it did before.

## The mindset: subtract first

A capability jump this size is a reason to re-evaluate which instructions, tools, and guardrails still
earn their place — not a reason to add more. Skills and prompts developed for prior models are often
*too prescriptive* for Fable 5 and can measurably degrade its output: the rigid structure fights the
model's own, better judgment. The default is usually to review older instructions and remove the ones
that were compensating for weaknesses Fable 5 no longer has. Fable 5 is also good at updating a skill
on the fly based on what it learns mid-task, so you don't have to anticipate everything.

## Migration audit

Walk the existing prompt/skill and look for each of these:

- **Enumerated behavior lists** ("do X; also do Y; also don't Z; also…"). Collapse them into the single
  intent behind the list. Fable 5 generalizes from a short instruction that names the outcome better than
  it follows a long checklist. See `pattern-catalog.md` → Brevity / Checkpoints for the shape of a good
  one-liner.
- **Stacked guardrails** for behaviors Fable 5 now handles well by default. Remove and test; if default
  performance is better, leave them out.
- **Rigid output-format scaffolding** (mandated section templates, forced structure). Loosen it. Over-
  structured PR descriptions and heavily-formatted output are a known symptom of porting old format
  rules forward.
- **"Show your reasoning" / "explain your thinking" / "echo your plan" instructions.** Remove these — on
  Fable 5 they're not just unnecessary, they can trigger a refusal (see below).
- **Client-side assumptions about turn length.** Individual requests on hard tasks can run for many
  minutes at higher effort; autonomous runs can go for hours. Adjust timeouts, streaming, and progress
  indicators, and consider checking on runs asynchronously (scheduled jobs) rather than blocking.
- **Context-budget countdowns surfaced to the model.** Stop surfacing them where you can; they can make
  the model trim work or suggest a handoff. If you must show them, add the reassurance block from
  `pattern-catalog.md` → Context budget.

## Re-tune effort during migration

Don't port whatever effort/verbosity settings you had. Effort is the primary control on Fable 5, and the
mapping isn't one-to-one:

- Default **high**; reserve **xhigh** for the most capability-sensitive workloads; use **medium/low** for
  routine work.
- Lower effort on Fable 5 often *exceeds* xhigh on prior models, so you can frequently migrate down a
  notch and get equal-or-better results faster and cheaper.
- If a migrated task completes but runs longer than you want, lower effort before adding "be fast"
  instructions.

## The refusal gotcha: reasoning extraction

This is the migration failure that's easy to miss because it fails *quietly* (as elevated fallbacks
rather than visible errors).

Prompts, skills, or harness instructions that tell the model to **echo, transcribe, or explain its
internal reasoning as response text** can trip the `reasoning_extraction` refusal category on Fable 5.
The request returns `stop_reason: "refusal"`, and if you have fallback configured it silently re-routes
to Opus 4.8 — so you lose Fable 5's capability without an obvious signal.

What to do:

- Audit system prompts and skills for reflection or show-your-thinking instructions when migrating and
  remove them.
- If your application needs reasoning visibility, read the structured `thinking` blocks from adaptive
  thinking instead of asking the model to narrate its reasoning into the response.
- To surface progress during long runs, use a send-to-user tool (`pattern-catalog.md` → Send-to-user
  tool) rather than a "tell me your reasoning" instruction.

## The other safety classifiers

Fable 5 runs classifiers that target:

- **Offensive cybersecurity** — building exploits, malware, or attack tooling.
- **Biology and life sciences** — e.g. lab methods or molecular mechanisms.
- **Extraction of the model's summarized thinking** (the reasoning-extraction case above).

Benign cybersecurity work and beneficial life-sciences tasks can also trip these safeguards. Requests in
those domains can come back with `stop_reason: "refusal"`. Fable 5 is not intended for offensive-cyber or
bio/life-sciences work. To keep declined requests moving, configure server-side or client-side fallback
to Opus 4.8, which auto-reroutes a refusal instead of surfacing an error to the user.

## API / parameter changes to expect

When you switch the model string, also account for the parameter differences (full detail is on the
Fable 5 / Mythos 5 model release page):

- Adaptive thinking only — no separate extended-thinking budgets to set.
- Thinking output is summarized-only.
- A `refusal` stop reason exists, with server-side or client-side fallback handling.

## Scaffolding upgrades worth adopting

Migration is a good moment to add capability you couldn't rely on before:

- **Start at the top of your difficulty range.** Pick a task harder than you'd have assigned prior
  models, and have Fable 5 scope it, ask clarifying questions, and execute end to end. Testing it only on
  easy work undersells it and hides where it shines.
- **Make self-verification explicit** on long runs; fresh-context verifier subagents beat self-critique
  (`pattern-catalog.md` → Self-verification).
- **Give it a memory file** so lessons persist across runs (`pattern-catalog.md` → Memory).
- **Add a send-to-user tool** for long asynchronous agents that must deliver content verbatim mid-run.
- **Lean on parallel subagents.** Fable 5 delegates more readily and manages long-running subagents
  well; scaffolding that assumed serial execution is leaving time and money on the table.
