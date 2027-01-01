# Guide for Contributors

## Licensing

When contributing to this book you agree to license your contribution under
compatible licenses (GPL-3.0-or-later and additional CC0-1.0 for code
examples). If your contributions are substantial you will be listed in the
"Thank You!" chapter.

## General guidelines

The following list is non exhaustive. Use your common sense in situation not
listed below and in case of disagreements the list will be updated. If you
strongly disagree with an existing guideline open an issue.

Your changes should work with the newest version of TeXLive distributions. Use
`tlmgr update --all` to make sure the installed packages up to date.

Your changes should be proposed via pull requests, so that they can be easily
reviewed.

## File formatting

- Formatting is generally handled by `latexindent`, make sure to use it before
  committing.
- Lines should not exceed 80 characters, though this is not a hard rule. You
  can ignore it especially in the case of tables.
- Every file should end with a single new line character.

## Text

Please follow the [style guide](STYLE.md). It covers the voice of the booklet,
spelling, and punctuation. Run `make spell` to check the spelling of the files
that are already edited; it needs [uv](https://docs.astral.sh/uv/).
