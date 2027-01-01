# Style Guide

This guide is for everybody who writes or edits text for the booklet. It exists
so that many authors can sound like one.

## Voice

- The authors are "we", also when only one of us had the idea. Do not use "I".
- The reader is "you". Talk to them directly.
- People in general are "they": "an author gives their manuscript to a
  publisher". Use names and the right pronouns for real persons.
- Write as if you were explaining LaTeX to a friend at the next desk: relaxed,
  direct, and a little cheeky.

## Humor

- The tone of the booklet is slightly cheeky. Keep it that way, in all chapters.
- One light touch per section is enough. Many sections need none.
- The technical statement must be complete without the joke. If you delete the
  joke, no information may be lost.
- Laugh about LaTeX, about word processors, and about ourselves. Do not laugh
  about the reader or about groups of people.
- Many readers are not native speakers. Avoid jokes that need wordplay or
  knowledge of one country's culture.
- No jokes in warnings about lost data or security.

## Clarity

- One idea per sentence. If you need a second breath, make two sentences.
- Use common words. Prefer "use" to "utilize" and "so" to "consequently".
- Say who does what: "LaTeX ignores the spaces", not "the spaces are ignored".
  The passive is fine when nobody cares who does it.
- Explain a technical term where it first appears.
- Say what to do first, and then what to avoid.
- Leave out "simply", "just", "easily", and "of course". If it were that simple,
  nobody would be reading about it.

## Time

- Do not write "recently", "nowadays", "these days", or "modern". The first
  edition appeared in 1995, and some of its sentences are still here.
- Give a year or a version number, or leave the time out.
- Check technical statements against the current documentation of the package.

## Mechanics

- Use American spelling (`center`, `color`). `make spell` checks this.
- Chapter and section titles are using [title case][title case], that is, "Like
  This" and not "Like this".
- Use [serial comma][serial comma], when enumerating things, for example, "I
  like chocolate, candies, and lollipops".
- Use `\enquote` for quotations instead of ``` `` ``` and `''`.
- When quoting things, use the "logical" or ["British" style][quote style] for
  quotations, that is, "like this", and not "like this."
- If a sentence contains a phrase in parentheses, the punctuation should be
  placed outside the parentheses (like this). (If full sentences are bracketed,
  the punctuation should stay inside.)

[quote style]:
    https://en.wikipedia.org/wiki/Quotation_marks_in_English#British_practice
[serial comma]: https://en.wikipedia.org/wiki/Serial_comma
[title case]: https://en.wikipedia.org/wiki/Title_case

## Word List

Use one spelling for each term:

- `behavior`, `center`, `color`, `customize`, `emphasize`, `gray`, `labeled`
- `command line` (noun), `command-line` (before a noun)
- `filename`, `preamble`, `whitespace`
- `formulae`, as in the title of the math chapter
- `macOS`, `Unix`, `Linux`, `Windows`
- `PDF`, `Unicode`, `UTF-8`, `OpenType`
- In the LaTeX source, write names with their commands: `\LaTeX{}`, `\TeX{}`,
  `\hologo{LuaLaTeX}`, and `\pai{...}` for packages

## Examples of the Tone

Three sentences from the booklet that have the right tone:

> You will learn how to change things around in such a way that the beautiful
> output of LaTeX turns ugly or stunning, depending on your abilities.

> So if you have to use them, do not use the `unicode-math` package, to protect
> your sanity.

> Your hamster might, despite some encouraging first steps, never be able to
> fully grasp the concept of Logical Markup.

And one passage before and after an edit:

> **Before:** In this, case you should use `\RenewDocumentCommand`. It works the
> same way as the former command, but raises an error if a command with the given
> name is *not* already defined.
>
> **After:** In this case, use `\RenewDocumentCommand`. It is just as fussy, only
> the other way round: it complains if the command does *not* exist yet.
