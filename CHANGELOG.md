# Changelog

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
