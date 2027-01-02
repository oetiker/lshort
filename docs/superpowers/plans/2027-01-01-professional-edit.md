# Professional Edit Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Put the style guide and the spelling check in place, and edit the chapter "LaTeX Basics" as the trial for the whole book.

**Architecture:** Two pull requests. The first adds `STYLE.md` and `make spell` with a CI job. The second edits `src/basics.tex` in separate commits for facts, rewrites, and small corrections. The other chapters follow the recipe at the end; each gets its own short plan after the trial, because the review of the trial changes the rules.

**Tech Stack:** LuaLaTeX, GNU make, GitHub Actions, codespell 2.4.3 (locally through `uvx`, in CI through `pipx install`).

**Spec:** `docs/superpowers/specs/2027-01-01-professional-edit-design.md`

## Global Constraints

- The authors are "we", never "I". The reader is "you". People in general are "they", never "he".
- American spelling. Serial comma. Title case in headings. Punctuation outside the quotation marks unless quoted.
- At most a light joke per section. The technical statement is complete without it. No jokes about groups of people, none that need cultural knowledge, none in warnings about data loss or security.
- No "recently", "nowadays", "these days".
- Labels, index entries, citations, code examples, example jokes, and credits survive, unless the text they belong to is removed or wrong.
- No new topics, no layout change. The only build system change is `make spell`.
- A fact that cannot be confirmed is not changed silently. It is listed in the pull request.
- Lines up to 80 characters. Only files named in the task are staged.
- Pull requests are merged only after Tobias Oetiker says yes to that pull request.

## Review Focus

- A rewrite silently changes a technical statement: each changed statement is in the pull request with its source (Tasks 3 and 5).
- A label or index entry disappears, and a reference in another chapter breaks: markup comparison (Task 5).
- The spelling check "corrects" code such as `multline`: ignore patterns with a test (Task 2).
- An edited example no longer compiles, or its output moves off the page: PDF build and a look at the pages (Task 5).
- Humor makes a sentence hard for a non-native novice: read-through by a fresh reader (Task 4).

---

## Pull request 1: style guide and spelling check (branch `professional-edit`)

### Task 1: Style guide

**Files:**
- Create: `STYLE.md`
- Modify: `CONTRIBUTING.md` (section "Text"), `MANIFEST`, `.vscode/settings.json`
- Rename: `.vscode/ltex.disabledRules.en-GB.txt` to `.vscode/ltex.disabledRules.en-US.txt`

**Interfaces:**
- Produces: `STYLE.md` with the sections Voice, Humor, Clarity, Time, Mechanics, Word List, Examples of the Tone. Later tasks follow it, and add review comments to it as rules.

- [ ] **Step 1:** Write `STYLE.md` from design section 1 and the Global Constraints. Move all rules from "Text" in `CONTRIBUTING.md` to Mechanics, unchanged in meaning. The spelling rule becomes "Use American spelling (`center`, `color`)", because the spelling check also reads this file. Examples of the Tone holds the `\RenewDocumentCommand` before/after sample and three original sentences: "turns ugly or stunning, depending on your abilities", "to protect your sanity", and the hamster who never grasps Logical Markup. The word list names only the correct form of each term.
- [ ] **Step 2:** Replace the "Text" section in `CONTRIBUTING.md` by one sentence that links to `STYLE.md`. Add `STYLE.md` to `MANIFEST`.
- [ ] **Step 3:** Change both `en-GB` values in `.vscode/settings.json` to `en-US` and rename the rules file with `git mv`.
- [ ] **Step 4:** Check: `git grep -n "en-GB" -- .vscode` prints nothing, and every bullet of the old "Text" section has its counterpart in `STYLE.md`.
- [ ] **Step 5:** Commit: "Add a style guide for the text of the book".

### Task 2: Spelling check

**Files:**
- Create: `.codespellrc`
- Modify: `Makefile`, `.github/workflows/CI.yml`

**Interfaces:**
- Produces: `make spell`, and the make variable `SPELL_FILES`, to which each finished chapter is added.

- [ ] **Step 1:** Write `.codespellrc`: `builtin = clear,rare,en-GB_to_en-US`, and an `ignore-regex` that covers `multline`, `\metre`, `\litre`, the bare word `tothe`, and the argument of `\DeclareSIUnit`.
- [ ] **Step 2:** Add to the `Makefile`: `CODESPELL ?= uvx codespell@2.4.3`, `SPELL_FILES = STYLE.md CONTRIBUTING.md`, and the phony target `spell` that runs `$(CODESPELL) $(SPELL_FILES)`.
- [ ] **Step 3:** Test that it finds errors: `make spell SPELL_FILES=src/basics.tex` fails and lists `standardised` and `behaviour`.
- [ ] **Step 4:** Test the exceptions: `make spell SPELL_FILES=src/math.tex` does not list `multline`, `\metre`, or `tothe` (also not in `\csi{tothe}`, line 1199), but still lists `litre` in normal text (about lines 1457 to 1463).
- [ ] **Step 5:** `make spell` passes.
- [ ] **Step 6:** Add the CI job `spell` ("Check Spelling"): `ubuntu-latest`, `actions/checkout@v7`, `pipx install codespell==2.4.3`, `make spell CODESPELL=codespell`, without `needs: skip_check`.
- [ ] **Step 7:** Commit: "Add a spelling check for the edited files". Push, open the pull request, and wait for CI. The job "Check Spelling" and the two required jobs must pass.

The `result` artifact of this CI run is the baseline for Task 5, because this pull request does not change the book. It needs no entry in `CHANGES.md`, because readers notice nothing.

---

## Pull request 2: LaTeX Basics (branch `edit-basics`, after the merge of pull request 1)

### Task 3: Facts and updates

**Files:**
- Modify: `src/basics.tex`, `src/lshort.bib` if a source is added

**Interfaces:**
- Produces: a list of changed statements (line, old, new, source) for the pull request text.

- [ ] **Step 1:** Run `latexindent -w -m -l .localSettings.yaml src/basics.tex` on the untouched file, look at the diff, and commit it alone. Not `make indent`: it rewrites all chapters.
- [ ] **Step 2:** Check these statements, and correct those that are wrong:
  - release years of the first stable TeX and of version 3.0, and the current version number
  - "in 1985, the first version of LaTeX --- named LaTeX 2.09"
  - "The same year LaTeX2e was released, the LaTeX3 project was started", and the state of LaTeX3 today
  - the list of maintained engines, and the 2017 e-TeX requirement
  - what LaTeX does at an error, and `ctrl-D`
  - "Whitespace at the start of a line" and spaces after commands
  - "include PostScript graphics" as an example of an add-on package
  - the `.tex` entry, "Can be compiled with `latex`", against the advice to use LuaLaTeX or XeLaTeX
  - extensions a reader meets today and which the list lacks, such as `.bib`, `.bbl`, `.bcf`
- [ ] **Step 3:** State in the section on input files that they must be UTF-8, and how to convert older files (#56).
- [ ] **Step 4:** Update the passages on Notepad and "text based system". The pronunciation and the history of TeX stay.
- [ ] **Step 5:** Commit: "Basics: correct facts and update dated content". The message lists the changed statements.

### Task 4: Rewrites

**Files:**
- Modify: `src/basics.tex`, `STYLE.md` if a rule is missing

- [ ] **Step 1:** Rewrite section by section after `STYLE.md`. Known places: "I guess it's a bit difficult for me", "I bet you must be dying", and "drop me a line" become "we"; "his instructions" and "He decides" become neutral; the broken sentence "Many more other symbols and many more"; the heading of "Packages", which runs into its paragraph. The souls and the hamster stay. The credit of Hanspeter Schmid stays.
- [ ] **Step 2:** Check: `grep -niwE "I|my|me|he|his|him|himself|she|her" src/basics.tex` shows only quotations, history about named persons, and examples.
- [ ] **Step 3:** A fresh reader, who sees only the new chapter and `STYLE.md`, reports each sentence they had to read twice, and each joke that hides information. Fix these.
- [ ] **Step 4:** Commit: "Basics: rewrite for clarity and one voice".

### Task 5: Small corrections and checks

**Files:**
- Modify: `src/basics.tex`, `Makefile` (`SPELL_FILES`), `CHANGES.md`

- [ ] **Step 1:** Correct punctuation, for example "Loch}' The", commas between subject and verb, and the word list. Add `src/basics.tex` to `SPELL_FILES`. `make spell` passes.
- [ ] **Step 2:** Add one entry to `CHANGES.md` that says what readers notice. Commit: "Basics: correct spelling and punctuation".
- [ ] **Step 3:** Compare the markup. Extract it from `git show master:src/basics.tex` and from the edited file with the Perl script in the appendix, sort, and `diff`. Explain each difference in the pull request.
- [ ] **Step 4:** Push, open the pull request, and wait for CI. Its text has the changed statements with sources, the removed passages with reasons, the markup differences, and open questions.
- [ ] **Step 5:** Compare the logs of all three PDFs in the `result` artifact with those of the baseline: no line that matches `(Reference|Citation) .* undefined`, and no additional overfull box. Compare the number and width of the overfull boxes, not their source line numbers, because each edit shifts these. Look at each page of the chapter in the new `lshort.pdf`.
- [ ] **Step 6:** Give the pull request to Tobias Oetiker for review. Put comments about tone into `STYLE.md`, in the same pull request.

---

## Recipe for the other chapters

Tasks 3 to 5 again, one pull request at a time, in the order of the design. Before each, list the known points of that chapter as in Task 3, Step 2. Each baseline is the last CI run that really built the book; artifacts expire after 90 days. A file that is split joins `SPELL_FILES` with its last part; until then run `make spell SPELL_FILES=<file>` and read only the lines of the finished part. Extend `.codespellrc` for words that are correct in that chapter: German `ist` and `Januar`, the name `Claus`, and the commands `\filll` and `\alph`. Points that are decided already:

- `realworld.tex`: keep `polyglossia`, drop "venerable" and "replacement", and name `babel` as an alternative that is in wide use and actively maintained (#59).
- `spec.tex`: keep `makeindex`, state its limits, and name `xindex` as the alternative (#60). The title becomes "Specialties"; the label stays.
- `custom.tex`: the title becomes "Customizing LaTeX".
- `overview.tex`, last: "we" in place of "I", and the UNIX and VMS paragraph is updated. The same pull request has the last pass for consistency over the whole book, `README.md`, and the visible text in `lshort.sty` and `lshort.bib`.
- #80 and #81 stay open.

## Appendix: script for the markup comparison

It matches balanced braces over line breaks. It reads
standard input only: `perl markup.pl < src/basics.tex | sort`. Keep it outside
the repository.

```perl
undef $/; $_=<STDIN>;
while(/(\\(?:label|index|wi|ei|eih|eei|pai|cli|cs|csi|csiv|ai|\w*cite\w*|ref|eqref|pageref|autoref|autopageref|hyperref|secby|PSi)\b\*?(?:\[[^\]]*\])?(\{(?:[^{}]++|(?2))*\})?)/g){my ($m,$p)=($1,$-[1]); $m=~s/\s+/ /g; print "$m\n"; pos($_)=$p+2}
```
