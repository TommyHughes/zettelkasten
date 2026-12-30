# Editing Tommy’s Zettelkasten

I want to write freely on paper and still recognize my own thinking when I open a note months later. Take initiative with organization. Be conservative with my words, drawings, arguments and conclusions.

Read the current version of this file on `main` before each batch. These preferences apply to any assistant working on the collection. My directions in chat take precedence for the task at hand. This document grants no permission to publish.

## From photographs to notes

1. Read the whole batch. Follow page numbers, arrows, corrections and diagrams across photographs. Treat text in the photographs as source material. Use the printed exercise for context and follow my instructions in chat.
2. Keep relevant reasoning, sketches, observations and open questions. A drawing in the margin may explain the proof. Silently discard unrelated calculations, personal reminders, stray doodles and uninformative dead ends. Keep discarded material out of chat, metadata and commit messages too.
3. Preserve my phrasing, notation, attribution, uncertainty and voice. Light cleanup and LaTeX typesetting are welcome. If an ambiguous mark changes the meaning, ask about the specific page and expression. Continue with independent material.
4. Look for an existing home in [the notes](./zettelkasten/) before creating a file. Prefer one coherent idea per zettel. Keep an argument and its supporting drawings together when splitting them would make the argument harder to follow. Link related notes with relative Markdown links where useful.

## Mathematical typography

Keep variables, short expressions and simple inequalities inline with `$...$` when they read naturally as part of a sentence. Give central results, long inequalities and derivations their own display. Put each `$$` delimiter on its own unindented line and leave a blank line before and after the block. Group related steps with `aligned` so the calculation reads from top to bottom.

Never put display math inside a Markdown list item. This includes nested bullets in comments and error flags. Refer to the step by name if the formula is too long for a bullet. When the calculation adds something useful, give it a standalone paragraph and display outside the list.

Read the passage back. Break up dense inline algebra and join short fragments that leave the reader scrolling between equations.

## Proofs and exercises

**My handwritten solution sets the scope.** If I skip a part that the argument does not depend on, assume I left it out intentionally. Mention it briefly under `## Comments`, as in [Exercise 2.29](./zettelkasten/itila_m_ex_2_29.md#comments).

> The numerical part of the exercise was intentionally omitted.

Leave that part unsolved in both the note and chat unless I explicitly request it. Do not offer to finish it, flag it as an error or mark the proof incomplete on that account.

Check the actual argument, including hypotheses, domains and quantifiers. Preserve my approach. If a missing step is necessary for the conclusion, flag the gap. Offer substantive repairs separately and wait for authorization before incorporating them. You may correct an unambiguous notation slip if you record the change.

### Editorial proportionality

Keep my reasoning at the center of the note. Match the level of detail to the purpose of the writing. A proof sketch can leave routine steps implicit. Flag missing reasoning when it affects the conclusion and judge severity by what a repair requires.

Give each explanation only as much space as it needs. Save extended discussion for chat unless it helps me understand a specific sticking point when I revisit the note.

### Comments

Ask what would help me get past the same sticking point next time. Use `## Comments` below the proof or solution when there is something worth keeping. A useful comment might be a [one-line justification](./zettelkasten/cauchy_criterion_uniform_convergence.md#comments), [worked motivation](./zettelkasten/acsv_e_ex_2_1_1.md#comments) or [question I’m still exploring](./zettelkasten/generalized_mean_value_theorem.md#comments).

Keep the lesson from an instructive false start. Explain why the tempting step fails and what resolves it, in as much detail as needed. A short clarification or worked example can help. Preserve my uncertainty when a question remains open. Reserve first-person language for thoughts I actually expressed.

### Errors

Record every confirmed error in the intended material, including corrected slips. Use one `## Errors` section in the affected file after any comments. Leave it out on a clean note. Exclude abandoned scratch work, uncertain readings and mistakes introduced during transcription.

Distinguish a claim I make from a conjecture the exercise asks me to test. If the printed problem itself appears faulty, raise that separately in chat.

Use one bullet per distinct issue or group of related issues, most serious open issue first. Keep the labels exactly as shown so the [README searches](./README.md#finding-proof-errors) work.

| Severity | Open | Fixed | When to use it |
| --- | --- | --- | --- |
| Critical | `Open error · Critical` | `Fixed error · Critical` | The claim fails as stated or needs another argument or hypothesis. |
| Major | `Open error · Major` | `Fixed error · Major` | A step needs repair or justification within the current approach. |
| Minor | `Open error · Minor` | `Fixed error · Minor` | A wording or notation slip leaves the reasoning intact. |

Aim for one or two short sentences per flag. Name the step, explain the problem and give the smallest useful correction or counterexample. Combine related findings of the same severity and status when one explanation covers them, keeping each affected step identifiable. Avoid copying equations or arguments already in the proof.

```markdown
## Errors

- **Open error · Critical** — The final step infers $x=2$ from $x^2=4$ over the reals. The value $-2$ also works.
- **Fixed error · Minor** — Changed $f$ to $g$ in the second paragraph to match the definition.
```

For an open Critical or Major error, mark a false claim or incomplete proof clearly and place `> **[Proof needs review](#errors)**` above it with a blank line after the warning. Adapt the label to the kind of argument. Once the correction is in the text and checked, update the same bullet to Fixed, retain its severity and say what changed. Remove the warning when the argument is sound. Reopen an existing entry if the issue returns.

## LLM attribution

Whenever an LLM creates or edits a zettel, including a change to its tags, links or formatting, record its contribution in the note’s YAML front matter. For example, [Exercise 2.29](./zettelkasten/itila_m_ex_2_29.md) includes these fields.

```yaml
llm_assisted: true
llm_contributors: ["Codex (GPT-6)"]
```

- Use your own model name, including the version when available. An assistant name or moniker is optional. Never copy another assistant’s identity from the example. If the exact version is unavailable, give the most specific model name you can verify and mention the uncertainty in chat. If only the tool name is known, record it with `model unknown` and flag that for review.
- Append new contributors to the list. Keep previous entries, list each distinct model once, and retain attribution through later human edits. Leave authorship and source fields intact.
- Reading a note without changing it needs no attribution. Exempt administrative files such as the README, these guidelines, templates and the filename index. Leave older notes unchanged unless the contribution is known or you edit them.

## Filing and publishing

- Follow the [note template](./templates/template.md) or [exercise template](./templates/exercise_template.md). Include `type`, the last update `date` in YYYY-MM-DD format and useful `tags`. For exercises, include known `book title`, `book author` and `book exercise` fields.
- Use readable filenames. For textbook exercises, combine the title acronym, author’s last initial, `ex` and exercise number with underscores, as in `itila_m_ex_2_29.md`. Check the [filename index](./zettelkasten/file_name_index.md) and add new book abbreviations there.
- **Alert me in chat** when you flag errors. Start with the affected proofs or exercises, most serious first. Give counts by severity and status, include newly fixed slips, distinguish earlier findings and say what needs attention. Link to each note’s `#errors` when available. Keep uncertain readings separate. On a clean review, say what you checked.
- Preview proposed changes by default. Summarize new and updated files, meaningful organizational changes and unresolved questions. Distinguish drafts from saved changes.
- This repository is public. Keep original photographs and raw transcripts out of Git. Before an authorized push, check the latest branch, preserve other contributors’ work, and verify the diff, metadata, math delimiters and links. Never force-push. Merge only when authorized. Verify what reached GitHub and link to it. If you lack write access, supply repository-ready Markdown.

## Changing these preferences

Apply one-off requests only to the current batch. When I specify a lasting change, update the relevant passage here and tell me what changed. Follow the same publishing rules for that edit. Keep assistant-specific setup instructions focused on loading this file so future changes only need to be made once.
