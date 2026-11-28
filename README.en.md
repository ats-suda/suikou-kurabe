# suikou-kurabe

[日本語](README.md) | **English**

A single-file HTML tool that puts an original text and two revised versions side by side and highlights what changed.
It was built to benchmark [yomiyasu](https://github.com/nanaism/yomiyasu), an agent skill that refines AI-generated Japanese, but it works for any before/after comparison.

![Paragraph diff](docs/images/01-diff.png)

## For Japanese text

The tool is designed for Japanese. In addition to the diff view, it scores each version from 0 to 100 on:

- **Readability**: sentence length, share of long sentences, kanji/katakana ratio, commas, passive endings, parentheses, chains of 「の」.
- **Retention**: whether alphanumerics, terms, writing style (です・ます / だ・である) and symbols from the original are kept.
- **AI-likeness**: stock phrases and patterns common in AI-written Japanese. Expository texts and fiction use different rules, and fiction can be shown in vertical writing.

See the [Japanese README](README.md) for screenshots and details.

## For English text

The comparison views work with any language:

- Paragraph-by-paragraph diff with character-level highlighting (added / deleted)
- Full-text view with synchronized scrolling
- Markdown formatting changes (headings, lists, bold, etc.)
- Loading `.md` / `.txt` files, with column labels taken from file names
- Share of original characters kept and characters added

![English diff: the original and two revisions, with AI-style phrases marked in yellow](docs/images/11-en-diff.png)

*The English sample (`samples/10-entrecomp-en/`). The yellow marks come from English phrases added to the editable phrase list; the default list contains Japanese phrases only.*

The three scores are **not meaningful for English**: sentences are split only at Japanese punctuation, and the readability and retention rules assume Japanese scripts. The phrase list for highlighting is editable, so you can add English phrases (e.g. "delve", "In conclusion") to mark them in the text.

An English sample is in [samples/10-entrecomp-en/](samples/10-entrecomp-en/): an original text with typical AI-style phrasing (`10_original.md`) and two revisions, by Claude Code (`10_noskill.md`) and Copilot (`10_copilot.txt`). Load the three files to try the diff view.

## Usage

Open **https://ats-suda.github.io/suikou-kurabe/**, or download [suikou-kurabe.html](suikou-kurabe.html) and open it in a browser. No installation or server is needed. Click 「文章を差し替える」 (replace texts) at the top right to paste or load your own three texts, then 「この3つで比べる」 (compare these three).
All processing happens in the browser; texts are stored only in the browser's localStorage. The only external request is for web fonts (Google Fonts).

## License

[MIT License](LICENSE). yomiyasu is a separate project by nanaism and is not included in this repository.
