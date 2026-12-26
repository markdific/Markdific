# Markdific

Markdific is a [Markdown viewer and editor](https://markdific.com/) for Mac, Windows and Linux. Open `.md` files as formatted documents, edit them visually or as source with a live preview, and export them to PDF, Word, HTML and other formats.

![Markdific showing a Markdown document with front matter, headings and a diagram](images/markdific-markdown-viewer-and-editor.jpg)

[Download for Mac](https://licenses.markdific.com/download/mac) · [Download for Windows](https://apps.microsoft.com/detail/9p549vbtg01c) · [Download for Linux](https://markdific.com/markdown-editor-linux/) · [Pricing](https://markdific.com/pricing/) · [Release notes](https://markdific.com/releases/latest/)

| Current version | 1.7.0, released 23 December 2026 |
|---|---|
| Mac | macOS 11 or later, Apple silicon and Intel |
| Windows | Windows 11, or Windows 10 version 1809 or later, x64 |
| Linux | x64 and arm64: `.deb`, `.rpm` and AppImage |
| Price | Free to read files. Premium is $14.99 once, after a 14-day free trial |
| Interface languages | English, Deutsch, Español, Français, Português (Brasil), 简体中文, 日本語 |

## Install

### Mac

[Download the Mac app](https://licenses.markdific.com/download/mac), open the file and move Markdific to Applications. The app is signed and notarized by Apple.

Or use [Homebrew](https://github.com/markdific/homebrew-tap):

```bash
brew trust markdific/tap
brew install --cask markdific/tap/markdific
```

### Windows

Install [Markdific from the Microsoft Store](https://apps.microsoft.com/detail/9p549vbtg01c). The Store keeps it up to date.

### Linux

| Distribution | Intel or AMD (x64) | ARM (arm64) |
|---|---|---|
| Ubuntu, Debian, Mint | [.deb](https://licenses.markdific.com/download/linux-deb-x64) | [.deb](https://licenses.markdific.com/download/linux-deb-arm64) |
| Fedora, RHEL, openSUSE | [.rpm](https://licenses.markdific.com/download/linux-rpm-x64) | [.rpm](https://licenses.markdific.com/download/linux-rpm-arm64) |
| Others | [AppImage](https://licenses.markdific.com/download/linux-appimage-x64) | [AppImage](https://licenses.markdific.com/download/linux-appimage-arm64) |

Run `uname -m` if you are not sure which one you need: `x86_64` is x64, and `aarch64` is arm64. The packages are built on Ubuntu 22.04 and run on that release and newer distributions.

## What it does

### Read

- Open any `.md` file directly. There is no library or workspace to set up.
- Tables, task lists, GitHub-style alerts, front matter, images and highlighted code are shown formatted.
- LaTeX math and Mermaid diagrams are drawn in the document.
- Jump between headings with the outline sidebar.
- On Mac, select a file in Finder and press Space to preview it with Quick Look (macOS 12 or later).

### Edit

- **Formatted view (WYSIWYG):** edit the document itself, with a formatting bar.
- **Source view:** work on the raw Markdown.
- **Split view:** source on one side, live preview on the other.
- Saving changes only the parts you edited. Bullet style, table spacing and line endings elsewhere stay as written.
- Autosave is optional. If another program changes an open file, Markdific reloads it, and asks first when you have unsaved edits.

![Markdown source beside a live preview in Markdific](images/markdific-split-view.jpg)

### Export

Export to 14 formats: PDF, Word, HTML, EPUB, RTF, LaTeX, Djot, reStructuredText, AsciiDoc, MediaWiki, Textile, OPML, plain text, and HTML without styles.

PDF export has options for paper size, margins, page numbers and a table of contents, with a preview. Diagrams and math are included in PDF, Word and HTML files.

![Math and a Mermaid diagram in a Markdific document](images/markdific-math-and-diagrams.jpg)

### Work with several documents

- Keep files open in the sidebar, or move them to separate windows.
- Links to other Markdown files open in a new tab.
- Eight themes, five typefaces, and a full-screen presentation mode.

## New in recent versions

**1.7.0 (23 December 2026)**

- Separate windows, each with its own documents, sidebar and view.
- Move a document to a new window or another open window, or merge all windows into one.
- Find in Source and Split view searches the whole document.

**1.6.0 (15 December 2026)**

- Export options for PDF and Word, and PDF export on Linux.
- Heading numbers that can update when sections move.
- Links between Markdown files, and reload when a file changes on disk.

All versions are in the [changelog](CHANGELOG.md).

## Free and Premium

| | Free | Premium |
|---|---|---|
| Open and read `.md` files, outline, recent files | Yes | Yes |
| Split view with live preview | Yes | Yes |
| Quick Look on Mac | Yes | Yes |
| Edit and save, WYSIWYG editing, autosave | 14-day trial | Yes |
| Export | 14-day trial | Yes |
| Themes, fonts and presentation mode | 14-day trial | Yes |

Premium is a one-time purchase of $14.99 for up to three of your own devices, with a 30-day money-back guarantee. There is no subscription. See [pricing](https://markdific.com/pricing/) and the [refund policy](https://markdific.com/refund-policy/) for current terms.

## Privacy

Markdific works with files on your computer. The contents of the files you open or edit are not uploaded or sent to us. See the [privacy policy](https://markdific.com/privacy/).

## Free tools and guides

- [Online Markdown editor](https://markdific.com/markdown-editor-online/) and [viewer](https://markdific.com/tools/markdown-viewer-online/)
- [Converters](https://markdific.com/tools/): Markdown to Word, PDF, HTML, text and image, and Word or HTML to Markdown
- [Markdown table generator](https://markdific.com/resources/markdown-table-generator/)
- [Markdown documentation](https://markdific.com/docs/markdown/) and [cheat sheet](https://markdific.com/resources/markdown-cheat-sheet/)
- [Markdown templates](https://github.com/markdific/markdown-templates): 27 files to copy, with [previews](https://markdific.com/templates/)
- [Mermaid and LaTeX examples](https://github.com/markdific/mermaid-latex-examples): diagrams and equations to copy
- [Guides](https://markdific.com/guides/) and [blog](https://markdific.com/blog/)
- [Markdown compatibility test](https://github.com/markdific/markdown-compatibility-test): a test document for comparing Markdown apps

## Questions and problems

[Report a bug or suggest a feature](https://github.com/markdific/Markdific/issues/new/choose). Issues are public, so for licence or payment questions write to hi@markdific.com or use the [contact page](https://markdific.com/contact/).

## About this repository

This is the product page for Markdific. The app is closed source, so its code and installers are not in this repository. Download it from the links above.
