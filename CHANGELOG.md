# Changelog

All notable changes to this repo are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the versions follow
[Semantic Versioning](https://semver.org/). `scripts/tag-release.sh` reads the top section
verbatim as the GitHub Release body, so a version with an empty section refuses to publish.

## [Unreleased]

## [v1.1.3] - 2027-01-01

### Fixed

- **The first start on a new machine no longer stops at `-- More --`.** Opening a file before the
  plugins were installed started the syntax parser builds while the plugins were still being
  fetched. Their progress lines filled the screen, and everything waited for a key. The builds now
  start once Neovim is up.
- **Mason no longer installs tools that cannot run on Android.** In Termux it took the phone for
  ordinary Linux and downloaded 17 programs built for glibc, which cannot start there. They are
  skipped now, as on FreeBSD; the ones Termux packages are used from there.

## [v1.1.2] - 2026-12-31

### Fixed

- **Mason installs the language tools by itself again.** The installer starts from an event that
  has already passed by the time it loads, so a new machine got no language servers, formatters
  or linters until someone typed `:MasonToolsInstall`. The install now starts on launch. Tools
  that cannot install on a machine (no build for it, or no `npm`, `go`, `gem` or Python venv)
  are skipped, so they do not fail on every launch.
- **Opening a file whose linter is missing no longer stops on an error.** On a new machine a
  shell script or Markdown file gave `Error running shellcheck: ENOENT` and a Press ENTER prompt.
  A linter that is not installed is now skipped, and used as soon as it is there.

## [v1.1.1] - 2026-12-30

### Fixed

- **No more wall of errors on a box that cannot compile parsers.** Tree-sitter parsers need the
  `tree-sitter` CLI and a C compiler. Where either is missing (SteamOS, a machine without admin
  rights) every parser failed with its own error on every start. The builds are now skipped
  there: the parsers Neovim ships still work, other files get regex highlighting.
- **Mason no longer retries luacheck on every startup where it cannot install it.** Mason
  builds luacheck with `luarocks`, which none of the OS repos install, so the entry failed on
  each launch. It is now requested only when `luarocks` is present and no `luacheck` is on
  PATH already. nvim-lint uses whichever `luacheck` PATH has, so a system package works.
- **The `:` line no longer errors on every key on openSUSE.** Its Neovim package registers its
  own treesitter parsers at startup, and those won over the newer ones nvim-treesitter had
  installed, so newer queries hit an older parser (`Invalid node type "h4"`). The installed
  parsers are now registered first there; other systems skip the step.
- **Mason no longer retries tools that have no FreeBSD build.** Seventeen of them failed on
  every startup there. They are skipped on FreeBSD, and Neovim uses the ones on PATH.
- **Snippets with regex transforms work on FreeBSD.** The library they need was built with
  FreeBSD's own `make`, which cannot read its Makefile. It is now built with `gmake`.
- **Building the gitcommit parser no longer eats all the memory.** `tree-sitter build` turns on
  `-Wall`, and with it gcc used memory without limit on that parser, so opening Neovim could
  push a small machine into swap. Parser builds now get `CFLAGS=-O2`, which drops `-Wall`.
  Nothing else started from Neovim sees it, and a `CFLAGS` you set yourself still wins.

## [v1.1.0] - 2026-12-11

### Added

- **Neovim 0.13 features, each gated so 0.12 boxes behave exactly as before.**
  - `<Esc>` also clears 0.13's built-in multicursors (`Q`, `zq`). Their own clear key is
    `<C-l>`, which vim-tmux-navigator owns here, so there was otherwise no way to drop them.
    The cheatsheet gains a Multicursor card.
  - Put text flashes like yanked text does, via 0.13's `TextPutPost` event and `vim.hl.hl_op`.
  - `scrolloffpad=1`, so the 10-line `scrolloff` margin also holds at the end of the file.
- **fzf-lua is the `vim.ui.select` provider**, loaded on the first select rather than at
  startup. Code actions get the fzf picker on every version; on 0.13, which routes `z=`,
  `:tselect` and `:recover` through `vim.ui.select`, those do too. A box without `fzf` keeps
  the built-in list.

### Fixed

- **The gate passes on Neovim 0.13.** 0.13 runs `:checkhealth` as an async task, so the
  headless `write!` that followed it saved an empty report and both `:checkhealth gerrrt`
  probes (audit §4d and `scripts/test/15-nvim.sh`) reported all five sections missing, though
  every helper ran clean. Both now wait for the report buffer to go `nomodifiable` (the task's
  last step) before writing it, which is a no-op on 0.12. The config itself needed nothing:
  the full gate is green on 0.12.6 and 0.13.0 with the committed pins.

- **The freshness bot fails when it cannot mint the fleet App token, instead of opening a
  refresh PR whose CI never starts.** The org's `FLEET_APP_PRIVATE_KEY` was never shared
  with this repo, so the mint step skipped, the PR step fell back to `GITHUB_TOKEN`, and
  GitHub — which starts no workflow for a PR that token opens — never delivered `ci.yml`'s
  six required contexts. The run stayed green and #16 sat `BLOCKED` until it was closed and
  reopened by hand. With the key shared, the bot's PRs are App-authored again (#17); the new
  last step reds the run if that ever stops, naming whether the key or the App install is
  missing, so a missing install or key shows up as a red run rather than another stuck PR.

### Security

- **CI pins Core's `setup-core-tools` action to a commit, so GitHub can enforce SHA pinning
  here.** `ci.yml` and `freshness.yml` referenced
  `dotgibson/dotfiles-core/.github/actions/setup-core-tools@v7`. `sha_pinning_required`
  rejects a tag-pinned composite action; only reusable workflows are exempt, which is why
  `lint.yml`'s `lint-call.yml@v7` stays as it is. Both now pin Core v7.14.0's commit, which
  unblocks turning the setting on for this repo, as it already is for every
  Core-vendoring repo (dotgibson/dotfiles-core#1226). The cost is a manual bump when Core
  releases a change to the action (#8).

## [v1.0.0] - 2026-09-17

### Added

- **`dotfiles-nvim` exists, and the editor finally has a gate that starts it**
  ([dotfiles-core#1122](https://github.com/dotgibson/dotfiles-core/issues/1122)).
  The Neovim tree — 6,404 lines of Lua across 98 files, 61 pinned plugins — was authored in
  `dotfiles-core` and vendored into nine OS repos. It is now authored here, with its history
  preserved: `nvim/` carries the same tree object it had in Core, so the first sync back is
  byte-identical by construction rather than by inspection.

  `scripts/audit-nvim.sh` is the gate, in Core's dispatcher shape — numbered fragments under
  `scripts/audit/`, sourced into one shell with one summary and one exit code. Four sections
  came across (the gate's own layout, luacheck, module reachability, the palette contract);
  **§4 is new and is the reason the repo exists**. It installs the committed pins with
  `:Lazy! restore`, starts the editor for real, and runs `:checkhealth gerrrt`. Core's audit
  lints the Lua and walks the module graph but has never started nvim with the plugin set a
  host would actually get — and a `lazy-lock.json` bump is the change this tree receives
  most. 30 of the 102 nvim commits in Core's last quarter were that bot; every one of them
  now gets that check before it can reach a lock.

  `scripts/update-nvim-plugins.sh`, `scripts/nvim-reachability.sh` and the two behavioral
  fragments moved with their history. `scripts/test/80-nvim-reachability.sh` came across as
  `scripts/test/20-reachability.sh` with its other half left behind: lines 18–113 gated a
  `.claude/commands` ↔ workflow contract that has nothing to do with the editor.

- **`theme/palette.toml` is vendored in, and the assertion nothing was running now runs**
  ([dotfiles-core#1122](https://github.com/dotgibson/dotfiles-core/issues/1122)).
  `NVIM-SPLIT-PROPOSAL.md` §3.2/§7(1) describe a `# core:theme:gen` block in the nvim
  colours. There is none and there never was — the editor holds zero hex literals and asks
  the plugin. The real coupling is the reverse: Core's `gen-theme.sh --refresh` resolves the
  palette from the tokyonight revision pinned in `nvim/lazy-lock.json`, at the style named
  in `nvim/lua/gerrrt/utils/palette.lua`, and asserts both agree before it writes. That
  assertion is maintainer-only and never runs on a `--check` path, so across the whole fleet
  it ran nowhere.

  After the split the pin moves here while `palette.toml` stays in Core, so a bump would
  have staled Core's rendered colours silently. `scripts/audit/30-theme.sh` carries the
  assertion, in pure bash, in the repo where the pin now moves — and reads an empty parse as
  its own failure, because two empty strings compare equal.

- **A release line of its own.** `scripts/tag-release.sh` is Core's two-phase shape: phase 1
  proves the tree green and commits `nvim.version` + `CHANGELOG.md` and creates no tag;
  `--publish` resolves the release commit on `origin/main`, then pushes `vX.Y.Z` and the
  moving `vN` alias in one atomic, leased push. Nothing fans out on release —
  `dotfiles-core` bumps its `nvim.lock` with its next release, at its own pace
  (`NVIM-SPLIT-PROPOSAL.md` §7(3)).

- **`stylua.toml`**, and an advisory stylua leg. Nothing has ever formatted this tree; Core
  wired neither shfmt nor stylua. The config is the tree's measured near-fixed-point (Tabs,
  120 columns: 7 of 98 files differ, against 27 at 100), so the leg reports and never reds.
  It becomes a gate once
  [dotfiles-core#1123](https://github.com/dotgibson/dotfiles-core/issues/1123)'s
  byte-identical first sync has landed — until then a red here would be a gate arguing with
  a non-negotiable.

### Fixed

- **The release entry point shipped `100644`, and the gate had no reason to notice.**
  `make publish` died with `Permission denied` before reading a single guard.
  `scripts/audit/05-shape.sh` asserted one direction of the exec-bit rule — every *sourced*
  fragment is non-executable — and nothing asserted the other. Neither the audit nor the
  tests execute `tag-release.sh`, so a full green CI run said nothing. §0a closes it.

### Known gaps

- `pr-link-check` is not ported. Core's version delegates to a 213-line policy script; every
  PR here is currently a numbered step of the split, and porting that policy is scope this
  repo has not earned yet.
- The `:checkhealth` sections still announce themselves as `dotfiles-core:`, and the
  `gerrrt.health` module still calls itself that. Renaming them is a one-line change and the
  wrong one right now: it would break the byte-identical first sync
  ([dotfiles-core#1123](https://github.com/dotgibson/dotfiles-core/issues/1123)), and
  `NVIM-SPLIT-PROPOSAL.md` §6 is explicit that the split moves the tree and does not edit it.

[Unreleased]: https://github.com/dotgibson/dotfiles-nvim/compare/v1.1.3...HEAD
[v1.1.3]: https://github.com/dotgibson/dotfiles-nvim/compare/v1.1.2...v1.1.3
[v1.1.2]: https://github.com/dotgibson/dotfiles-nvim/compare/v1.1.1...v1.1.2
[v1.1.1]: https://github.com/dotgibson/dotfiles-nvim/compare/v1.1.0...v1.1.1
[v1.1.0]: https://github.com/dotgibson/dotfiles-nvim/compare/v1.0.0...v1.1.0
[v1.0.0]: https://github.com/dotgibson/dotfiles-nvim/releases/tag/v1.0.0
