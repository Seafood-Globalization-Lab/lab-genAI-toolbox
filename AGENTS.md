# lab-genAI-toolbox — AI Assistant Guide

This file is loaded automatically when any file in `.lab-genAI-toolbox/` is
read. It provides skill routing and access instructions for the AI assistant.

## What this submodule provides

A collection of agent skills for the Seafood Globalization Lab. Each skill is a
folder under `skills/` containing a `SKILL.md` with instructions and any
supporting scripts, references, or assets.

## How to access a skill

These are **not** registered Positron skills. Do NOT use the `skill` tool.
Instead, use the `read` tool on the skill's `SKILL.md` file path:

```
.lab-genAI-toolbox/skills/<skill-name>/SKILL.md
```

After reading `SKILL.md`, use `ls` on the skill directory to discover any
supporting files (`scripts/`, `references/`, `assets/`) and load them as
needed.

## Skill routing

Match the user's task to a skill using the descriptions below. Where two skills
overlap, follow the **Disambiguation** notes — do not guess.

| Skill | Path | Use when... |
|---|---|---|
| `cli-messaging` | `skills/cli-messaging/SKILL.md` | Adding, updating, or reviewing `cli` package messages in any artis function: progress reporting, data quality warnings, validation checks, developer action items |
| `draft-changelog-entry` | `skills/draft-changelog-entry/SKILL.md` | Writing, drafting, or generating CHANGELOG entries for a feature branch or upcoming release |
| `extract-fao-hs6-descriptions` | `skills/extract-fao-hs6-descriptions/SKILL.md` | Writing or updating the `extract_fao_hs6_descriptions()` R function; adding or updating the FAO HS reference table in the ARTIS pipeline; a new FAO HS handbook edition is released |
| `git-commit-summary` | `skills/git-commit-summary/SKILL.md` | Writing a full git commit message (subject, body, footer) **or** generating only the AI attribution footer to append to an existing commit message |
| `give-ai-some-credit` | `skills/give-ai-some-credit/SKILL.md` | Producing an AI attribution statement for research artifacts other than git commits: READMEs, papers, reports, posters, CRediT tables, disclosure statements |
| `roxygen2-function-documentation` | `skills/roxygen2-function-documentation/SKILL.md` | Writing or updating the roxygen2 documentation header for an R package function |
| `write-repo-readme` | `skills/write-repo-readme/SKILL.md` | Generating or rewriting a `README.md` for a code repository |

### Disambiguation: `git-commit-summary` vs `give-ai-some-credit`

These two skills both produce AI attribution blocks, but they serve different
contexts:

- **Any commit-related attribution** → `git-commit-summary`. This includes
  writing a full commit message from scratch, or generating just the
  `-- AI-assisted or generated content --` footer block to append to an
  existing commit. This is the only entry point for commit attribution.

- **Non-commit research output attribution** → `give-ai-some-credit`. Use for
  READMEs, papers, conference posters, CRediT contributor tables, or any
  disclosure statement that is not a git commit footer.

Trigger phrases that map to `git-commit-summary` (not `give-ai-some-credit`):
"commit footer", "commit message", "AI footer for my commit", "attribution for
this commit", "write a commit".

## Adding or updating skills

Each skill follows the [agentskills.io specification](https://agentskills.io/specification).
When a new skill is added or an existing one is updated, the routing table
above should be updated in the same commit to stay in sync.
