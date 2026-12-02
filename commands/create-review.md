# Create Review {source-file} {cherry-picks} {the-title}

## Parameters

| Parameter | Required | Default                            | Description                                                    |
|-----------|----------|------------------------------------|----------------------------------------------------------------|
| $SOURCE   | Yes      | none                               | path to a markdown file to reference                           |
| $POINTS   | Yes      | none                               | the points to cherry pick from $SOURCE to test/review          |
| $TITLE    | No       | derived from $SOURCE filename      | the title of the review                                        |

If $SOURCE or $POINTS is missing, ask for them before doing anything else.

## Steps

1. Read $SOURCE in full. Extract ONLY the sections/features that match $POINTS — ignore everything else in the document, no matter how interesting.
2. Slugify $TITLE (or the $SOURCE filename if no title given): lowercase, spaces to hyphens, strip anything that isn't slug friendly.
3. Create a folder named with that slug.
4. Inside it, create a markdown file named with the same slug.
5. For each cherry-picked point, use the AskUserQuestion tool to capture:
   - My verdict on that point (works well / mixed / falls short)
   - Any specific observation or opinion I want included
6. Write the review script in the voice and tone of `../ELLIOTTRICHMOND.md`, structured as:
   - **Intro**: one or two sentences stating what is being tested/reviewed and why — no hook, no story, straight in.
   - **The points**: one section per cherry-picked point, in the order given. State what it is, what I tested, and my verdict. Straightforward and positive where earned.
   - **Verdict**: a short closing section giving my overall opinion and who this is for.

## Writing Rules

- Do NOT use the `story-driven-youtube-seo-writer` skill or any storytelling technique. No narrative arcs, no tension building, no anecdotes.
- No lingering over-explanations. Make the point once, in plain terms, and move on. If a point can be made in one sentence, use one sentence.
- Reviews are straightforward and positive in tone — direct opinions, not hedged both-ways takes. Where something falls short, say so plainly and briefly.
- Opinions in the script must come from my answers in step 5, never invented.
- UK English throughout.

## Outro

Append the outro from `../partials/outro.md` to the end of the script, verbatim.
