# Preferences & Decisions (long-term memory)

Living note of decisions agreed in agent sessions. Config files are the source
of truth for *what*; this file records *why* and what was decided.

## Final software list (2026-11-10)

| Layer | Tool | Notes |
|---|---|---|
| Terminal emulator | Ghostty | |
| Multiplexer (primary spine) | **herdr** | Rex beta is **closed source**, so herdr is the durable fallback/primary. Herdr keys are its own defaults (prefix Ctrl-b) — nothing to port. |
| Multiplexer (also tracked) | rex | `rex/` stays in dotfiles while usable; keys mirror herdr's default spine. |
| Multiplexer (classic) | tmux | Ctrl-Space primary, Ctrl-b backup. |
| Editor | Neovim | Space leader; Tab/S-Tab cycle tabs. |
| Editor (secondary) | Zed | |
| Browser | **Ardia** | New browsing app (replaces prior browser choice). CLI: `ardia` in `~/.local/bin`. Config folder `~/.config/ardia` (not created yet). Keys via `shortcuts.<command id>`, themes via `ardia theme`. |
| Agent | hoocode | |
| Agent configs | claude, codex | |
| Shell | zsh + oh-my-zsh + p10k | |
| Notes/key refs | cheatsheets (`tkeys`, `hdkeys`, …) | |

## Keybinding decisions (agreed 2026-11-10)

Three laws: (1) Pyramid — Session > Tab > Pane > View > Buffer; **nvim tabpages
are Views, the multiplexer owns tabs**. (2) One verb dictionary (hjkl move,
b sidebar, v/- split, c/x new/close, n/p next/prev, 1–9 jump, z zoom, r resize,
= equalize, [ ] hop, / find, ? help), each app projecting it through its native
entrance: prefix Ctrl-b (TUI), Space leader (nvim), Cmd-Shift (native GUI,
sparing). (3) Defaults are law — never steal an app's own chords; extend only
free layers.

Agreed changes (not yet implemented):
- rex: direct binds `cmd+shift+j/k` → tab next/previous (verified free; its
  native set already covers Cmd-T/W/1..9/D/K/F, Shift-Cmd-D/Enter/P, Cmd-/).
- nvim: aliases `<leader>b` (tree), `<leader>v`/`<leader>-` (splits),
  `<leader>z` (zoom toggle). Keep `<C-n>` tree binding as well.
- Ardia: **J/K swap (decided after schema probe).** `nextTab`/`previousTab`
  → `⇧⌘J/K`; `downloads`/`closeAllTabs` → unbound (menu-only). Ardia's
  schema allows one chord per command, so this replaces its shipped
  `⇧⌘[/]` + alternates — accepted: one chord, one verb, both native apps.
- Ardia sidebar/palette/shortcuts (2026-11-10, one-muscle rule):
  `toggleSidebar` → `⌘B` (Zed parity, spine letter `b`; replaces shipped
  `⌘S`/`⇧⌘L`/`⇧⌘F`), `focusCommandBar` → `⇧⌘P` (one palette chord with rex;
  user has no `⌘L` browser memory, so the loss is free), `keyboardShortcuts`
  → `⇧⌘/` (`⌘?` Help convention; had no chord). `⇧⌘B` ruled out — ships as
  bookmarks-bar toggle, stays untouched per Law 3.
  rex mirrors with the same two direct chords (verified free).
- herdr/tmux/hoocode: zero changes. Verify herdr sends a literal Ctrl-b on
  double-prefix (emacs editing inside hoocode prompts).
- Sidebar is one letter (`b`) with each app's native entrance: TUI `prefix b`,
  nvim `<leader>b`, Zed + Ardia bare `⌘B`, rex `Cmd-/` (bare `⌘B` impossible —
  `Cmd-b` is its alias leader).

## Keybinding spine

- Prefix **Ctrl-b** everywhere (herdr defaults; rex mirrors it, plus **Cmd-b** alias leader; tmux keeps Ctrl-b as prefix2 beside Ctrl-Space).
- Letter meanings: v/`-` split, h j k l focus, tab cycle, z zoom, r resize mode, `=` balance, c new tab, n/p tabs, 1–9 goto, b sidebar, `/` find, `?` cheat sheet.

## Theme spine

- Catppuccin Latte AAA (light) / Mocha AAA (dark), auto-following macOS
  appearance across ghostty, tmux, nvim, herdr, rex, hoocode, ardia.
  Every text pair >= 7:1 (WCAG AAA); same hues, OKLCH lightness nudges
  (method: `rex/themes/make_aaa.py`; role table: `/tmp/aaa_roles.py`
  was ephemeral — values are versioned in `nvim/lua/plugins/ui.lua`,
  `tmux/themes/`, `herdr/config.toml`).
  Dim hierarchy is tiered, not flat (shot B, max separation, 2026-11-10):
  text 13 / subtext1 11 / subtext0 9.5 / overlay2 8 / overlay1 7.4 /
  overlay0 7.1 (all vs surface0), so dimmed text stays visibly dimmer
  yet AAA. Task bands are saturated just enough to read as distinct
  (latte tints vs pane >= 1.12:1) with text >= 11:1.
  NOTE: hoocode theme JSON cannot carry comments (`additionalProperties:
  false` in defaults/theme-schema.json, serde_json is strict) — rationale
  lives here, not in the theme files.
- Kanagawa Dragon trial ENDED 2026-11-10 (decision: Latte/Mocha AAA
  everywhere). Removed: `rex/themes/Kanagawa Dragon AAA`,
  `~/.hoocode/themes/kanagawa-dragon*.json`, nvim `kanagawa.nvim` lock
  entry. Rex app library still lists an unselected Kanagawa entry
  (no delete action; harmless).
- ghostty: `ghostty/themes/` (AAA files) + `theme = light:…AAA,dark:…AAA`.
- rex: native Light/Dark slots + Appearance=system; Latte AAA → light
  slot, Mocha AAA → dark slot (assigned via import under each appearance).
- herdr: `name = "terminal"` on Mac AND Omarchy (unified 2026-11-30) —
  herdr follows the host terminal palette (Mac Ghostty AAA Latte/Mocha;
  Omarchy Ghostty follows the Omarchy theme), so AAA pairs live in the
  terminal themes, not here. No `auto_switch`: Omarchy's file-swapped
  Ghostty themes emit no light/dark change event, so `omarchy-theme-auto`
  sends SIGWINCH to the herdr client after each `theme set` to re-read
  the palette. Keys are stock defaults on both (no `[keys]` section).
- hoocode: `~/.hoocode/themes/catppuccin-{latte,mocha}.json` are AAA
  (live-only, not in dotfiles); `settings.json` theme =
  `auto:catppuccin-latte:catppuccin-mocha` so auto uses them.
- ardia: `ardia/themes/catppuccin.json` (minimal role set, omitted roles
  keep Ardia defaults); `appearance = auto` follows macOS.

## 2026-11-30 — Omarchy box joins dotfiles

- herdr: single shared `config.toml` (stock `Ctrl-b` keys, `terminal`
  theme, bottom tabs, zoom+hostname+clock bar, symbols, sidebar 30,
  toasts; dividers + outer frame + agent labels so panes read clearly).
- ghostty: `config` (Mac AAA) + `config-linux` (Omarchy dynamic theme);
  shared clipboard binds, CSI-u enter fixes, 100k scrollback.
- nvim: `nvim/` bespoke config now used on BOTH Mac and Omarchy Linux
  (2026-11-30: `~/.config/nvim` → `nvim/`; `nvim-linux/` kept as fallback).
  `ui.lua` follows macOS appearance on Mac and the Omarchy theme state
  (`theme.name` vs `theme-auto.conf`) on Linux; `media.lua` reveal uses
  `xdg-open` off-Mac. NOTE: install.sh still maps `nvim-linux → .config/nvim`
  on Linux — update LINKS_LINUX before the next --apply or it flips back.
- install.sh: `LINKS_MAC` (Darwin) + `LINKS_LINUX` guards; never --apply
  one platform's files on the other.
