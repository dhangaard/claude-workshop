# Skill workspace: dnd-one-shot

This folder is a self-contained workspace for building the `dnd-one-shot` skill. Treat **this folder** as the root: `GLOSSARY.md`, `docs/adr/` and `.scratch/` go here, next to the skill itself.

- Read and change only files in this folder. Other folders under `src/` are separate projects.
- What ships is `skills/dnd-one-shot/`: its `SKILL.md` plus any template or reference files it points to. Everything else here is design material.
- Test cases for `claude plugin eval` go in `evals/`.
- `archive/` holds the first attempt (its SKILL.md and a sample adventure). This skill is designed from scratch: open `archive/` only when I ask to compare against it.

## Goal

A skill that asks the user zero or a few questions, then writes a complete D&D one-shot adventure as a markdown file a DM can run from, structured by Ginny Di's one-hour one-shot method. It replaces an earlier attempt built in Claude Desktop from a single prompt; this version is designed by grilling, to fit how I actually prep and run games.

## Sources

See `sources/README.md`. The method in the video is the spec for the adventure's structure: follow its steps and terms rather than generic one-shot advice.
