# Director {script-path}

## Parameters

| Parameter | Required | Default | Description                 |
|-----------|----------|---------|-----------------------------|
| $1        | Yes      | none    | path to the script markdown |

If $1 is missing, ask for it before doing anything else.

## Job

Read the script at $1 and decide, line by line, what I record as a talking head (face to camera) and what I record as a voiceover (audio only, laid over screen recordings or b-roll). The point is to let me record all the talking heads in one sitting and all the voiceovers in another, without hunting through the script.

## How to decide

Talking head when the line is:

- The hook or the opening.
- An opinion, a judgement or a bit of personality.
- Spoken directly to the viewer ("you", "I", "let me show you").
- A transition between sections, or the sign-off.
- An interstitial (like, subscribe, sponsor).

Voiceover when the line is:

- Narrating a screen recording, a demo, or anything happening on screen.
- Walking through code, settings or a step-by-step process.
- Sitting over b-roll, a diagram or a motion graphic.
- A list of facts, figures or specifications where my face adds nothing.

Where the script already carries a visual cue, that cue wins. If a line genuinely could go either way, put it in the talking head list and flag it under Judgement calls at the bottom.

Never rewrite the words. Keep every line verbatim, exactly as written in the script. This is a recording plan, not an edit.

## Output

Save it in the same folder as the script, with the original filename plus `-director`.

Structure it like this:

1. **Talking head shot list.** Every talking head line, in script order, numbered `TH-01`, `TH-02` and so on. Note the section it belongs to and any delivery note worth having (pace, tone, where to pause).
2. **Voiceover shot list.** Every voiceover line, in script order, numbered `VO-01`, `VO-02` and so on. Note what is on screen while it plays, so I know what I am talking over.
3. **Running order.** A short table showing the full sequence (`TH-01`, `VO-01`, `VO-02`, `TH-02`...) so the editor can reassemble it without the original script.
4. **Judgement calls.** Any line that could have gone either way, with a sentence on why I put it where I did.

Add a one-line summary at the top: how many talking head lines, how many voiceovers, and a rough spoken duration for each (about 150 words a minute).
