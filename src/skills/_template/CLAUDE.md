# Skill workspace: {skill-name}

This folder is a self-contained workspace for building the `{skill-name}` skill. Treat **this folder** as the root: `GLOSSARY.md`, `docs/adr/` and `.scratch/` go here, next to the skill itself.

- Read and change only files in this folder. Other folders under `src/` are separate projects.
- What ships is `skills/{skill-name}/`: its `SKILL.md` plus any reference files, templates or scripts it points to. Everything else here is design material.
- Test cases for `claude plugin eval` go in `evals/`.

## Goal

{What the skill does, who runs it, and where: Claude Code, Claude Desktop, claude.ai.}

## Sources

See `sources/README.md`. Ground the design in these before relying on general knowledge.
