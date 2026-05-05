# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

A Zed editor theme extension that ports LazyVim/TokyoNight aesthetics. The entire theme lives in a single JSON file; there is no build step, no tests, and no lint tooling.

## Architecture

- `extension.toml` — Zed extension manifest (`schema_version = 1`, `id = "lazyvim-theme"`). Publishing to the Zed registry happens via a PR to `zed-industries/extensions`, not by editing this file alone.
- `themes/lazyvim.json` — single file with both variants under one top-level `themes` array. Moon is the first entry, Day the second. Each variant has the shape:
  ```
  { name, appearance, style: { ...UI tokens..., players: [...], syntax: {...} } }
  ```
  - **UI tokens** (top of `style`): borders, panels, editor chrome, terminal ANSI.
  - **`players`**: array of 8 entries, one per collaborative-cursor slot. Zed expects exactly 8 — don't add or remove.
  - **`syntax`**: map of token name → `{ "color": "#hex", "font_style"?: "italic", "font_weight"?: number }`.
- Conforms to `https://zed.dev/schema/themes/v0.2.0.json`. The `$schema` reference at the top of the JSON means Zed (and any JSON-Schema-aware editor) flags unknown keys live — that's the closest thing to a lint here.

When editing colors, treat the two variants as siblings: a syntax token added to Moon almost always needs a Day counterpart, otherwise the light theme silently falls back to defaults for that token. The canonical palettes are in `README.md`.

## Local testing

No CI or test harness. Quick sanity check that the JSON is structurally valid:

```sh
jq empty themes/lazyvim.json
```

To preview in Zed, copy the file to Zed's themes directory:

```sh
cp themes/lazyvim.json ~/.config/zed/themes/
```

Then in Zed: open settings (`Cmd+,`), pick "LazyVim Moon" or "LazyVim Day". Zed hot-reloads theme files, so subsequent edits take effect without restart.
