# Changelog

## v0.0.5

A patch release fixing upgrades for URL sources whose pinned checksum changed.

### Fixed

- `shcomp install` refetches a cached URL when its content no longer matches the
  source's `sha256`, instead of failing with a checksum mismatch and reusing the
  old file. `shcomp load` also rejects a stale cached URL rather than generating
  a completion from it.

## v0.0.4

A patch release for the zsh and fish paths: gradle's zsh completion is fixed
upstream, so shcomp no longer needs its workaround, and two fish bugs that made
`doctor --check` noisy are fixed.

### Changed

- The zsh shim and completion probe no longer set `no_nomatch`. Upstream
  `gradle/gradle-completion#278` quotes the exclusion groups in `_gradle`, so
  the workaround from v0.0.2 is removed. The embedded gradle registry item pins
  the fixed `_gradle` and the current `gradle-completion.bash`. Run
  `shcomp install` to rewrite the old shims and prewarm the new script.
- A shared `[tools.completions]` source now applies only to shells declared in
  `tools.shells`. A tool that lists only zsh and bash no longer gets a fish
  shim, and a per-shell completion entry still opts its shell in.

### Fixed

- Fish completion validation accepts long options and options before the
  command selector, so `complete --keep-order ... --command cargo` and similar
  generated scripts are valid.
- `doctor --check` finds its path-list sentinels even when an interactive fish
  emits terminal control sequences before them.

## v0.0.3

A quality-of-life release for zsh and fish; the plan is in `PLAN.md` under
"v0.0.3 plan". Entries land with each layer.

### Added

- Cached scripts carry a `<key>.json` sidecar naming the command, shell,
  binary, and source kind. `shcomp clean --stale` removes the scripts no load
  can reach, `clean <tool>...` and `clean -s <shell>` scope a removal, and
  `-n/--dry-run` lists without removing. `install` prunes stale scripts
  quietly (`install --json` reports `pruned`).
- `shcomp load` records each cold load's outcome under the cache's `state/`
  directory, rewriting it only when the outcome changes. `doctor` gained a
  `loads` section: a generator that failed (with the first line it wrote to
  stderr, which the prompt never shows) and a shell whose shims are installed
  but have never loaded.
- `doctor` checks fish the way it checks zsh: a `fish` section reports missing
  and foreign shims as errors and stale or orphaned ones as warnings, `--check`
  runs each fish generator and one completion through fish, and `dirs` lists
  the fish directory. Each shell is checked only when `[settings].shells`
  includes it.
- `doctor` warns when two config keys select the same registry tool
  (`tv is selected twice (tv, alexpasmantier/television/tv)`). `add` compares
  resolved tools too: adding a tool that is already selected under another key
  writes nothing, and new `--alias` values go to the existing key.

- `ls --shell <zsh|fish>` describes one shell: its source, its cache state,
  and only the tools that complete in it. `ls --json` gains a `caches` object
  with each shell's `{ state, script, key }`; `cache` stays.

- `add` describes a command the registry does not know: `--run` (every
  shell), `--run-zsh`, `--run-fish`, `--url` with `--shell`, and `--usage`
  write a `[[registry]]` item into the config. `{shell}` and `{bin}` are
  placeholders, and a leading word naming the command becomes `{{ bin }}`.
  Before writing, `add` checks the command is on `PATH`, runs the source once
  per shell, and prints the item; a failing shell stops the write, and
  `--dry-run` stops after the checks. Describing the same command again
  replaces its item.
- `add` accepts several references.
- `shcomp edit` opens the config in `$VISUAL`/`$EDITOR` on a copy, and writes
  it only when it parses, validates, and resolves; it prints the diff and then
  reconciles like `install` (`--no-install`, `--no-prewarm`). An invalid edit
  leaves the config alone and keeps the draft, with a retry prompt under a
  terminal.

- `shcomp which <command>` explains one command: its selection, the registry
  item and layer, the resolved binary with its real path and version, and per
  shell the source, cache state and key, shim, and last load, plus any mise
  stub. It never runs the vendor. An unselected command gets the `add` line
  that would select or describe it. `--shell` and `--json`.

- `doctor --check` starts the interactive zsh and fish with a timeout and reads
  `fpath` / `fish_complete_path` back (ADR-0012): it reports whether the loading
  line is in effect (with the line to add), a `_cmd` or `cmd.fish` earlier on
  the path that shadows a shim, and a static `_shcomp` or `shcomp.fish` left by
  v0.0.1 (with the `rm` to run).

### Changed

- `install` and `add` print a shell's loading line only when shcomp has no
  evidence it is in effect: a shim has loaded there, or the last
  `doctor --check` found the directory on the path.

- `ls`'s `Cache` column shows every installed shell (`warm/cold`, `-` for no
  source) under a `Cache (zsh/fish)` header.
- `complete-word --shell` defaults to `$SHELL` when that is zsh or fish, and to
  zsh otherwise.

- `install` prewarms by default: it generates each selected tool's script for
  the version on `PATH`, so the first Tab is warm (ADR-0010). `add` prewarms
  the tools it added. `--no-prewarm` and `[settings].prewarm = false` opt out;
  `install --prewarm` overrides the setting. A generator that fails is a note
  in the summary, not an install failure, and the summary prints one
  `prewarmed N script(s)` line instead of one line per script.

- `doctor` reports shcomp's own mise packslip overlap as `ok`: shcomp installed
  through packslip always has a mise stub, and its own shim wins. Every other
  overlap is still a warning.
- `doctor` counts fish scripts in the cache too.

## v0.0.2

shcomp is pre-v1: this release settles the CLI and is allowed to break v0.0.1.
The full rationale is in `PLAN.md` under "v0.0.2 plan"; this is the list a user
has to act on.

### Added

- `kind = "usage"` sources: a command (or file/URL) that yields a usage KDL
  spec, rendered into a completion by the `usage` CLI with a binary-scoped
  cache key. `[settings].usage_bin` chooses the executable; `usage` becomes a
  runtime dependency for those tools only.

- fish support: `${XDG_DATA_HOME}/shcomp/fish/completions` with one
  `fish_complete_path` line, a version-checking loader that follows a `PATH`
  switch between Tabs, and `complete-word --shell fish` through
  `complete --do-complete`. Registry items for `gh`, `uv`, `chezmoi`, `just`,
  and `zellij` gained fish sources. `install`/`uninstall` take `-s/--shell`, and
  `[settings].shells` defaults to both.
- `ls` gained a `Shells` column.

### Fixed

- A zsh completion no longer aborts when a vendor script leaves an `_arguments`
  exclusion group unquoted. gradle's does, and the shim now sets `no_nomatch`
  for the vendor body; `doctor --check` also runs one real completion per tool
  and reports a failing one. Filed upstream as
  [gradle/gradle-completion#273](https://github.com/gradle/gradle-completion/issues/273).
- `ls`, `search`, `doctor`, `install`, and `complete-word` tables fit the
  terminal without splitting words, styled or not (`NO_COLOR`, `TERM=dumb`).
  A pipe honours an exported `COLUMNS` and otherwise keeps one line per row.
  When the longest words still do not fit, `ls` and `search` drop
  `Description`, then `Source`.

### Breaking changes

- `shcomp ls` prints a table with `Tool`, `Repo`, `Source`, `Cache`, `Owner`, and
  `Description` columns, and gains `--no-header` and `--all`. `--json` replaces
  the flat `cached` / `mise_owned` booleans with `cache { state, script, key }`
  and `owner`.
- `shcomp completion <shell> --install` is removed. `shcomp install` owns
  shcomp's own completion entry, in the same directory as every other shim;
  `shcomp completion <shell>` still prints a script.
- `shcomp doctor` exits 1 when a check fails, and reports sections instead of
  prose lines.
- `shcomp add` reconciles by default: it writes the shim and fetches URL
  sources, like `mise use`. Pass `--no-install` for the v0.0.1 behavior. It
  gains `-n/--dry-run`, `--dry-run-code`, and `-f/--force`, which replaces a
  selection's aliases instead of merging them.
- `shcomp install` prints a status table per tool and gains `-n/--dry-run` and
  `--json`.
- shcomp installs its own completion without a config entry, and `owner` in
  `ls` is `shcomp` or `shcomp+mise` rather than `mise`.
- Commands mise installed from a packslip are no longer skipped: shcomp writes
  its shim for every selected tool, and `doctor` reports the overlap so a
  duplicate mise stub can be removed.
- A registry source may declare `kind = "usage"` (later in this release),
  `[settings]` gains `log` and `log_file`, and `-v`/`-q`, `SHCOMP_LOG`, and
  `SHCOMP_LOG_FILE` control tracing.

## v0.0.1

First tagged release. zsh only.

- A curated embedded registry for `gh`, `chezmoi`, `uv`, `cargo`, `android`,
  `tv`, `zellij`, `herdr`, `dotnet`, `bun`, `eza`, `gradle`, and `just`.
- User registry items under `$XDG_CONFIG_HOME/shcomp/registry/` and inline
  `[[registry]]` items.
- Tool references by name, workspace, workspace/tool, GitHub URL, SSH URL, or
  `gh:` prefix.
- A version-dispatching zsh shim: one autoloaded file per command, no process
  at startup, no fork on a warm Tab.
- `shcomp install`, `uninstall`, `doctor`, `ls`, `add`, `clean`,
  `complete-word`, `schema`, `usage`, and `completion`.
- URL sources fetched only at install, with optional `sha256` verification.
- Registry-declared version discovery for tools whose install path does not
  carry the version.
- `complete-word` orchestrates a real zsh completion context through a PTY
  harness; it does not reimplement completion.
