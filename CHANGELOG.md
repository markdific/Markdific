# Changelog

Release notes for the Markdific desktop app. The same notes are on the [release notes page](https://markdific.com/releases/latest/).

## 1.7.0: 23 December 2026

### Added

- **Separate windows.** We have wanted to add this for a very long time, and it is finally here. File ▸ New Window opens a second editor window. Each window has its own documents, sidebar and view.
- **Move documents between windows.** The menu of a file in the Open Files list moves it to a new window, or to another open window you choose. Unsaved changes move with it.
- **Merge All Windows** brings every open document into the current window.
- **Open files in.** Settings ▸ General: one window (default) or separate windows.

### Improved

- The Open Files list and the Outline scroll separately, so a long outline no longer moves the file list out of view.

### Fixed

- Exports include local images for documents on Windows and for documents outside the home folder.
- Local images with an encoded name, such as `my%20figure.png`, are shown and exported.
- Find in Source and Split view searches the whole document. In Split view, find and replace work on the source side.
- Clicking a heading in the Outline scrolls to it in Source and Split view. Headings with formatting and repeated titles are found in WYSIWYG view.
- Switching view right after a find or an outline jump no longer makes the window stop responding.
- Presentation: Text size and Line spacing apply to paragraphs, lists and tables, not only headings.
- `<details>` blocks open and close when the summary is clicked in the editor.
- Saving a file opened through a symbolic link updates the linked file.
- A change made by another program right after a file is opened is noticed.
- Quit in the trial window asks about unsaved changes before the app closes.
- Mac: installing an update asks about unsaved changes before the app restarts.
- Windows: the title, tabs, recent files and messages show the file name instead of the full path.

## 1.6.0: 15 December 2026

### Added

- **PDF export options.** Presets, paper size (including A5), orientation, style, margins, page numbers, a running header, a table of contents, a title block from front matter, link addresses after links, and a 4-page preview. Tables split between rows and repeat their header row.
- **Word export options.** Table of contents, footnotes, “Page X of Y”, repeating table header rows, rows that do not split across pages, task checkboxes, a title block and document properties.
- **PDF export on Linux.**
- **Links to other documents.** A link to another Markdown or text file, such as `[Notes](notes.md)`, opens that file in a new tab. Cmd+click / Ctrl+click opens it directly; a plain click shows the link with an Open button. Paths are relative to the current file.
- **Files changed outside Markdific.** An open file that changes on disk is reloaded. If the tab has unsaved edits, Markdific asks whether to keep them or reload the file.
- **Reload from Disk.** File ▸ Reload from Disk, Ctrl+R / Cmd+R or F5 reloads the current file.
- **Heading numbers.** Edit ▸ Number Headings adds 1. / 1.1 / 1.1.1 numbers; Edit ▸ Remove Heading Numbers removes them. A setting keeps them up to date when sections are added, removed or moved.
- **Show line breaks as written.** Each line in a file is shown on its own line, also in PDF, Word and HTML exports. The file is not changed. Settings ▸ General turns it off for strict Markdown.
- **More formatting shown.** Centred HTML blocks, definition lists and heading ids (`## Title {#id}`).

### Fixed

- On Windows and Linux, Ctrl+R and F5 no longer reload the app window and close all tabs.
- A heading typed on a new line after clicking in the text no longer moves to the top of the document.
- Prices written with a dollar sign, such as S$7,808 or $5 a month, are no longer shown as a maths formula.
- Plain text pasted line by line keeps its line breaks.
- Mermaid xychart and sankey diagrams are readable on dark themes.

### Security

- File commands only read and write document and export file types. Hidden files, executable files and credential stores are refused.
- Links in a document or diagram cannot navigate the app window away from the app.
- Remote images are not loaded from private, loopback or link-local network addresses.
- Licence keys of refunded purchases are switched off.

## 1.5.0: 1 November 2026

### Added

- **Feature tour.** A short tour of the main features opens the first time Markdific starts after a new install. It can be skipped at any step. Help ▸ Feature Tour opens it again.
- **Three new themes.** Nord, Dracula and Paper, in Settings ▸ Appearance ▸ Theme. Nord and Dracula are dark themes; code blocks and Mermaid diagrams use their colours. Paper is a light theme with an off-white background.
- **Edit comments in place.** Click an HTML comment (`<!-- … -->`) to edit it without switching to Source mode. The comment keeps its position and layout while you edit. Edit ▸ Insert Comment adds a new one.
- **Newsletter.** You can subscribe to Markdific updates and Markdown tips from the last step of the tour or from Settings ▸ Support. This is optional.

### Quick Look (macOS)

- Press Space on a Markdown file in Finder:
- Mermaid diagrams are drawn in the preview.
- Code blocks are shown with syntax colours, in light and dark appearance.
- Images stored next to the Markdown file, or in its subfolders, are shown.
- Remote images are no longer loaded. The preview makes no network requests.
- Large or malformed files no longer stall the preview.

### Improved

- Block comments are shown full width in a monospace font, so aligned text stays aligned.

### Fixed

- Saving a file no longer moves, merges or changes HTML comments.
- Cmd+Z / Ctrl+Z inside a text box now undoes the text in that box, not the document.

## 1.3.2: 21 October 2026

### Fixed

- **The Activate button** in the Activate Markdific window is always visible on Windows, also with a larger system text size, display scaling, or after you change the interface language. When space is short, the text scrolls and the buttons stay at the bottom.
- **Japanese interface** spelling now uses standard long-vowel katakana, for example ウィンドウ and ブラウザー.

## 1.3.1: 17 October 2026

### Fixed

- **Typing in long documents** no longer slows down (tested with 20,000 lines). Save, autosave, tab and view switches still use the latest text.
- **Images next to a document** now load when the document is outside your home folder, for example on another drive or an external disk.
- **Ctrl+End / Cmd+Down** go to the end of the document, also when it contains diagrams.
- **Files with invalid UTF-8** now open, with the invalid bytes shown as �, instead of failing with "Open failed".

## 1.3.0: 17 October 2026

### Added

- **Interface in 7 languages**: English, Deutsch, Português (Brasil), 简体中文, Español, Français and 日本語. Choose in Settings → General → Language, or keep System default.
- **11 more export formats** in Export → Other Formats: EPUB, RTF, LaTeX, Djot, reStructuredText, AsciiDoc, MediaWiki, Textile, OPML, plain text and HTML without styles.
- **Export Again** (⌘⌥E / Ctrl+Alt+E) repeats the last export.
- **Code-block wrap**: a Wrap button on each code block, and a setting to wrap all.
- **Split preview padding**: Compact, Normal or Roomy in Settings → Appearance.

### Changed

- **Code is highlighted only when the block has a language.**
- **Linux**: the terminal command is `markdific`, and Markdific is offered in Open With for Markdown files.

### Fixed

- **Saving keeps formatting** outside the edited part of the file.
- **CRLF line endings are kept.**
- **Copy and paste of diagrams and math**; pasted Markdown text is converted.
- **Inline HTML** text is no longer repeated on save.
- **Diagrams in lists, quotes and footnotes** no longer stop saving.
- **Dark themes**: diagrams use the theme's colours; the selected view button is no longer a white pill.
- **Typing a diagram** no longer flashes errors.
- **Windows and Linux**: the activation window has no menu bar.

## 1.2.0: 3 October 2026

### Added

- **Settings panel**: one place for view, panels, layout, theme, font, width, autosave and support. Open it from the button at the top right.
- **Customisable top bar**: hide it, choose which buttons it shows, and pick the Settings button icon.
- **Content width presets**: Narrow (800 px), Comfortable (1200 px), Full width, or a custom width. A previous fixed width is kept at 960 px.
- **Copy as Markdown** in File → Export.

### Fixed

- **⌘Q / Quit asks to save unsaved changes.**
- **Copied tables keep their borders** when pasted into Mail and other apps.
- **Leaving a code block**: Enter twice at the end, ⌘Enter, or ↓ continues below it.
- **HTML comments** are shown as muted notes and are left out of exports.

### Changed

- **Update checks are always on**; Skip This Version and Remind Me Later remain.

## 1.1.3: 27 September 2026

### Added

- **Open several files in tabs**: work on multiple Markdown files at once and switch between them from the sidebar's Open Files list.
- **Find and replace**: replace text in the Source view, with whole-word, match-case and regex options. Find works in every view.
- **Close files one at a time**: ⌘W (Ctrl+W) closes the current tab; ⇧⌘W (Ctrl+Shift+W) closes the whole window.

### Improved

- **Autosave now also saves a file when you switch away from it.**

## 1.1.2: 22 September 2026

### Added

- **Top-and-bottom split view**: the editor and preview can be stacked vertically, in addition to side by side. Switch the layout from the split button in the toolbar.
- **Quick Look preview (macOS)**: press Space on a .md file in Finder to see it rendered, without opening the app.

### Fixed

- **Links open in your browser**: clicking a link in a document now opens it in your default browser instead of navigating away inside the editor.

## 1.1.1: 20 September 2026

### Fixed

- **The “formatting protection” notice no longer appears** on documents that show examples of math or diagram syntax, such as a markdown cheat sheet. The check now ignores syntax shown inside code blocks. No file was ever modified by this notice.

## 1.1.0: 17 September 2026

### Added

- **Presentation mode**: a distraction-free full-screen reading view, with controls for width, line spacing and fullscreen. Premium.
- **Font picker**: four bundled families to set the typeface of your document text. Premium.

### Fixed

- **Images display and export reliably**: web links, images stored on your computer, and pasted images. A pasted image is now kept inside the document, so it survives saving and reopening and appears in PDF, Word and HTML exports.
- **Stronger protection against content loss** when saving documents that contain math or diagrams.

### Security

- Additional hardening across the app and the export pipeline.

## 1.0.7: 13 July 2026

### Fixed

- Documents that mix math (`$…$`) with inline code no longer lose content when saved.

## 1.0.6: 10 July 2026

### Fixed

- Files edited in Markdific stay faithful to the original markdown: single line breaks are no longer turned into forced breaks, and tight lists stay tight.
- Obsidian tags, wiki-links and callouts are preserved instead of being escaped.

## 1.0.5: 9 July 2026 (macOS)

### Fixed

- The status bar no longer disappears on newer macOS versions when it is switched on.

## 1.0.4: 2 July 2026

### Fixed

- Opening certain documents no longer shows "Editor crashed" on macOS Ventura before 13.3.

## 1.0.3: 23 June 2026

### Fixed

- Release notes in the update popup now display as formatted text.
- Update notices appear promptly on launch, and a failed check reports the real error instead of showing "up to date".
- The checkout page now shows the discount code field.

## 1.0.2: 22 June 2026

### Fixed

- The update check reports real errors instead of incorrectly saying you are up to date.

## 1.0.1: 22 June 2026

### Added

- Edit frontmatter inline, and edit code blocks directly with live syntax highlighting.
- Update notifications with full release notes and Skip / Remind me later / Install.
- More formatting tools: underline, list styles, four toolbar layouts, and a table menu.

### Fixed

- Saving is now atomic: a crash or power loss part-way through a save can no longer truncate a document.

### Security

- Strict content-security policy; diagram and SVG output sanitised.

## 1.0.0: 20 June 2026

### Added

- Markdific for macOS (Apple Silicon and Intel, signed and notarised) and for Windows via the Microsoft Store.
- Visual editor with source and split views, a formatting bar, and visual table editing.
- Syntax-highlighted code, math (KaTeX, including chemistry) and Mermaid diagrams.
- Document outline, optional autosave, and export to Markdown, HTML, Word and PDF.
