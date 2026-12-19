# Asterisker

**Paste formatted text, get Markdown back.** Copy from Word, Google Docs, or Apple Notes and drop it in — italics become `*italics*`, bold becomes `**bold**`, and paragraphs, lists, and tables keep their structure.

## What else it does

- **Unicode math, automatically.** LaTeX-style equations in the paste — delimited with `$$…$$`, `$…$`, `\[…\]`, or `\(…\)` — come out as plain Unicode that reads anywhere: `\frac{a}{b}` → `a/b`, `c^2` → `c²`, `\alpha` → `α`, `\sqrt{x}` → `√(x)`. A lone variable in a sentence keeps its italics: `$c$` → `*c*`. Only delimited math is touched, so ordinary prose and prices like `$5` are left alone.
- **Blockquote.** Turn on the **Blockquote** switch to put `> ` before every line, blank lines included, so the output is one continuous Markdown blockquote.
- **Copy formatted.** The return trip: it turns the Markdown back into formatted text — bold, italics, headings, lists, tables, links — ready to paste into Word, Google Docs, Notes, or email. **Copy Markdown** copies the Markdown itself, exactly as shown.

## Reading the margin

Beside the Markdown runs a thin rail with one tick for every italic (pale) and every bold (orange), placed where it falls in the text from start to end — a quick check that the formatting was caught. The bar at the bottom counts the words, italics, and bolds.

## Why it's different

- **Private by design.** Everything runs in your browser. Nothing is uploaded, logged, or sent anywhere. You can use it on sensitive text without a second thought.
- **Nothing to install.** It's a single self-contained HTML file with no dependencies and no build step.
- **Free.**

## Using it

1. Open the page.
2. Paste your formatted text anywhere on the page.
3. Click **Copy Markdown**.

## What it handles

| Source | Emphasis | Lists | Tables | Nested lists |
| --- | --- | --- | --- | --- |
| Google Docs | ✓ | ✓ | ✓ | ✓ |
| Microsoft Word | ✓ | ✓ | ✓ | flattens (see below) |
| Apple Notes | ✓ | ✓ | ✓ | ✓ |

Nested lists can only be rebuilt when the source encodes them as real nested list markup. Google Docs and Apple Notes do. Word (and some other sources) express nesting only through visual indentation, with no structure to recover, so those come out flat.

## Credits

The HTML-to-Markdown conversion is built on [Turndown](https://github.com/mixmark-io/turndown) by Dom Christie (MIT License), bundled inside the page with its license notice. The return trip to formatted text is built on [marked](https://github.com/markedjs/marked) by Christopher Jeffrey and contributors (MIT License), bundled the same way.

## License

MIT — see `LICENSE`. Take it, fork it, host it, change it.
