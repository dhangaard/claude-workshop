# Kickoff prompt

Open this folder in Claude Code and paste the block below as the first message (it starts with `/grill-with-docs`). Fill in or delete the bracketed parts first.

```text
/grill-with-docs I want to build a D&D one-shot generator from scratch: a skill that writes a complete one-shot adventure as a markdown file, structured by Ginny Di's one-hour one-shot method.

Read CLAUDE.md and sources/README.md first, then the method (sources/ginny-di-one-hour-one-shot.md).

What I want:
- It asks me zero or a few questions before generating. Grill me on which questions, and when it should ask none and just roll with it.
- The output is a markdown file I can run the session from: [table-ready / printable / for Obsidian / ...].
- Runs in: [Claude Code / Claude Desktop / both].
- Language of the adventure: [English / Danish / ask each time].

Use the video's terms for the parts of a one-shot in GLOSSARY.md. Grill me on when the skill should trigger, too: whether Claude may fire it on its own or only when I type it. When the grill is done, propose the skill's file layout (SKILL.md plus any template or reference files) before writing it.
```
