# Contributing

BriskMarkdown is a small free tool, released as is and maintained when time allows. Bug reports,
test files that render badly, and pull requests are welcome, but there is no support promise:
replies and releases may be slow, and a pull request that doesn't fit the goals below may be declined.
Forking is always fine; it's MIT licensed.

## Before you start

BriskMarkdown is deliberately small. Read the goals, promises and non-goals in
[docs/design.md](docs/design.md) and the rules in [AGENTS.md](AGENTS.md) (they apply to people
as much as to coding agents). The short version:

- **Startup is the product.** Nothing may slow the first frame; the budget is under 100 ms.
- **Never rewrite the user's file.** Encoding and line endings round-trip.
- **One executable.** No runtime downloads, no DLLs, no installer.
- **Editing in the styled view stays modest.** Tables, fences and math are edited in Mono mode.

If you plan something larger than a fix, open an issue first so we can agree it fits.

## Building and testing

You need Rust with the MSVC toolchain on Windows 10 or 11.

```powershell
cargo build --release
cargo test --release
python tools\ui_test.py target\release\BriskMarkdown.exe <scratch dir>   # drives the real window
```

Changes to `src/markdown.rs` must also keep `--check` clean over a folder of real Markdown
files (see [AGENTS.md](AGENTS.md) for the command), because the display-to-source map is the
core invariant.

## Pull requests

Keep each pull request to one change, with tests and docs updated together. The pull request
template lists what to check.
