# Domain Docs

How the engineering skills should consume this repo's domain documentation.

## Layout: one context per workspace

This repo is a collection of isolated workspaces under `src/<type>/<name>/` (types: `skills`, `agents`, `plugins`). Each workspace is its own domain context, with its docs at the workspace folder's root:

```
/
├── docs/agents/                       ← these setup docs (shared)
└── src/
    └── skills/
        └── dnd-one-shot/
            ├── GLOSSARY.md
            ├── docs/adr/
            │   └── 0001-....md
            └── .scratch/
```

There is no repo-root `GLOSSARY.md`, `GLOSSARY-MAP.md` or `docs/adr/`. Treat the workspace you were opened in as the root for these files.

## Before exploring, read these

- **`GLOSSARY.md`** at the current workspace's root.
- **`docs/adr/`** at the current workspace's root: read ADRs that touch the area you're about to work in.

Don't read another workspace's glossary or ADRs. Its terms and decisions don't apply here.

If any of these files don't exist, **proceed silently**. Don't flag their absence and don't suggest creating them upfront. The `/domain-modeling` skill (reached via `/grill-with-docs` and `/improve-codebase-architecture`) creates them in the workspace root when terms or decisions actually get resolved.

## Use the glossary's vocabulary

When your output names a domain concept (in an issue title, a refactor proposal, a hypothesis, a test name), use the term as defined in `GLOSSARY.md`. Don't drift to synonyms the glossary explicitly avoids.

If the concept you need isn't in the glossary yet, that's a signal: either you're inventing language the project doesn't use (reconsider) or there's a real gap (note it for `/domain-modeling`).

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

> _Contradicts ADR-0007 (event-sourced orders), but worth reopening because…_
