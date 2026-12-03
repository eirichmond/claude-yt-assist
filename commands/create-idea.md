---
description: Turn a video idea (title, two keywords, narrative) into a researched, fact-checked YouTube script in its own folder, ready for the claude-cut pipeline.
argument-hint: "<title> <keyword one> <keyword two> <narrative>"
---

# Create Idea

Input: $ARGUMENTS

Work out four things from the input: the **title**, **keyword one**, **keyword two** and the **narrative** (the rough idea, notes or brain dump). Titles and narratives contain spaces, so read the input for meaning rather than splitting on spaces. If any of the four is missing or ambiguous, ask for it with AskUserQuestion before doing anything else.

## Steps

1. **Brief.** Use AskUserQuestion to pin down the audience brief before any research or writing:
   - What do viewers want to know?
   - What do viewers need to know?
   - What do viewers not need to know?
2. **Folder.** Slugify the title (lowercase, spaces to hyphens, strip anything that isn't slug friendly). Create a folder with that slug in the vault root, and inside it a markdown file with the same slug.
3. **Keyword research.** Run vidIQ keyword research on both keywords and their close variants. Record monthly volume, competition and trend direction for the strongest phrases, and note where word order changes the volume. If vidIQ isn't available, say so in the file and fall back to WebSearch. Google Trends is an optional cross-check only (see `.claude/skills/story-driven-youtube-seo-writer/reference.md`); never block on it. Use vidIQ for keyword data only: don't call its script, outline or voice tools, because `.claude/ELLIOTTRICHMOND.md` is the only source for voice and they pull in transcripts of past videos.
4. **Fact-check.** Verify every factual claim the script will rely on (release dates, version numbers, prices, limits, who announced what). Use primary sources where possible. If a claim can't be confirmed, leave it out or say it plainly as my opinion, and record the detail in the Sources section. Caveats, "strictly speaking" asides and precision notes go in Sources, not in the spoken script.
5. **Write.** Use the `story-driven-youtube-seo-writer` skill to write the script from the narrative and the brief, in the voice of `.claude/ELLIOTTRICHMOND.md`.
6. **Outro.** End the spoken script with the outro from `.claude/partials/outro.md`, verbatim.
7. **Read it back.** Read every spoken line against "How I Actually Talk" in the voice file and rewrite any line that has one of these tells:
   - a neat closer or twist on the end of a sentence or section ("...and it proves nothing")
   - a line that announces a point instead of making it ("Now the honest part", "this is where X earns its keep")
   - a compressed analogy or allusion the listener has to decode
   - a spoken caveat or history-lecture detail that belongs in Sources
   - a catchphrase from the voice file that isn't in the narrative
   - an antithesis, a sweeping generalisation ("nobody ever") or a list of three qualities
   Ask of each line: would Elliott say this to a client over a brew? If not, say it the way he would.
8. **Length.** Count the spoken words (cue lines and headings excluded) and fill in the **Est. length** line at the top.

## Length

Aim for 8 to 12 minutes of speech: roughly 1,200 to 1,800 words of spoken script at 150 words a minute. Go shorter if the topic is genuinely smaller; never pad to hit the range.

## Things the script can't know yet

When the narrative describes something that hasn't happened yet ("I'll see if I can get it cloned", "I'll try it on a big WooCommerce site"), describe the process without claiming a result, and never invent one. List each unknown under **Still to say on camera** in the Sources section so it gets filled in at recording.

## Commands and code

In the spoken lines, say commands, file names and paths the way they'd be read aloud ("reprint dot phar"). Put the exact text in the cue line (`[SCREEN RECORDING: running php reprint.phar pull ...]`) and, where viewers will want to copy it, in the YouTube description.

## File format

The claude-cut pipeline parses this file, so these rules are not optional:

- The spoken script lives under a `## Script` heading and runs until the first `---` line after it. Nothing spoken goes after that `---`, and no `---` appears inside the script.
- Sections inside the script are `###` headings.
- Visual cues sit on their own line, entirely in square brackets, using these labels:
  - `[ON SCREEN: talking head]`
  - `[ON SCREEN: lower third, "text"]`
  - `[SCREEN RECORDING: what is being shown]`
  - `[B-ROLL: what is shown]`
  - `[MG: motion graphic idea]`
- Never put a cue inside a spoken sentence.

Lay the file out in this order:

```
# <Title>

**Target keywords:** `<keyword one>`, `<keyword two>`
**Est. length:** <words> words, about <minutes> minutes

---

## Optimised titles
Five titles, strongest first, each with the main keyword near the front. One line under the list on why the top pick leads, with the vidIQ figures behind it.

### Keyword research
A short table of the phrases checked (monthly searches, competition, trend) and the date, plus a sentence or two on what it means: which word order wins, which modifiers carry volume, and what belongs in tags rather than the title. Say here if vidIQ or Trends weren't available.

## Audience brief
**Want to know:** ...
**Need to know:** ...
**Don't need:** ...

## Script
### Opening
...
(outro last)

---

## YouTube metadata
**Description:** two or three plain paragraphs, keywords used naturally, no hype.
**Tags:** 10 to 15, comma separated.
**Hashtags:** three.

## Sources
Every fact-checked claim with its source URL, plus anything that couldn't be confirmed and how the script softened it.

**Still to say on camera:** results and details the script couldn't know yet.
```
