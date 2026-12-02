# Create Community Post $SCRIPT

## Parameters

| Parameter   | Required | Default | Description                                                                              |
|-------------|----------|---------|------------------------------------------------------------------------------------------|
| $SCRIPTS    | Yes      | none    | Path(s) to one or more existing script markdown files to base the post on                |
| $VIDEO_URLS | Yes      | none    | The published YouTube URL(s) — one per script, in the same order as the scripts provided |
| $FORMAT     | No       | none    | Optional flag: `poll` or `quiz` — adds an interactive element to the post                |

If either $SCRIPTS or $VIDEO_URLS are missing, ask for them before doing anything else. If the number of URLs doesn't match the number of scripts, ask the user to clarify which URL belongs to which script before proceeding.

You may receive more than one script (e.g. two related videos). Read all of them before writing anything.

## Steps

1. Read every $SCRIPT file provided. Extract:
   - The core topic and argument of the video
   - Any secondary links, resources, or related videos already referenced in the script
   - The target keywords (used to inform tone and framing, not to stuff into the post)

2. Use the AskUserQuestion tool to confirm the following before writing:
   - Is there a specific angle or takeaway from the video you want to lead with?
   - Are there any additional links to include (e.g. a related video, a blog post, a product page)?
   - Should this post drive a specific action (subscribe, comment, visit a link)?

3. Write the community post following the rules below, applying any $FORMAT behaviour as described in the Format Flags section.

4. Save the post as `community-post.md` inside the same folder as the primary $SCRIPT file.

---

## Writing Rules

Apply the voice, tone, and language patterns from `../ELLIOTTRICHMOND.md` and the narrative principles from `../skills/story-driven-youtube-seo-writer/SKILL.md`. Specifically:

- **Lead with a hook.** Open with a plain, strong sentence that earns the reader's attention — a sharp observation, a confession, or a direct question. No "Hey everyone!" No filler.
- **Be conversational, not promotional.** This is a community post, not a press release. Write like Elliott is talking to someone who already watches the channel.
- **Make one clear point.** Community posts are short. Pick the most interesting or useful thing from the video and build around that. Don't summarise the whole video.
- **Include video URLs naturally.** Don't just drop links at the end. Weave each one in where it's relevant — e.g. "Full video on that is here: [URL]" or "I cover this in detail here: [URL]". If there are multiple videos, each should earn its place in the post; don't list them all mechanically at the bottom.
- **Include any secondary links** extracted from the script where relevant — but only if they add genuine value to the reader, not just to pad the post.
- **End with a low-friction CTA.** Invite a comment or reaction. Keep it brief and natural. Examples: "Curious what's in your workflow at the moment — drop it in the comments." or "Let me know if this is something you've run into."
- **Length:** Aim for 100–180 words. Community posts are not essays. If it's longer than that, cut it.
- **British English throughout.**
- **No em-dashes.** Use parentheses or rewrite.
- **No bullet-point overload in the post itself.** Prose first. A short list is fine if the content genuinely calls for it.
- **No filler phrases.** "In today's digital landscape" and similar should never appear.

---

## Format Flags

### `poll`

Add a community poll to the post. Write a single, direct question based on the video content — something with a clear opinion split that will generate genuine responses. Provide 2–4 short answer options. The poll should feel like a natural extension of the post, not a tacked-on afterthought. Place it after the main body text, before any CTA.

Example poll format (for the saved file):

```
📊 POLL
[Question]
- Option A
- Option B
- Option C
```

### `quiz`

Add a true/false quiz question at both the top and bottom of the post body. The question must be crafted so that **True is always the correct answer** — it should test or reinforce something factual from the video content. Both instances use the same question; the bottom one reveals the answer.

Top (question only):
```
🧠 True or False: [Statement based on video content]
```

Bottom (with answer):
```
🧠 Answer: True — [One plain sentence explaining why, drawn from the video]
```

The quiz question should be genuinely interesting, not trivially obvious. It should make someone think for a second before they confirm what they just learned.

---

## Output Format

The saved `community-post.md` should contain:

```
# Community Post: [Short title based on video topic]

**Videos referenced:**
- [Title of video 1]: [URL]
- [Title of video 2]: [URL] (if applicable)

**Format:** [None / Poll / Quiz]

---

[The community post text, ready to copy-paste into YouTube Studio]
[Quiz question at top if $FORMAT=quiz]
[Post body]
[Poll block if $FORMAT=poll]
[CTA]
[Quiz answer at bottom if $FORMAT=quiz]

---

**Secondary links included:**
- [Any additional URLs referenced, or "None" if none]
```
