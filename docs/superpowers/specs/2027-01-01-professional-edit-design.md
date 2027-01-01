# Professional edit of lshort: design

## Intent

"The Not So Short Introduction to LaTeX" was first published in 1995. It has
two main authors, neither of them a native speaker of English, and many
contributors. No professional editor has ever worked on it. We want the text to
read as if one good editor had gone through all of it, with one voice.

The readers are LaTeX novices. Many of them are not native speakers either.

## Goals

- One voice. The authors are "we" throughout, never "I". The reader is "you".
- The personal, slightly cheeky tone of Tobias Oetiker is present in the whole
  book, including the chapters which are dry today.
- Full edit: language errors, rewrites for clarity, factual correctness, and
  updates of dated content.
- The quality stays after the edit: a written style guide and a check in CI.

## Non-goals

- No new topics and no new chapters.
- No new order of chapters. Paragraphs may move inside a chapter.
- No change of layout, fonts, page design, or build system.
- No edit of `src/license.tex` (the GPL text) or of quotations.

## What would make this a failure

- The text becomes smooth and impersonal.
- Jokes get in the way: a novice has to read a sentence twice because of one.
- A rewrite changes a technical statement without anybody noticing.
- The pull requests are so large that they are merged without being read.

## Approaches

- **A. Chapter by chapter (chosen).** Style guide first, then one trial
  chapter, then the others, one pull request at a time. Corrections from one
  review improve the next chapter. The book has a mixed style until the end.
- **B. Topic by topic through the whole book.** Consistent per topic, but the
  reviewer reads the book three times, and a wrong tone is found late.

Tobias Oetiker chose A.

## Decided by the author

- "We" throughout.
- The cheeky tone is his and belongs in the whole book.
- Depth: full edit, including rewrites, correctness, and updates.
- Chapter by chapter.
- This sample has the right tone and the right amount of it:

  > **Before:** In this, case you should use `\RenewDocumentCommand`. It works
  > the same way as the former command, but raises an error if a command with
  > the given name is *not* already defined.
  >
  > **After:** In this case, use `\RenewDocumentCommand`. It is just as fussy,
  > only the other way round: it complains if the command does *not* exist yet.

American spelling was decided earlier, in `CONTRIBUTING.MD`.

## Design

### 1. Style guide

A new file `STYLE.md`, linked from `CONTRIBUTING.MD`. The rules from the "Text"
section of `CONTRIBUTING.MD` move there, so that each rule exists once. It adds:

- **Voice:** "we" and "you", with the sample above and a few original sentences
  from the book as models, for example "turns ugly or stunning, depending on
  your abilities". More models are in the old text, tag `v5.0.6`, directory
  `book/src`.
- **Dose of humor:** at most a light touch per section. The technical statement
  must be complete without the joke. No jokes about groups of people, none that
  need cultural knowledge, none in warnings about data loss or security.
- **Clarity:** short sentences, one idea each, common words, active voice where
  the actor matters. Explain a term where it first appears.
- **Time:** no "recently", "nowadays", or "these days". Give a year or a version,
  or leave it out.
- **Word list:** one spelling per term, for example `Unicode`, `macOS`, `preamble`,
  `customize`, `color`, `behavior`, `center`.

### 2. Language check in CI

- A new job runs `codespell` with its standard and its British-to-American
  dictionaries on the chapters that are already edited. The list of files grows
  with each chapter, so unedited chapters never make CI red.
- Exceptions (command names, foreign words in examples) are in a config file in
  the repository. The same command runs locally through `make spell`.
- The editor settings in `.vscode/settings.json` change from `en-GB` to `en-US`.
- The job is not a required check at first. Making it one is a change of the
  branch protection and is the decision of the repository owner.

### 3. Pull requests, in this order

| No. | Content | Files |
|---|---|---|
| 1 | Style guide and CI check | `STYLE.md`, `CONTRIBUTING.MD`, CI, `Makefile` |
| 2 | Trial: LaTeX Basics | `basics.tex` |
| 3-5 | Real world, in three parts at section borders | `realworld.tex` |
| 6-7 | Mathematics, in two parts | `math.tex` |
| 8 | Bibliographies | `bibliography.tex` |
| 9 | Specialities | `spec.tex` |
| 10 | Graphics | `graphic.tex` |
| 11-13 | Customizing, in three parts | `custom.tex` |
| 14 | Appendices | `appendix.tex`, `deprecated.tex` |
| 15 | Preface, title, thanks, and a last pass for consistency | `overview.tex`, `title.tex`, `contrib.tex`, `copyright.tex` |

The preface comes last because it describes the other chapters. The next pull
request starts after the previous one is merged, because its review changes the
style guide. Review comments about tone go into `STYLE.md` as new rules or models.

### 4. Work on one chapter

Separate commits, in this order, so that each can be reviewed on its own:

1. **Facts and updates.** Check each technical statement against the current
   package documentation, LaTeX News, or a test document. Remove or update dated
   content. Historical facts stay, told as history.
2. **Rewrites** for clarity, voice, and tone.
3. **Small corrections:** spelling, punctuation, word list.

The pull request text lists:

- each technical statement that changed, with its source;
- each passage that was removed, with the reason;
- open questions to the authors. A fact that cannot be confirmed is not changed
  silently; it is listed here.

Open issues that concern the chapter (#56, #59, #60, #80, #81) are read at the
start. Corrections go in; requests for new content stay open.

### 5. What must survive

- Labels, index entries, and citations, unless the text they belong to is removed.
- Code examples and their output, unless they are wrong or outdated. Example
  sentences that contain jokes stay.
- Credits of contributors.

### 6. Checks before a pull request is ready

- CI is green: ChkTeX, the build of all three PDFs, and the language check.
- The build log has no new undefined references and no new overfull boxes
  compared with `master`.
- The labels, index entries, and citations before and after are compared. Each
  difference is explained in the pull request.
- The changed pages of the PDF from CI are looked at, not only the source.
- `CHANGES.md` has an entry that says what readers will notice.

## Left to the builder

- Exact section borders for the split chapters.
- The config format for `codespell` and the exact word list.
- Wording of `STYLE.md`, within the rules above.
