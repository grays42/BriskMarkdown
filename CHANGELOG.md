# Changelog

## 0.1.2 (2026-12-10)

- The release exe is now code-signed, so Windows shows a named publisher instead of
  "Unknown publisher". Releases are built, tested and signed by GitHub Actions from the tagged
  source.
- No changes to the program itself.

## 0.1.1 (2026-11-19)

- Faster first frame on busy desktops: the window is drawn before it takes focus, and rarely
  used system DLLs load on first use. About 75 ms from launch to a styled document, down from
  about 110 ms.

## 0.1.0 (2026-11-19)

First release: a Markdown notepad for Windows that opens instantly.

- Styled Markdown mode and exact-source Mono mode, switched with `Ctrl+/`.
- Headings, lists, task lists, tables, syntax-coloured code, quotes, GitHub callouts, math (as
  Unicode), footnotes, front matter, wiki links, emoji and common inline HTML.
- Direct prose editing, list and quote continuation, formatting shortcuts.
- Notepad menus: New, Open, Save, Print, Find/Replace, Go To, Zoom, Word Wrap, Status Bar.
- Dark, Light and Sepia themes, plus custom CSS themes.
- Keeps the file's encoding and line endings; reloads when another program changes the file.
