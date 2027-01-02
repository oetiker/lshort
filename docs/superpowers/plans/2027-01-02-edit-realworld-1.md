# Edit of "Real World LaTeX", Part 1 of 3

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> superpowers:subagent-driven-development (recommended) or
> superpowers:executing-plans. Steps use checkbox syntax for tracking.

**Goal:** Edit the first third of `src/realworld.tex` for facts, clarity,
voice, and spelling, in one pull request (branch `edit-realworld-1`).

**Base plan:** `docs/superpowers/plans/2027-01-01-professional-edit.md`. Its
Global Constraints, Review Focus, Tasks 3 to 5, and recipe apply. This plan has
only what is special to this part. Model for the tone: `src/basics.tex`.

Line numbers refer to `src/realworld.tex` at commit `1602be0`.

## Borders

| Part | Lines | First and last section | Words |
|---|---|---|---|
| 1 | 24-753 | chapter intro; "Line Breaking and Page Breaking" to "The Space Between Words" | 3500 |
| 2 | 754-1600 | "Titles, Chapters, and Sections" to "Code Listings" | 3200 |
| 3 | 1601-2660 | "Tables" to "Big Projects" | 4100 |

Words are approximate and count the text outside the examples. Part 1 has most
of the facts, part 3 mostly examples and tables, so the review effort is about
equal.

Decided points and where they belong:

- Part 1: `polyglossia` and babel (293-297, closes #59); LuaTeX alone
  (295-297, 467-479, 484, 509-531, 549-558, 586-592, 608, 623).
- Part 2: LuaTeX alone (`xelatex` in line 1469). Also "his or her" (756) and
  "Let me repeat" (1473).
- Part 3: no decided point. `src/realworld.tex` joins `SPELL_FILES` here.

## Known points in part 1

### Facts to check

Nothing here is verified yet. "Test" means a small document for LuaLaTeX.

Line breaks and hyphenation:

1. 51-57: what the optional length and the star of `\\` do, and that
   `\newline` takes no argument. Source: LaTeX reference manual (latex2e).
2. 71-78: priorities 0 to 4, and that `\linebreak` stretches the line.
   Source: latex2e; test.
3. 97-101: `draft` marks overfull lines with a black bar. Source: test.
4. 102-106: `\sloppy` "prevents" long lines, and the underfull warning.
   Source: definition in `source2e`; test.
5. 120-123, 136: only "normal letters" in `\hyphenation`. Accented letters may
   work with UTF-8 engines. Source: test with an accented word.
6. 123-132: for which language the exceptions are stored, in the preamble and
   after `\begin{document}`. Source: `polyglossia` manual; test.
7. 142-145: `\-` is the only break point, and words with special characters are
   not hyphenated. The second half looks like the old 8-bit fonts.
   Source: test.
8. 206-214: a slash disables hyphenation, and `\slash` "allows hyphenation" (or
   only a break after the slash?). Source: `source2e`; test.

Ligatures and abstract:

9. 249: `\mbox{}` prevents a ligature in LuaTeX. Source: test.
10. 263-264: which classes have `abstract`. Source: `classes.pdf`.

Languages:

11. 289: the French rule for the colon. Source: manual of `babel-french`.
12. 293-297: which engines `polyglossia` supports, and the state of babel.
    Source: both manuals; issue #59.
13. 301-307: TeX and ASCII, and "TeX engines speak UTF-8 natively" (is this
    true for pdfTeX?). Source: LaTeX News 28; `tex.web`.
14. 319-322: accents "can no longer be freely combined". LaTeX may have a
    fallback. Source: `tuenc.def`; test with an unusual combination.
15. 326: whether `\"{\i}` is still necessary, or `\"{i}` is enough.
    Source: LaTeX News; test.
16. 353-355: "over 100 000 glyphs" (characters?), and no font has all of them.
    Source: unicode.org; OpenType specification (glyph limit).
17. 357-364: where the "Missing character" warning appears today, and what
    `\tracinglostchars=3` does. Source: LaTeX News; LuaTeX manual; test.
18. 374-382: `gaelic`, `ru-luna1918`, the two options, and "all variants are
    loaded". Source: `polyglossia` manual.
19. 401-404: the reason for `lang`: environment names "cannot contain" a
    hyphen. Source: `polyglossia` manual; test.
20. 415, 434, 437: `script=blackletter` and `variant=austrian`.
    Source: `polyglossia` manual.
21. 446-447: Latin Modern has no Cyrillic letters. Source: test.
22. 454-460: `polyglossia` loads `fontspec`, and looks for
    `\<language>font`. Source: `polyglossia` manual.
23. 462-466: CMU and Latin Modern come from Computer Modern, which Knuth made
    "for the first TeX versions". Source: `cm-unicode` and `lm` on CTAN.
24. 467-471: LuaLaTeX finds CMU by name without installation in the system.
    Source: `luaotfload` manual; test.
25. 503-508, 533-536: the font families `sf` and `tt` per language, and the
    commands for the main language. Source: `polyglossia` manual.
26. 549-558: `bidi`, `luabidi`, and "load it last" with LuaTeX.
    Source: manuals of `polyglossia`, `bidi`, and `luabidi`.
27. 586-592: `xepersian`: engine, kashida as "the only package", and Syriac
    "under development"; Persian names for commands (586-589).
    Source: its manual; CTAN.
28. 594-609: `arabxetex`: list of languages, engine, state of maintenance, and
    a font mapping for ArabTeX input (608-609).
    Source: its manual.
29. 611-618: Hebrew in `polyglossia`, New Computer Modern in TeX Live, license
    of Ezra SIL. Source: `polyglossia` manual; CTAN; SIL.
30. 623-625: `xeCJK`: engine and purpose, and what there is for LuaTeX.
    Source: its manual; `luatexja` manual.

Commands and spaces:

31. 669-673: the default font has U+2052, and LaTeX has no command for it.
    `\textdiscount` may be one. Source: `tuenc.def`; test. If so, the example
    needs another character.
32. 697-704: what `\NewDocumentCommand` and `\RenewDocumentCommand` do with
    existing and missing commands. Source: `usrguide`; test.
33. 725-736: which punctuation gets more space (the colon and comma too?), and
    the effect of `\@`. Source: `source2e`; test.
34. 750-752: when `polyglossia` sets `\frenchspacing`. Source: its manual.

More facts, found by the alignment check:

35. 134-140: one entry in `\hyphenation` covers all cases (`FORTRAN`,
    `Fortran`, `fortran`). Source: test.
36. 181: LaTeX2e is "the current incarnation". Source: latex-project.org.
37. 188-202: three dashes from `-`, `--`, `---`, and the minus sign in math.
    Source: latex2e.
38. 338-345: each accent command in the table gives the right glyph with
    LuaLaTeX. Source: the PDF from CI.
39. 462-464: CMU has the Greek and Cyrillic letters that Latin Modern lacks.
    Source: test, also with polytonic Greek (line 496).
40. 560-561: Iran Nastaliq, made by the SCICT, updated by Mohammad Saleh
    Souzanchi. Source: the repository in `lshort.bib`, line 336.
41. 613-616: New Computer Modern extends Latin Modern and has a full Hebrew
    set. Source: its manual.
42. 671-672: the commercial minus is "used in some German speaking countries".
    Source: Unicode chart U+2052.

### Dated content

- 301-307 "has slowly improved", "These days"; 319-322 "nowadays".
- 591 "is under development"; 467 "(unlikely)".

### XeTeX and LuaTeX as equals

- 472-479 and 516-531: code only for XeLaTeX. The first block also has the
  font prefix `Cm`, the second `cmun`.
- 468, 484, 510: "if you are using LuaLaTeX" is no longer a special case.
- 549-558: `bidi` in the text, LuaTeX only in a footnote. Turn it round.
- 586-609, 620-625: packages for XeLaTeX only (see Decisions).

### "I", "my", "he", "his"

- None in the running text. All are in examples and stay: 147, 159, 679,
  692-693, 709, 743. "His last name" (643) is about Jan Łukasiewicz: it stays.

### Broken or unclear

- 26-31: the intro says little in a long sentence.
- 70-80: "suggest places" and "influence their actions": whose? "the next
  paragraph" describes the gaps only in part.
- 97-101: the footnote repeats the warning from the text.
- 142-143 "This also becomes the only point hyphenation is allowed".
- 198: quotation marks typed by hand; also 105. Use `\enquote`.
- 206 "one can simply type"; 224 "by just typing".
- 249-251 "words built from two words"; say "compound words".
- 284-291: the list mixes sentences and a fragment.
- 303 "plus few symbols"; 323 "english"; 401 "use `lang` environment".
- 443 "the further we stray from English".
- 546: title case and hyphens: "Right-to-Left (RTL) Languages".
- 588 "commands that allows you to enter commands like".
- 620: serial comma in the title; also 136, 535, 727.
- 644 "starts with letter"; 670 "unicode"; 671 "German speaking".
- 702 "In this, case": use the approved sample from `STYLE.md` word for word,
  with the LaTeX markup.
- 732 "Any exception from"; 724 "straight right-margin".

### Dry passages

One light touch per section at most, and not in all of them:

- 37-44 paragraphs, 111-132 hyphenation, 188-202 dashes, 281-297 languages,
  353-364 missing glyphs, 503-541 fonts, 546-618 RTL, 724-736 spaces.

These stay: "Guess their names!" (80), "Your favourite typesetter" and "The Name
of the Game" (179-180, spelling only), Launcelot (690), BASIC (743).

## Labels used by other files

| Label | Line | Used in |
|---|---|---|
| `chap:realworld` | 24 | `overview.tex` 50 |
| `sec:polyglossia` | 277 | `basics.tex` 664, `custom.tex` 906 |
| `accents` | 333 | `math.tex` 602, 603 |
| `sec:simple_commands` | 627 | `custom.tex` 76, 210; `graphic.tex` 593; `math.tex` 274 |

`hyph` (109) is used in line 208 only. The credit of Axel Kielhorn (279) stays.

## Tasks

Run everything in the worktree of the branch. Set once per shell:

```bash
S=/scratch/oetiker/claude-tmp/realworld-1; mkdir -p "$S"
F=src/realworld.tex
part1() { sed '/^\\section{Titles, Chapters/,$d' "$F"; }
```

### Task 1: Indentation

**Files:** `src/realworld.tex`

- [ ] **Step 1:** Run on the untouched file:
  `latexindent -w -m -l .localSettings.yaml -g "$S/indent.log" $F`
- [ ] **Step 2:** `git diff -w --stat` and `git diff`: white space and line
  breaks only. A trial run with the local version changed nothing before line
  842, so the line numbers of part 1 stay valid.
- [ ] **Step 3:** `git add $F` and commit: "Real World: indent with
  latexindent".

### Task 2: Facts and updates

**Files:** `src/realworld.tex`, `src/lshort.bib` if a source is added

**Produces:** `$S/facts.md` with line, old, new, and source for each of the
facts above, also for those that were right. It also lists each removed passage
with the reason, and each fact that could not be confirmed, as an open question.
Task 3 adds to the list.

- [ ] **Step 1:** Check each fact in the list. Put test documents into `$S`. The
  local TeX Live is from 2023, CI uses a current one: a local test alone does
  not prove what LaTeX does today. Confirm with the current documentation.
- [ ] **Step 2:** Correct what is wrong. Apply the decided points on
  `polyglossia`, babel, and LuaTeX, and the Decisions below.
- [ ] **Step 3:** `part1 | grep -nE 'XeTeX|XeLaTeX|xelatex|venerable|replacement'`
  shows only engine requirements of packages, and the one sentence of
  decision 2; no `venerable`, no `replacement`.
- [ ] **Step 4:** Commit: "Real World 1: correct facts and update dated
  content". The message lists the changed statements.

### Task 3: Rewrites

**Files:** `src/realworld.tex`, `STYLE.md` if a rule is missing

- [ ] **Step 1:** Rewrite section by section, lines 24 to 753 only, with the
  lists "Broken or unclear" and "Dry passages".
- [ ] **Step 2:** This shows only the examples and line 643:
  `part1 | grep -nwiE "I|my|me|he|his|him|she|her"`
  (and hits for the commands `\i` and `{\i}`, in the table row 345 and the index
  entry in line 348). This shows nothing:
  `part1 | grep -niE "recently|nowadays|these days"`
- [ ] **Step 3:** Compare each rewritten statement with `$S/facts.md` and the
  old text. No technical statement changed by accident.
- [ ] **Step 4:** Commit: "Real World 1: rewrite for clarity and one voice".

### Task 4: Fresh reader

**Files:** `src/realworld.tex`

- [ ] **Step 1:** `part1 > "$S/part1.tex"`. Give this file and `STYLE.md` to a
  new agent, as novice and copy editor in one prompt. It reports sentences it
  read twice, jokes that hide information, language errors, and contradictions.
- [ ] **Step 2:** Fix the points, or note why not. New facts need a source.
- [ ] **Step 3:** Commit: "Real World 1: correct the points found by a fresh
  reader".

### Task 5: Small corrections and checks

**Files:** `src/realworld.tex`, `.codespellrc`, `CHANGES.md`

- [ ] **Step 1:** Correct punctuation, the word list, and the spelling in lines
  39, 107, 179, and 702. Add `\bist\b` and `\bJanuar\b` to `ignore-regex` in
  `.codespellrc`. Do not touch `SPELL_FILES`.
- [ ] **Step 2:** This prints nothing:

  ```bash
  B=$(grep -n '^\\section{Titles, Chapters' $F | cut -d: -f1)
  make -s spell SPELL_FILES=$F 2>&1 |
    awk -F: -v b="$B" '/^src/ && $2 < b'
  ```

  `make spell` passes.
- [ ] **Step 3:** This ends with exit code 0:

  ```bash
  latexindent -kv -m -l .localSettings.yaml -g "$S/indent.log" $F > /dev/null
  ```
- [ ] **Step 4:** Add the entry to `CHANGES.md`, with #59. Commit: "Real World
  1: correct spelling and punctuation".
- [ ] **Step 5:** Compare the markup, and explain each difference:

  ```bash
  sed -n '/^```perl$/,/^```$/p' \
    docs/superpowers/plans/2027-01-01-professional-edit.md |
    sed '/^```/d' > "$S/markup.pl"
  git show master:$F | perl "$S/markup.pl" | sort > "$S/old.txt"
  perl "$S/markup.pl" < $F | sort > "$S/new.txt"
  diff "$S/old.txt" "$S/new.txt"
  ```

### Task 6: Pull request

- [ ] **Step 1:** Push and open the pull request, with the text of #115 as the
  model: changed statements with sources, removed passages with reasons, markup
  differences, questions. It contains "Closes #59".

  ```bash
  git push -u origin edit-realworld-1
  gh pr create --title "Edit the chapter Real World LaTeX, part 1 of 3" \
    --body-file "$S/pr.md"
  until gh pr checks 2>/dev/null | grep -q .; do sleep 10; done
  gh pr checks --watch
  ```

- [ ] **Step 2:** Compare the logs with the baseline, CI run 53273905228:

  ```bash
  R=$(gh run list --branch edit-realworld-1 --workflow CI --limit 1 \
    --json databaseId --jq '.[0].databaseId')
  gh run download 53273905228 -n result -D "$S/base"
  gh run download "$R" -n result -D "$S/new-$R"
  for d in base "new-$R"; do
    grep -rhE '^Overfull' --include='*.log' "$S/$d" |
      sed -E 's/ (at lines?|detected at|in paragraph|in alignment).*//' |
      sort > "$S/$d.over"
  done
  diff "$S/base.over" "$S/new-$R.over"
  grep -rE '(Reference|Citation) .* undefined' --include='*.log' "$S/new-$R"
  grep -rE 'There were undefined' --include='*.log' "$S/new-$R"
  ```

  No additional overfull box, and nothing from the two `grep` commands: no
  undefined reference or citation. TeX breaks log lines at 79 characters, so the
  first `grep` alone can miss one.
- [ ] **Step 3:** Look at each page of part 1 in the new `lshort.pdf`, above all
  the Greek, Russian, and Arabic examples.
- [ ] **Step 4:** Give the pull request to Tobias Oetiker. Comments about tone
  go into `STYLE.md` in the same pull request. Merge only after an explicit yes
  from Tobias Oetiker for this pull request.

## Decisions

1. **Packages for XeLaTeX only** (`bidi`, `xepersian`, `arabxetex`, `xeCJK`).
   Keep them, and say once per subsection that they need XeLaTeX. Name the way
   with LuaLaTeX in one sentence each (candidates: babel for RTL, `luatexja`
   for CJK) if the documentation confirms it. No examples, because that would be
   a new topic.
2. **Font code for XeLaTeX** (472-479, 516-531). Remove both blocks. One
   sentence says that XeLaTeX needs the file names, with a reference to
   `ssec:fonts_filename`.
3. **Indentation of the whole file in part 1.** The change is about 30 lines,
   all in parts 2 and 3. Do it now, as in #115, so that the later parts start
   clean. CI only reports indentation, it never fails.
4. **Changelog.** One entry for the chapter that names the finished sections.
   Parts 2 and 3 extend it.
