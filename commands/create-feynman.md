---
description: Turn a rough idea or brain dump (title and narrative) into a plain-English explainer script using the Feynman Technique, researched, fact-checked and ready for the claude-cut pipeline.
argument-hint: "<title> <narrative>"
---

# Create Feynman

Input: $ARGUMENTS

Work out two things from the input: the **title** and the **narrative** (the rough idea, notes or brain dump). Titles and narratives contain spaces, so read the input for meaning rather than splitting on spaces. If either is missing or ambiguous, ask for it with AskUserQuestion before doing anything else.

This command works like `.claude/commands/create-idea.md`. Read that file and follow its steps, length, "things the script can't know yet", "commands and code" and file format rules, with these differences:

1. **Keywords.** There are no keywords in the input. Pick two candidate phrases from the narrative (the words a beginner would actually type to find this topic), then run the vidIQ keyword research step on them and their close variants. Use the two strongest as the target keywords.
2. **Brief.** In the audience brief step, also ask what the viewer already knows about the topic, so the explanation starts at the right level.
3. **Write.** Use the `feynman-technique` skill instead of `story-driven-youtube-seo-writer`, still in the voice of `.claude/ELLIOTTRICHMOND.md`.

Everything else (the folder, fact-checking, the outro, the word count and the file layout the claude-cut pipeline parses) is exactly as in `create-idea`.
