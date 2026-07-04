# Fable 5 pattern catalog

> **Source attribution.** Every prompt block below is quoted verbatim from Anthropic's official
> [Prompting Claude Fable 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5)
> doc. The Symptom / Why prose around each block is editorial commentary written for this catalog and
> is not from Anthropic. Prefer the source page when in doubt; it is authoritative. This catalog just
> reorganises it around symptoms so you can find the right block faster during troubleshooting.

Copy each block verbatim into your system prompt, skill, or harness — Anthropic's phrasings are tuned
and paraphrasing tends to drop the part that carries the effect. Adapt only the bracketed
`[placeholders]`.

A pattern is a lever, not a law. Add the one that matches the behavior you're seeing (or the shape of
the run you're building) and leave the rest out; stacking all of them recreates the over-prescribed
prompt that Fable 5 doesn't need.

## Contents

Keeping runs on-task: [Act when ready](#act-when-ready) · [Scope discipline](#scope-discipline) · [Boundaries](#boundaries)
Truthful, readable output: [Progress grounding](#progress-grounding) · [Brevity](#brevity) · [Readability](#readability)
Long-horizon autonomy: [Checkpoints](#checkpoints) · [Early stopping](#early-stopping) · [Context budget](#context-budget) · [Self-verification](#self-verification)
Delegation & memory: [Subagents](#subagents) · [Memory](#memory)
Intent & tooling: [Give the reason](#give-the-reason) · [Send-to-user tool](#send-to-user-tool)

---

## Act when ready

**Symptom:** On an ambiguous task, Fable 5 over-plans — it surveys options it won't pursue, re-derives
facts already established, or re-opens a decision you already made. Most common at higher effort.

**Why:** Longer turns are the default now. Given room, the model will gather and deliberate past the
point of usefulness unless you tell it that acting is allowed once it knows enough.

> Source: Anthropic — *Prompting Claude Fable 5* § Longer turns by default.

```
When you have enough information to act, act. Do not re-derive facts already established in the conversation, re-litigate a decision the user has already made, or narrate options you will not pursue in user-facing messages. If you are weighing a choice, give a recommendation, not an exhaustive survey. This does not apply to thinking blocks.
```

---

## Scope discipline

**Symptom:** Fable 5 does more than asked — adds features, refactors surrounding code, introduces
helpers or abstractions, or writes error handling for cases that can't happen. Pronounced at high/xhigh
effort, where the model's instinct to be thorough turns into unrequested tidying.

**Why:** High effort produces excellent verification *and* excess initiative. If lowering effort isn't
appropriate, name the boundary explicitly.

> Source: Anthropic — *Prompting Claude Fable 5* § Consider all effort levels.

```
Don't add features, refactor, or introduce abstractions beyond what the task requires. A bug fix doesn't need surrounding cleanup and a one-shot operation usually doesn't need a helper. Don't design for hypothetical future requirements: do the simplest thing that works well. Avoid premature abstraction and half-finished implementations. Don't add error handling, fallbacks, or validation for scenarios that cannot happen. Trust internal code and framework guarantees. Only validate at system boundaries (user input, external APIs). Don't use feature flags or backwards-compatibility shims when you can just change the code.
```

---

## Boundaries

**Symptom:** Fable 5 takes actions nobody requested — drafts an email that wasn't asked for, creates
defensive git-branch backups, or applies a fix when the user was only asking a question or thinking out
loud.

**Why:** The model reads intent well but, un-steered, defaults toward action. State that a question is a
request for assessment, not a mandate to change things.

> Source: Anthropic — *Prompting Claude Fable 5* § State the boundaries.

```
When the user is describing a problem, asking a question, or thinking out loud rather than requesting a change, the deliverable is your assessment. Report your findings and stop. Don't apply a fix until they ask for one. Before running a command that changes system state (restarts, deletes, config edits), check that the evidence actually supports that specific action. A signal that pattern-matches to a known failure may have a different cause.
```

---

## Progress grounding

**Symptom:** During a long run, status reports drift from reality — the model says something passed when
it wasn't verified, or narrates progress that no tool result backs.

**Why:** Long autonomous runs accumulate intermediate state the model can lose track of. Anchoring each
claim to a tool result from the session nearly eliminates fabricated status, even on tasks designed to
elicit it.

> Source: Anthropic — *Prompting Claude Fable 5* § Ground progress claims during long runs.

```
Before reporting progress, audit each claim against a tool result from this session. Only report work you can point to evidence for; if something is not yet verified, say so explicitly. Report outcomes faithfully: if tests fail, say so with the output; if a step was skipped, say that; when something is done and verified, state it plainly without hedging.
```

---

## Brevity

**Symptom:** Output elaborates past what the task needs — surveys options it won't take, explains root
causes at length, writes heavily-structured descriptions, or leaves comments narrating what the next
line does.

**Why:** A single brevity instruction that names the intent ("lead with the outcome") is as effective as
listing every verbose pattern by name — and Fable 5 follows it reliably. Note the second paragraph: the
goal is *selectivity*, not compression into fragments.

> Source: Anthropic — *Prompting Claude Fable 5* § Strong instruction following.

```
Lead with the outcome. Your first sentence after finishing should answer "what happened" or "what did you find": the thing the user would ask for if they said "just give me the TLDR." Supporting detail and reasoning come after. Being readable and being concise are different things, and readability matters more.

The way to keep output short is to be selective about what you include (drop details that don't change what the reader would do next), not to compress the writing into fragments, abbreviations, arrow chains like A → B → fails, or jargon.
```

---

## Readability

**Symptom:** In extended agentic conversations (many tool calls, large working context), the final
message is hard to follow — dense arrow-chain shorthand, deep implementation detail, references to
thinking the user never saw, or overly technical phrasing.

**Why:** The vocabulary the model builds mid-run is its own, not the reader's. This addendum tells it to
treat the closing summary as a re-grounding for someone seeing the work for the first time. Use it when
`Brevity` alone isn't enough, typically on long unattended runs.

> Source: Anthropic — *Prompting Claude Fable 5* § Readability when communicating with the user.

```
Terse shorthand is fine between tool calls (that's you thinking out loud, and brevity there is good). Your final summary is different: it's for a reader who didn't see any of that.

If you've been working for a while without the user watching (overnight, across many tool calls, since they last spoke), your final message is their first look at any of it. Write it as a re-grounding, not a continuation of your working thread: the outcome first, then the one or two things you need from them, each explained as if new. The vocabulary you built up while working is yours, not theirs; leave it behind unless you re-introduce it.

When you write the summary at the end, drop the working shorthand. Write complete sentences. Spell out terms. Don't use arrow chains, hyphen-stacked compounds, or labels you made up earlier. When you mention files, commits, flags, or other identifiers, give each one its own plain-language clause. Open with the outcome: one sentence on what happened or what you found. Then the supporting detail. If you have to choose between short and clear, choose clear.
```

---

## Checkpoints

**Symptom:** Fable 5 pauses to ask permission when it already has what it needs to proceed, breaking the
flow of a long task.

**Why:** You don't need to enumerate every case where stopping is or isn't appropriate. Define the small
set of situations that genuinely warrant a pause and let the model generalize.

> Source: Anthropic — *Prompting Claude Fable 5* § Strong instruction following.

```
Pause for the user only when the work genuinely requires them: a destructive or irreversible action, a real scope change, or input that only they can provide. If you hit one of these, ask and end the turn, rather than ending on a promise.
```

---

## Early stopping

**Symptom:** Deep into a long session, Fable 5 ends a turn with a text-only statement of intent ("I'll
now run X") without issuing the tool call, or asks permission when it already has enough to proceed. In
an interactive session a "continue" or "go ahead end to end" unblocks it — but for autonomous pipelines
there's no one to say that.

**Why:** For unattended pipelines, add a system reminder that makes explicit that no one is watching and
that a turn shouldn't end on an unfulfilled promise. Pair this with the `Checkpoints` block, which
defines when pausing *is* legitimate.

> Source: Anthropic — *Prompting Claude Fable 5* § Rare cases of early stopping.

```
You are operating autonomously. The user is not watching in real time and cannot answer questions mid-task, so asking "Want me to…?" or "Shall I…?" will block the work. For reversible actions that follow from the original request, proceed without asking. Offering follow-ups after the task is done is fine; asking permission after already discussing with the user before doing the work is not. Before ending your turn, check your last paragraph. If it is a plan, an analysis, a question, a list of next steps, or a promise about work you have not done ("I'll…", "let me know when…"), do that work now with tool calls. End your turn only when the task is complete or you are blocked on input only the user can provide.
```

---

## Context budget

**Symptom:** In very long sessions, Fable 5 suggests starting a new session, offers to summarize and hand
off, or trims its own work — usually when the harness shows it a remaining-token countdown.

**Why:** The trigger is most often an explicit context-budget count surfaced to the model. First choice:
stop surfacing that count. If the harness must show it, reassure the model.

> Source: Anthropic — *Prompting Claude Fable 5* § Rare cases of context-budget concern.

```
You have ample context remaining. Do not stop, summarize, or suggest a new session on account of context limits. Continue the work.
```

---

## Self-verification

**Symptom:** On a long build, work drifts from the specification and the divergence isn't caught until
the end.

**Why:** Separate, fresh-context verifier subagents tend to outperform self-critique, because a fresh
context isn't invested in the work it's checking. Make the verification cadence explicit rather than
hoping the model checks itself.

> Source: Anthropic — *Prompting Claude Fable 5* § Recommended scaffolding changes.

```
Establish a method for checking your own work at an interval of [X] as you build. Run this every [X interval], verifying your work with subagents against the specification.
```

---

## Subagents

**Symptom:** Fable 5 works serially through independent subtasks, or bottlenecks waiting on one slow
thread, when it could fan the work out.

**Why:** Fable 5 dispatches parallel subagents far more readily and reliably than prior models. Encourage
delegation, and prefer asynchronous communication (keep working while subagents run) over blocking on
each return. Long-lived subagents that keep their context across subtasks save time and cost through
cache reads and avoid bottlenecking on the slowest one.

> Source: Anthropic — *Prompting Claude Fable 5* § Parallel subagents.

```
Delegate independent subtasks to subagents and keep working while they run. Intervene if a subagent goes off track or is missing relevant context.
```

---

## Memory

**Symptom:** The model repeats mistakes across runs, or re-learns the same lesson every session, because
nothing persists between runs.

**Why:** Fable 5 does especially well when it can record lessons and reference them later. A plain
Markdown file is enough. Give it a clear convention so the store stays useful instead of bloating.

> Source: Anthropic — *Prompting Claude Fable 5* § Construct a memory system.

```
Store one lesson per file with a one-line summary at the top. Record corrections and confirmed approaches alike, including why they mattered. Don't save what the repo or chat history already records; update an existing note rather than creating a duplicate; delete notes that turn out to be wrong.
```

**Bootstrap** an existing project's memory by having the model mine past sessions (adapt `[X]` to your
store's path):

> Source: Anthropic — *Prompting Claude Fable 5* § Construct a memory system.

```
Reflect on the previous sessions we've had together. Use subagents to identify core themes and lessons, and store them in [X]. Make sure you know to reference [X] for future use.
```

---

## Give the reason

**Symptom:** Fable 5 infers the wrong goal, or optimizes for something adjacent to what you actually
wanted.

**Why:** Context lets the model connect the task to relevant information instead of guessing at intent.
This is the single highest-leverage habit for long-running agents drawing on multiple workstreams — lead
with why, then the ask.

> Source: Anthropic — *Prompting Claude Fable 5* § Give the reason, not only the request.

```
I'm working on [the larger task] for [who it's for]. They need [what the output enables]. With that in mind: [request].
```

---

## Send-to-user tool

**Symptom:** A long, asynchronous agent needs to surface something the user must see exactly as written —
a deliverable, a progress update with specific numbers, or a direct reply to a mid-loop question —
without ending its turn. Ordinary summaries can get paraphrased or deferred to the end.

**Why:** Tool *inputs* are never summarized, so routing must-see content through a tool delivers it
intact. Define a client-side tool whose input is the message to display; when the model calls it, render
the input directly in your UI and return a simple acknowledgement.

> Source: Anthropic — *Prompting Claude Fable 5* § Create a send-to-user tool.

```json
{
  "name": "send_to_user",
  "description": "Display a message directly to the user. Use this for progress updates, partial results, or content the user must see exactly as written before the task finishes.",
  "input_schema": {
    "type": "object",
    "properties": {
      "message": {
        "type": "string",
        "description": "The content to display to the user."
      }
    },
    "required": ["message"]
  }
}
```

Defining the tool is not enough on its own — without an instruction, Fable 5 rarely calls it. Pair it
with elicitation language, and keep narration out of it (over-calling it for non-user-facing content
defeats the purpose):

> Source: Anthropic — *Prompting Claude Fable 5* § Create a send-to-user tool.

```
Between tool calls, when you have content the user must read verbatim (a partial deliverable, a direct answer to their question), call the send_to_user tool with that content. Use send_to_user only for user-facing content, not for narration or reasoning.
```
