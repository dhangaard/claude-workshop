## Workspaces

Everything I build lives under `src/<type>/<name>/` (types: `skills`, `agents`, `plugins`), one isolated workspace per project, opened as its own folder. Its `CLAUDE.md` says what it is and what's in its `sources/`. Read and change only the workspace you were opened in; leave the others alone.

## Agent skills

The docs below live in the repo-root `docs/agents/`.

### Issue tracker

Issues live as local markdown files under `.scratch/<feature>/` inside the workspace folder. See `docs/agents/issue-tracker.md`.

### Triage labels

Default vocabulary: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

One context per workspace: each `src/<type>/<name>/` has its own `GLOSSARY.md` and `docs/adr/`, at the workspace folder's root. See `docs/agents/domain.md`.
