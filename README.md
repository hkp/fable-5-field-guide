# fable-5-field-guide

Skills for prompting Claude Fable 5 and Claude Mythos 5, packaged for Claude Code, Claude.ai, and
Claude Cowork.

## What this is

An **annotated field guide** to Anthropic's official
[Prompting Claude Fable 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5)
doc, delivered as a skill you can load into Claude directly instead of remembering to open the docs.

The prompt blocks in this repo are Anthropic's, quoted verbatim, with source attribution on each one.
The routing (symptom → pattern map), the effort-first framing, the migration audit checklist, and the
editorial commentary around each block are original — they organise Anthropic's guidance around the
symptoms you actually experience so you can find the right block during troubleshooting instead of
re-reading the whole page.

If you're deciding between this and the source doc: **read Anthropic's page first** if you have the
time. This repo is for when you don't — when a skill is triggering, when you're mid-migration, or when
you want the guidance loaded into your agent's context automatically.

**Not affiliated with, endorsed by, or sponsored by Anthropic PBC.**

## What's inside

### `plugins/fable-5/`

- **`prompting-fable-5`** — The annotated field guide. A symptom-indexed catalog of Fable 5 prompting
  patterns, plus a migration guide for prompts written for Opus 4.8 / Sonnet / earlier models. Every
  prompt block is verbatim from Anthropic's doc with a per-block source line.

Additional skills will be added here — token-usage discipline, community-sourced patterns, etc. — see
*Adding a skill* below for the quality bar.

## Install

Install per platform. Skills do **not** sync across surfaces: uploading to Claude.ai does not make the
skill available in Claude Code or Cowork, and vice versa.

### Claude Code

Two options.

**Option A — plugin marketplace (recommended):**

```
/plugin marketplace add hkp/fable-5-field-guide
/plugin install fable-5@fable-5-field-guide
```

Public repo, works over your normal `gh` GitHub auth.

**Option B — direct filesystem install (single skill):**

```bash
git clone https://github.com/hkp/fable-5-field-guide.git
ln -s "$(pwd)/fable-5-field-guide/plugins/fable-5/skills/prompting-fable-5" \
      ~/.claude/skills/prompting-fable-5
```

Or `cp -R` if you don't want a symlink. Restart Claude Code to pick it up.

### Claude.ai

Skills upload as a zip through **Settings → Customize → Skills** (some accounts/rollouts label this
section "Capabilities" or "Features"). Requires a Pro, Max, Team, or Enterprise plan with code
execution enabled.

The archive must contain a **single top-level folder** named after the skill, with `SKILL.md` nested
inside it — not `SKILL.md` at the archive root:

```
prompting-fable-5.zip
└── prompting-fable-5/
    ├── SKILL.md
    └── references/
        ├── pattern-catalog.md
        └── migration-and-refusals.md
```

Build it from the `skills/` directory so the folder is preserved:

```bash
cd plugins/fable-5/skills
zip -r -X ../../../prompting-fable-5.zip prompting-fable-5 -x '*.DS_Store' -x '*__MACOSX*'
```

Then upload `prompting-fable-5.zip` in the Claude.ai UI.

### Claude Cowork

There is no separate Cowork upload step. Cowork shares your Claude account, so a skill uploaded to
Claude.ai (see above) **appears in Cowork automatically** — verified by installing this skill once on
Claude.ai and finding it live in the Cowork environment without any further action.

If you only use Cowork, upload through Claude.ai settings in the same account; the skill will be
available in both.

## Repository layout

Marketplace-style Claude Code plugin repo. One marketplace, one plugin (`fable-5`), one skill so far.

```
fable-5-field-guide/
├── README.md
├── LICENSE
├── .claude-plugin/
│   └── marketplace.json                  ← Claude Code marketplace manifest
└── plugins/
    └── fable-5/
        ├── .claude-plugin/
        │   └── plugin.json               ← plugin manifest
        └── skills/
            └── prompting-fable-5/
                ├── SKILL.md              ← runtime skill (loaded by Claude)
                └── references/
                    ├── pattern-catalog.md
                    └── migration-and-refusals.md
```

## Adding a skill

Two guardrails, both non-negotiable for anything landing in this repo.

**1. Attribute your sources.** Every prompt block, tool schema, or specific factual claim about model
behavior gets an inline source line pointing at where it came from. Anthropic docs, a specific YouTube
video (with timestamp), a blog post, your own testing session — whatever it is, name it at the point
of use. If the source is a video, treat that as a first-draft claim; verify against actual behavior
before publishing.

**2. Verify empirical claims before shipping.** Content about "how to reduce Fable 5 token usage" or
"this scaffolding cuts costs 40%" is the space with the highest slop-to-signal ratio on YouTube and
X right now. Before adding anything of that shape, run the claim yourself: build the scenario, capture
the token counts and outcomes, and put your test notes in the skill. Mark unverifiable-but-plausible
claims explicitly as such (`> Note: source claim, not independently reproduced`) so a reader can weigh
them appropriately. Don't silently repackage.

Everything else — layout conventions, naming, structure — mirrors this repo's existing skill. Copy
`plugins/fable-5/skills/prompting-fable-5/` as a template.

## License

MIT for the editorial content of this repo. Quoted excerpts from Anthropic's documentation remain
Anthropic's work and are reproduced here with attribution; they are not covered by the MIT grant. See
`LICENSE` for the full text.
