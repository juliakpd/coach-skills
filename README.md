# agent-skills

Shared agent skills, packaged so other people can install them instead of copying files around.

This repo is **two things at once**, on purpose:

- a **plugin** (`plugins/repo-review/`) — installable on its own
- a **marketplace** (`.github/plugin/marketplace.json`) — an index, so more plugins can be added later

## What's in it

| Plugin | Skills | What it does |
|---|---|---|
| `repo-review` | `context-review`, `review-feedback` | Review a repo's agent context files, then turn the findings into feedback someone can act on |

## The idea

The **method** is the asset: a skill is a plain Markdown file (`SKILL.md`), and every code-side tool
reads those — GitHub Copilot, OpenCode, Claude Code, Cursor. The **plugin wrapper** is
tool-specific and disposable. So the method is written once, and the packaging is cheap to redo if
the tool landscape moves.

That is what keeps this tool-agnostic without having to pick a winner first.

## Try it without pushing anything

A marketplace can be a local path, so the whole thing is testable before this repo exists anywhere
remote. No account, no approval, no infrastructure:

```bash
copilot plugin marketplace add /Users/<you>/Developer/agent-skills
copilot plugin marketplace browse agent-skills
copilot plugin install repo-review@agent-skills
copilot plugin list
```

Then in any repo: `copilot`, and ask for the review. The skills load on demand.

To undo: `copilot plugin uninstall repo-review` and
`copilot plugin marketplace remove agent-skills`.

## Share it with someone else

Once it's pushed, there are two ways in. Both work; the first needs no marketplace at all.

**Install the plugin straight from the repo:**

```bash
copilot plugin install <owner>/agent-skills:plugins/repo-review
```

**Or register the marketplace, then browse:**

```bash
copilot plugin marketplace add <owner>/agent-skills
copilot plugin marketplace browse agent-skills
copilot plugin install repo-review@agent-skills
```

## Adding a plugin

1. `plugins/<name>/plugin.json` — only `name` is required (kebab-case). `skills`, `agents`,
   `hooks`, `mcpServers` point at where those live; they default to `skills/`, `agents/`,
   `hooks.json`, `.mcp.json`.
2. Skills go in `plugins/<name>/skills/<skill-name>/SKILL.md`, each with `name` and `description`
   in the frontmatter. The description is how the agent decides when to load it, so write it as a
   trigger, not a title.
3. Add an entry to `.github/plugin/marketplace.json` with a `source` pointing at the plugin folder.
4. Bump the version in both files when the content changes, otherwise nobody can tell what they have.

## House rules

- **Name-free.** No client names, no colleagues' names, no confidential specifics. This repo is
  meant to be shareable, and that only stays true if it's true from the start.
- **One canonical copy.** A skill lives in exactly one place. If it also has to exist somewhere
  else, that copy is downstream and gets re-synced, never edited in place.
- **Method in Markdown, packaging around it.** Anything tool-specific belongs in the wrapper, not
  in the skill text.

## Status

Early. The point right now is to find out whether anyone actually reuses a skill someone else
wrote. If nobody does, distribution was never the bottleneck and this stays small.
