# Asterisker

**Paste formatted text, get Markdown back.** Copy from Word, Google Docs, or Apple Notes and drop it in — italics become `*italics*`, bold becomes `**bold**`, and paragraphs, lists, and tables keep their structure.

## Why it's different

- **Private by design.** Everything runs in your browser. Nothing is uploaded, logged, or sent anywhere. You can use it on sensitive text without a second thought.
- **Nothing to install.** It's a single self-contained HTML file with no dependencies and no build step.
- **Free.**

## Using it

1. Open the page.
2. Paste your formatted text into the left box.
3. Click **Copy Markdown**.

## What it handles

| Source | Emphasis | Lists | Tables | Nested lists |
| --- | --- | --- | --- | --- |
| Google Docs | ✓ | ✓ | ✓ | ✓ |
| Microsoft Word | ✓ | ✓ | ✓ | flattens (see below) |
| Apple Notes | ✓ | ✓ | ✓ | varies |

Nested lists can only be rebuilt when the source encodes them as real nested list markup. Word (and some other sources) express nesting only through visual indentation, with no structure to recover, so those come out flat.

## Credits

The HTML-to-Markdown conversion is built on [Turndown](https://github.com/mixmark-io/turndown) by Dom Christie (MIT License), bundled inside the page with its license notice.

## License

MIT — see `LICENSE`. Take it, fork it, host it, change it.
