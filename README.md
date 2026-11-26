# claude-workshop

My workshop for everything I build for Claude: skills, subagents and plugins. Each project gets its own workspace folder under `src/`, sorted by type. A workspace holds both the design work (done with Matt Pocock's skills) and the finished piece, which Claude Code installs from this repo.

## Layout

```
.claude-plugin/marketplace.json   ← lists every finished piece, so this repo installs like a marketplace
.claude/skills/ → .agents/skills/ ← Matt Pocock's skills (the dev tooling), pinned in skills-lock.json
docs/agents/                      ← config for those skills (issue tracker, triage labels, domain docs)
scripts/link-skills.ps1           ← rebuilds the .claude/skills/ links after a move or re-clone
src/
├── skills/                       ← one skill: SKILL.md plus its reference files
│   ├── _template/
│   └── dnd-one-shot/
├── agents/                       ← one subagent: a system prompt in its own context window
│   └── _template/
└── plugins/                      ← several parts that ship together: skills, agents, hooks, MCP servers
    └── _template/
```

Every workspace has the same shape. Only the shipped part differs by type:

```
src/<type>/<name>/
├── README.md         ← what it does and how to use it
├── CLAUDE.md         ← workspace rules + what's in sources/
├── KICKOFF.md        ← first prompt: the grill
├── sources/          ← material I supply (videos, docs, earlier attempts)
│   # the shipped part, depending on type:
├── skills/<name>/SKILL.md                     ← skill
├── .claude-plugin/plugin.json + agents/<name>.md  ← agent
├── .claude-plugin/plugin.json + skills/ agents/ hooks/ …  ← plugin
│   # created as you go:
├── GLOSSARY.md       ← /grill-with-docs: the project's vocabulary
├── docs/adr/         ← /grill-with-docs: hard-to-reverse decisions
├── .scratch/<feature>/  ← /to-spec, /to-tickets: spec + tickets
└── evals/            ← test cases for `claude plugin eval`
```

The shipped part sits where Claude Code looks for it, so every workspace loads as-is with `--plugin-dir` and installs from the marketplace without extra setup. A skill workspace needs no `plugin.json`. An agent workspace has a minimal one, because Claude Code only finds skills without a manifest.

### Which type?

- **Skill:** instructions Claude follows in your own conversation. Start here; most things are skills.
- **Agent:** a task that should run in its own context window and report back, like a review or a broad search, so your main session stays clean.
- **Plugin:** several parts that only make sense together, or anything with hooks or an MCP server.

Hooks, MCP servers and output styles get their own type folder (with a template) the first time one is built on its own. Until then they live inside a plugin.

## Working on a project

Always open the **workspace folder** itself, not the repo root. The grilling, spec and ticket skills write `GLOSSARY.md`, `docs/adr/` and `.scratch/` into the folder Claude Code started in, so the folder you open decides which project they belong to, and each project stays isolated.

- **VS Code:** `code src/skills/<name>`, then start Claude Code in that window.
- **Terminal:** `cd src/skills/<name> && claude`

Claude Code also finds `.claude/skills/` and `CLAUDE.md` in the folders above the one you open, so every workspace gets Matt's skills without its own copy. Type `/` to check that `/grill-with-docs` is listed. The links in `.claude/skills/` are Windows junctions, which hold absolute paths: after moving, renaming or re-cloning the repo, run `scripts/link-skills.ps1` to rebuild them.

### The flow

1. **Grill.** Paste `KICKOFF.md` as your first message. It runs `/grill-with-docs`, which interviews you one round of questions at a time and writes `GLOSSARY.md` and ADRs as decisions settle.
2. **Build.**
   - A skill or agent: write it in the same session. `/writing-for-agents` loads by itself when you edit a skill; it covers frontmatter, descriptions that trigger, and progressive disclosure.
   - A plugin, or anything with several parts: `/to-spec` → `/to-tickets` → `/implement` per ticket (`/clear` between tickets). Run `/ask-matt` if you are unsure which flow fits.
   - A question you can't settle by talking (what the output should look like, say): use `/prototype`.
3. **Try it.** In a second terminal, from the workspace folder: `claude --plugin-dir .`. This loads it for that session only. Names are namespaced by workspace: `/dnd-one-shot:dnd-one-shot`.
4. **Test it.**
   - `claude plugin eval .` runs the cases in `evals/` with and without your work loaded and scores both.
   - `claude plugin validate .` checks the frontmatter (and the manifest, for a plugin).
   - For tuning a skill's description so it triggers reliably, Anthropic's `skill-creator` skill has a description optimizer.
5. **Look back.** `/retro` in the same session suggests changes to this workshop (CLAUDE.md, templates, checks) so the next project goes smoother.

## Using what's built

**Claude Code.** Add this repo as a marketplace once, then install from it:

```
/plugin marketplace add D:/Development/Code/Projects/claude-workshop
/plugin install dnd-one-shot@claude-workshop
```

After changing something, run `/plugin marketplace update claude-workshop`. You can also add the private GitHub repo instead of the local path, as long as `gh` is logged in.

**Claude Desktop / claude.ai.** These take skills, not plugins or agents. Zip the skill folder and upload it in the Skills section of settings:

```powershell
Compress-Archive src/skills/dnd-one-shot/skills/dnd-one-shot dnd-one-shot.zip
```

## Start a new project

1. Pick the type (see [Which type?](#which-type)), then `cp -r src/<type>/_template src/<type>/<name>`.
2. Rename the placeholders (`skills/skill-name/`, or `agents/agent-name.md`, plus the name in `plugin.json` for agents and plugins) and fill in `CLAUDE.md`, `KICKOFF.md` and `README.md`.
3. Put source material in `src/<type>/<name>/sources/`.
4. Add an entry to `.claude-plugin/marketplace.json` (`"source": "./src/<type>/<name>"`) and to the list below.
5. Open the folder (see [Working on a project](#working-on-a-project)) and paste `KICKOFF.md`.

## Projects

### Skills

- [dnd-one-shot](src/skills/dnd-one-shot/): generates a D&D one-shot adventure as a markdown file, following Ginny Di's one-hour one-shot method. _In design._

### Agents

_None yet._

### Plugins

_None yet._
