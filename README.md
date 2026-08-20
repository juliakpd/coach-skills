# Coach Skills Marketplace

Reusable agent skills for coaching work, packaged so other people can install them instead of
being sent files.

## Skills vs plugins vs marketplace

The names are confusing, so once, plainly:

- A **skill** is a single procedure in a Markdown file (`SKILL.md`). This is the thing you actually
  use, and the thing worth writing.
- A **plugin** is a box holding one or more skills (it can also hold agents, hooks and MCP servers).
  It carries a version.
- A **marketplace** is a shelf listing plugins. It is just a repo with a `marketplace.json` index.

So: this is a marketplace of plugins, and the plugins contain skills. The name says "skills" because
that is what you get out of it.

## What's on the shelf

| Plugin | Skills | What it does |
|---|---|---|
| `repo-review` | `context-review`, `review-feedback` | Review a repo's agent context files, then turn the findings into feedback someone can act on |

## Where can this be used, and how

### GitHub Copilot Mac app — no terminal needed

1. Settings → **Plugins** → **Add marketplace**
2. Enter this repository
3. Pick `repo-review` and install

Skills then show up under **Skills** and load themselves when relevant. This is the easiest route
if you do not work in a terminal.

### GitHub Copilot CLI

```bash
copilot plugin marketplace add <owner>/coach-skills
copilot plugin marketplace browse coach-skills
copilot plugin install repo-review@coach-skills
```

Or skip the marketplace entirely and install the plugin straight from the repo:

```bash
copilot plugin install <owner>/coach-skills:plugins/repo-review
```

Updating, listing, removing:

```bash
copilot plugin update repo-review     # or --all
copilot plugin list
copilot plugin uninstall repo-review
```

The app and the CLI share one store, so anything installed in one shows up in the other.

### Any single repo, with no install at all

Copy a `SKILL.md` into that repo at `.github/skills/<skill-name>/SKILL.md` and commit it. Both the
app and the CLI read that folder, so the skill travels with the repo.

Use this when a skill only makes sense for one project. The catch: there is no version, so copies
drift. For anything shared by more than one person, prefer the marketplace.

### Other tools

Skills are plain Markdown, and `AGENTS.md` is read natively by OpenCode, Claude Code and Cursor
too. The skill text carries over; only the packaging is tool-specific. That is the point of keeping
the method in Markdown.

## Adding a plugin

1. `plugins/<name>/plugin.json` — only `name` is required (kebab-case). `skills`, `agents`, `hooks`
   and `mcpServers` say where those live, defaulting to `skills/`, `agents/`, `hooks.json`,
   `.mcp.json`.
2. Skills go in `plugins/<name>/skills/<skill-name>/SKILL.md`, each with `name` and `description`
   in the frontmatter. The description is the trigger the agent matches on, so write it as a
   trigger, not a title.
3. Add an entry to `.github/plugin/marketplace.json` pointing at the plugin folder.
4. Bump the version in both files whenever the content changes, otherwise nobody can tell what they
   are running.

## House rules

- **Name-free.** No client names, no colleagues' names, no confidential specifics. This repo is
  public, and that only stays safe if it is true from the first commit.
- **One canonical copy.** A skill lives in exactly one place. Copies elsewhere are downstream and
  get re-synced, never edited in place.
- **Method in Markdown, tool details in the wrapper.** Nothing tool-specific belongs in the skill
  text.

## Status

Early, and deliberately small. The open question is whether anyone actually reuses a skill someone
else wrote. If nobody does, distribution was never the bottleneck and this stays as it is.
