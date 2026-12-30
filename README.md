# Tommy's Zettelkasten

This is where I take notes I'd like to keep. To give this zettelkasten the room that it needs to grow organically, only minimal formatting requirements will be required. The idea is to reduce formatting and linking fatigue. Don't worry if ideas don't get linked up like they should. Just do your best to take good notes, and add meaningful meta data for lookup.

## How I use LLMs

Large language models (LLMs) handle most of the upkeep of this Zettelkasten. They transcribe my handwritten notes, typeset the math, organize and link zettels, and flag possible errors. They also sometimes rephrase parts of my notes and proofs, so the wording here can differ from what I wrote by hand.

I keep my [editing guidelines](./ZETTEL_GUIDELINES.md) here so that every assistant can follow the same preferences as they evolve.

## Finding proof errors

[All open errors](https://github.com/search?type=code&q=repo%3ATommyHughes%2Fzettelkasten%20path%3Azettelkasten%2F%20content%3A%22Open%20error%22) · [Critical](https://github.com/search?type=code&q=repo%3ATommyHughes%2Fzettelkasten%20path%3Azettelkasten%2F%20content%3A%22Open%20error%20%C2%B7%20Critical%22) · [Major](https://github.com/search?type=code&q=repo%3ATommyHughes%2Fzettelkasten%20path%3Azettelkasten%2F%20content%3A%22Open%20error%20%C2%B7%20Major%22) · [Minor](https://github.com/search?type=code&q=repo%3ATommyHughes%2Fzettelkasten%20path%3Azettelkasten%2F%20content%3A%22Open%20error%20%C2%B7%20Minor%22) · [Fixed](https://github.com/search?type=code&q=repo%3ATommyHughes%2Fzettelkasten%20path%3Azettelkasten%2F%20content%3A%22Fixed%20error%22)

Each zettel keeps its own `## Errors` section when needed. Follow **Proof needs review** above an incomplete argument to jump there. Each bullet identifies the step, explains the problem and gives a way to check it. Intuition and lessons from false starts go in `## Comments`.

| Flag | What it means |
| --- | --- |
| **Critical** | The claim fails as stated, or the proof needs a different argument or hypothesis. |
| **Major** | A step needs a mathematical repair or justification within the current approach. |
| **Minor** | A slip in notation or wording leaves the reasoning intact. |

For example, a note might flag this step under `## Errors`.

- **Open error · Critical** — The last line concludes $x=2$ from $x^2=4$ over the reals. The value $-2$ also works.

Once the correction has been checked, the same bullet becomes `Fixed error · Critical` and records what changed.

The links above search the notes on GitHub. To check a local copy, search the `zettelkasten/` folder for `Open error` or run `git grep -nF 'Open error' -- zettelkasten/`.

## Formatting

Files will *affectionately* be called "zettels".

Zettels are typically .md files. Sometimes other file types are needed and might be considered a zettel, but these would be exceptions (like a .pdf with a diagram of some sort).

There should be a preference on giving each zettel a readable name, but it is not required.

Each (typical) zettel requires a short YAML front matter section with the following tags,

**type:** *What type of zettel is this?*

**date:** *The most recent update associated with the notes.*

**tags:** *key words associated with the zettel. Keep tenses simple but don't torture the word to do so.*

These three fields apply to all notes. When an LLM creates or edits a note, it also sets `llm_assisted: true` and adds its model name to `llm_contributors`. [Find flagged notes](https://github.com/search?type=code&q=repo%3ATommyHughes%2Fzettelkasten%20path%3Azettelkasten%2F%20content%3A%22llm_assisted%3A%20true%22) or see the [attribution guidelines](./ZETTEL_GUIDELINES.md#llm-attribution) for an example. Older notes may predate this convention.

Additional fields are welcome when useful.

### File Naming Conventions

There are no strict requirements for file names, but below includes a list of how typical cases might be handled.

- Exercises from a Textbook
    - `title_acronym`_`lastinitial`_`ex`_`number`.md
        - For example "Advanced Calculus of Several Variables" by C.H. Edwards Jr. Exercise 2.1.1 would be titled `acsv_e_ex_2_1_1.md`