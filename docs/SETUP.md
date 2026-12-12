# t3-pstack setup guide

Detailed setup and recovery reference for `t3-pstack` on [T3 Code](https://github.com/pingdotgg/t3code). For the quick start, see [README.md](../README.md).

## Provider settings

The installer reads `${T3CODE_HOME:-~/.t3}/userdata/settings.json` and never writes to it. Below, `D` stands for the absolute path to `~/.local/share/t3-pstack`. Paste the exact absolute paths the installer prints instead of `~`, because T3 passes environment variables literally and Kiro ignores relative paths or any path containing your home folder.

Configure every provider instance you use in **Settings > Providers**, including built-in defaults (`claudeAgent`, `codex`, `antigravity`, `opencode`), custom instances, and instances turned on only through project overrides (`projectSettingsOverrides`). OpenCode and Kiro are off by default until enabled globally or per project.

Turn **Sensitive** off only for the non-secret path and launch variables below, and keep credentials sensitive. T3 hides Sensitive values from `settings.json`, so the installer cannot verify them (`unchecked (secret)`). If you already saved a path as Sensitive, re-enter it first to unlock the Sensitive toggle, then turn it off.

Keep these settings inside T3 Code only; putting them in your shell or a project exposes `t3-pstack` outside T3 and fails `doctor`.

- **Claude Code (`claudeAgent`):** Set `CLAUDE_CODE_PLUGIN_DIRS=D/plugin` in **Environment** with Sensitive off. If that variable already has entries, append the path using `:` on macOS and Linux or `;` on Windows. One private copy serves every Claude account on the machine.
- **Codex (`codex`):** Use an existing Codex installation (`setupMode` cannot be `managed`), because T3's managed Codex replaces launch arguments and cannot load `t3-pstack`. Append `-c plugins.t3-pstack@t3-pstack.enabled=true` to **Launch arguments**. If the instance sets a nonempty `T3CODE_CODEX_LAUNCH_ARGS` environment variable, append the flag there instead with Sensitive off, since it overrides Launch arguments. Direct Codex launches can still show an installed, disabled `t3-pstack@t3-pstack` row, which is expected.
- **Antigravity (`antigravity`):** Nothing to configure. T3 gives each instance a private profile under `${T3CODE_HOME:-~/.t3}/userdata/providers/antigravity/<sha256-of-instance-id>`. Requires Antigravity 1.5 or later, since 1.4.x ACP runtimes load neither plugins nor session-start hooks. Keep `t3-pstack` out of global overrides in `~/.gemini/config/config.json`.
- **OpenCode 1 or 2 (`opencode`):** Off by default. Leave `serverUrl` blank so T3 launches a dedicated server; with an external `serverUrl`, T3 attaches no MCP tools and the installer cannot verify discovery. Set `OPENCODE_CONFIG=D/opencode.json` in **Environment** with Sensitive off. If you already set `OPENCODE_CONFIG`, merge shared settings into your base OpenCode config before switching, and avoid static plugin entries in `OPENCODE_CONFIG_CONTENT`. See [OpenCode current setup](OPENCODE.md#current-setup).
- **Kiro (`kiro`):** Off by default. Set `KIRO_HOME=D/kiro/<instance-id>` in **Environment** using the exact absolute directory printed for that instance, with Sensitive off. When an instance ID contains characters outside `[a-zA-Z0-9_-]`, the directory name is the SHA-256 hex digest of the ID. Keep it separate from `~/.kiro`, any shell `KIRO_HOME`, and symlinks back into shared discovery. Because no credentials are copied, you may need to sign in to Kiro again. Kiro's session-start hook requires `sh`.

Once your settings are saved, run `update` from your home folder so Kiro populates its private home and the installer verifies every instance:

```shell
npx -y github:chhoumann/t3-pstack update
```

Run `doctor`, restart provider servers, and open a fresh T3 Code thread.

## Upgrading

Upgrading from 2.x to 3.0.0 moves `t3-pstack` from global discovery to T3-only launches:

1. Run `npx -y github:chhoumann/t3-pstack update` from your home folder. The installer immediately retires recognized global loaders and disables Codex standalone discovery, even before you configure T3 Code. Until setup finishes, new T3 threads will not load `t3-pstack`.
2. Copy the printed settings into every T3 provider instance you use (see [Provider settings](#provider-settings)), turning Sensitive off only for non-secret paths.
3. Run `npx -y github:chhoumann/t3-pstack update` again, then verify with `npx -y github:chhoumann/t3-pstack doctor`.
4. Restart provider servers and open fresh T3 Code threads. Existing thread histories stay intact.

What changes for each provider:

- **Claude Code:** Installs one private copy at `D/plugin`, uninstalls verified user-scope `t3-pstack` registrations with `--keep-data`, and removes the verified single-plugin marketplace so auto-updates stop. Claude accounts, transcripts, and plugin data stay in place. Project or local scopes and entries in `settings.local.json` or `managed-settings.json` are left for your review.
- **Codex:** Sets `plugins."t3-pstack@t3-pstack".enabled = false` in user config so direct Codex launches stay clean (they can still show a disabled row). Pins Git marketplaces to the release tag (`v3.0.0`), verifies the staged plugin tree and frozen hook (`tools/frozen-hooks.json`), and trusts the hook through `codex app-server`. Because Codex 0.164 and later reset hook trust whenever plugin files change, run `update` after every release. On `disable`, the installer removes the plugin registration, cache, and verified single-plugin Git marketplace so a refresh under T3's launch arguments cannot reinstall it. Local marketplaces remain, and shared or unverified Git marketplaces are flagged for manual review.
- **Antigravity:** Installs into each T3 profile, removes recognized global copies at `~/.gemini/config/plugins/t3-pstack`, and reports any global enable override in `~/.gemini/config/config.json`.
- **OpenCode:** Removes the generated global loader (`plugins/t3-pstack.js`) and owned `t3-pstack` copy from OpenCode's config folder.
- **Kiro:** Removes verified skill links, `hooks/t3-pstack.json`, and the owned `t3-pstack` copy from shared homes. Separate Kiro accounts remain separate.

Missing launch settings on an enabled instance with an available CLI report `setup needed` and exit 1. Disabled instances and instances whose CLI is missing from `PATH` print warnings with the settings to add before using them. The one exception is a Claude Code or Codex home that already holds a `t3-pstack` cache or marketplace while its CLI is missing, which fails as unchecked.

Before replacing or removing an owned copy, the installer backs up unexpected extra files to `t3-pstack.saved-<uuid>` and prints the backup path. Unrecognized directories, symlinks, modified hook files, unverified marketplace sources, and plain or same-name skills in `~/.agents/skills`, `~/.gemini/config/skills`, or host `skills/` folders are never deleted automatically; move or rename them manually as reported.

Migrating `t3-pstack` does not touch [orca-pstack](https://github.com/chhoumann/orca-pstack). Run each port's own installer separately.

## Custom locations

On every run, the installer checks default homes (`~/.claude`, `~/.codex`, `${XDG_CONFIG_HOME:-~/.config}/opencode`, and `~/.kiro` when present), shell overrides (`CLAUDE_CONFIG_DIR`, `CODEX_HOME`, `KIRO_HOME`, `OPENCODE_CONFIG_DIR`), instances listed in T3's settings, distinct Codex shadow homes, and any homes you pass by flag. It stores no path history or provider list, so repeat custom environment variables and flags on every run. A `standalone clean` summary covers only those inspected homes.

- **`T3CODE_HOME`:** Keep `T3CODE_HOME` consistent on every run so the installer reads the same `${T3CODE_HOME:-~/.t3}/userdata/settings.json`.
- **Extra and hidden homes:** Pass `--claude-home <dir>`, `--codex-home <dir>`, or `--kiro-home <dir>` (repeatable) to cover older, custom, or secret-configured provider homes. If a T3 instance marks `CLAUDE_CONFIG_DIR`, `CODEX_HOME`, or `KIRO_HOME` as Sensitive, the installer reports `provider home unchecked (secret)` until you turn Sensitive off or pass the matching flag.
- **Codex shadow homes:** T3's auth overlay symlinks `config.toml`, `plugins`, and `skills` to the shared home. If a shadow home shares only one of `config.toml` or `plugins`, `doctor` reports a partial shadow to repair before updating.
- **Forks and `--source`:** Running `npx -y github:<owner>/t3-pstack <verb>` automatically uses `<owner>/t3-pstack` as the source. A remote `--source <owner/repo|git URL>` selects the marketplace source while private plugin files still come from the installer package you invoked. A local directory `--source ./t3-pstack` supplies both and needs no release tag. Repeat the same `--source` on every command, and keep credentials, query strings, and URL fragments out of source URLs or the installer will reject them.
- **Diagnostic flags:** Pass `--catalog <file>` to validate model sheet targets against a saved `orchestrator_capabilities` JSON, or `--json` for structured output.

## Model sheet

`t3-pstack` reads one model sheet per machine at `~/.config/t3-pstack/models.md` (or `$XDG_CONFIG_HOME/t3-pstack/models.md`), mapping each role to a T3 provider instance, model, and reasoning options.

Releases before 2.0.0-rc.3 kept `t3-pstack-models.md` inside `$CLAUDE_CONFIG_DIR` (`~/.claude`) or `$CODEX_HOME` (`~/.codex`). `install` and `update` move a consistent legacy home sheet to the machine path and leave a symlink in each Claude Code and Codex home. Where the OS refuses symlinks, such as Windows without Developer Mode, the installer writes a copy and `doctor` warns that it will not track later edits. While no machine sheet exists, the session-start hook and `setup-pstack` still fall back to that legacy file on Claude Code and Codex.

To generate or update a validated sheet from T3's `orchestrator_capabilities`, run the setup input for your host in a T3 Code thread:

- **Claude Code, Antigravity:** `/t3-pstack:setup-pstack`
- **Codex:** `$t3-pstack:setup-pstack`
- **OpenCode:** `setup-pstack`
- **Kiro:** `/setup-pstack`

The sheet grammar is checked by `plugins/pstack/skills/setup-pstack/scripts/t3-sheet.mjs`:

- Write one `<role>: <value>` line per role: lowercase role name, one space after the colon, no indentation or Markdown markup. Blank lines and `#` comments are ignored.
- A concrete entry is `<providerInstanceId>/<modelId>` followed by optional space-separated `<optionId>=<value>` pairs. Parsing splits on the first `/`, keeping model IDs that contain `/` (such as `opencode/opencode/deepseek-v4.1-flash-free`) intact. Provider instance IDs and option names come from `orchestrator_capabilities` and vary by provider and machine: `effort` on Claude, `reasoningEffort` on Codex and Grok, `thought_level` on Antigravity, and `agent` or `variant` on OpenCode.
- `inherit-parent` (alias `auto`) takes no options and tells `delegate_task` to omit `target`, running the child task on the parent thread's model.
- List roles (`arena runners`, `interrogate reviewers`, `arena cross-judge pool`) take comma-separated entries spanning at least two concrete model families with no duplicate concrete targets. A model's family is the first segment of the model ID's last `/` part (such as `claude`, `gpt`, or `gemini`), except `claude-fable-*` is its own family (`claude-fable`). `inherit-parent` and `auto` do not count toward the two-family minimum, though each alias entry still takes a seat in `arena runners` and `interrogate reviewers`.
- `session hook: on` or `session hook: off` on its own line controls automatic routing in new T3 threads while leaving skills callable on request.

These nine roles and shipped defaults come from `plugins/pstack/models.json`; any omitted role uses its skill's built-in default:

- **Default tier** (`claudeAgent/claude-opus-5-5 effort=xhigh`): `feature, refactoring` (one role label), `bug-fix`, `perf-issue`, `hillclimb`, `judgment and prose`.
- **Fast tier** (`claudeAgent/claude-opus-5-5 effort=high`): `swarm workers`.
- **Panels** (`claudeAgent/claude-fable-5-2 effort=high, claudeAgent/claude-opus-5-5 effort=high, antigravity/gemini-4-neon thought_level=xhigh`): `arena runners`, `interrogate reviewers`.
- **Cross-judge pool** (`claudeAgent/claude-opus-5-5 effort=high, antigravity/gemini-4-neon thought_level=xhigh`): `arena cross-judge pool`. Arena picks one judge from this ordered list using a vendor other than the parent thread's. Fable and Claude share one vendor, `inherit-parent` and `auto` never judge, and candidates never run simultaneously.

Retired role lines from older sheets pass `doctor` with a warning until `setup-pstack` removes them.

For example, choosing two reviewers from the three-entry shipped panel looks like this (two is a custom choice, not the default):

```text
interrogate reviewers: claudeAgent/claude-opus-5-5 effort=high, antigravity/gemini-4-neon thought_level=xhigh
```

In a T3 Code thread, `interrogate` calls `delegate_task` once per reviewer with `role: "review"` and that entry's `providerInstanceId`, `model`, and `options` in `target` (or omits `target` for `inherit-parent` or `auto`). It copies uncommitted changes into each reviewer's worktree, reruns every reported command, merges duplicate findings, and prints a dispatch ledger.

Because the session-start hook reads the sheet when a thread starts, and again after compaction on Claude Code and Kiro, open a fresh T3 Code thread after editing the sheet. `doctor` checks sheet syntax; pass `--catalog <file>` or run `t3-sheet.mjs <sheet.md> <catalog.json>` to verify targets and options against your T3 provider catalog.

## Troubleshooting

The installer separates missing T3 settings (`setup needed`) from installation errors (`incomplete`). Exit 0 means every check passed (warnings still exit 0, so inspect any `warn` lines printed by `doctor` or `status`), exit 1 means at least one check failed, and exit 2 means invalid CLI usage or a top-level error such as a credentialed `--source` URL or a non-file entry at `~/.local/share/t3-pstack/off`.

Summary line phrases:

- **`T3 on` / `T3 off`:** Reflects `~/.local/share/t3-pstack/off`, not whether setup is complete.
- **`setup needed`:** An enabled provider instance with an available CLI is missing its T3 launch setting. Add the printed setting with Sensitive off for non-secret paths, run `update`, then run `doctor`.
- **`incomplete`:** A non-launch check failed, such as missing or changed plugin files, an untrusted Codex hook, unknown ownership, a standalone leak, or an invalid model sheet. Follow each `fix:` line printed by `doctor`.
- **`standalone clean` / `standalone unchecked`:** `standalone clean` covers checked locations only and can appear alongside `setup needed`. `standalone unchecked` means T3 settings could not be read, a provider home variable was hidden as Sensitive, a CLI was missing from `PATH`, or same-name skills need review.
- **`session hook on` / `session hook off` / `session hook unchecked`:** Shows the sheet's hook state; `skills available on request` appears when `T3 on` and `session hook: off`.
- **`host settings unverified`:** Appears when T3's `settings.json` was missing, unreadable, or listed zero supported provider instances.

Common fixes:

- **Shell environment leak (`CLAUDE_CODE_PLUGIN_DIRS` or `OPENCODE_CONFIG` includes the T3 plugin):** Remove the variable from your shell environment and keep it only in T3 Code's provider instance Environment.
- **Managed Codex (`is managed by T3 and ignores launch arguments`):** Switch that Codex instance in T3 Code to an existing Codex installation.
- **Codex hook untrusted or modified:** Run `npx -y github:chhoumann/t3-pstack update` so the installer re-verifies the plugin and trusts the hook.
- **OpenCode external `serverUrl` or existing overlay:** Leave `serverUrl` blank for a dedicated server, or see [OpenCode current setup](OPENCODE.md#current-setup).

GitHub PR workflows such as `babysit` (`watch-pr`) and `shipping` optionally use the GitHub CLI (`gh`) and [Bun](https://bun.sh/). Neither is required to install `t3-pstack` or run local reviews.

To roll back to 2.11.1, follow the [3.0.0 release notes](../CHANGES.md#300---load-pstack-only-on-t3-launches): run `disable`, remove the T3 launch settings above, and run the pinned 2.11.1 install command listed there. Rolling back restores global discovery outside T3 Code:

- Delete the empty off marker (`rm ~/.local/share/t3-pstack/off`, or `Remove-Item ~/.local/share/t3-pstack/off` in PowerShell), or a later `update` will remove the global install and leave `t3-pstack` off.
- Pin `#v2.11.1` on every installer command while staying on 2.11.1.
- Claude Code may still fetch the latest marketplace version and report a version mismatch.

When returning to 3.0.0, run `npx -y github:chhoumann/t3-pstack update` and repeat [Provider settings](#provider-settings).

<!-- README artwork
Edit docs/readme/hero.svg and docs/readme/review.svg directly. Outline t3-pstack in Inter Display Bold 700 at 70 px, tracking -1.5 px, x 36, baseline 99, fitted width 312.
Field #101827, boxes #19273B, frame and dots #425775, text #F5F8FF, arrows #C3CDDF, prefix and left #FFB36B, right #FF8FAF.
For docs/readme/install-status.png (3.0.0), run the README install command in a clean home with T3 Code and real CLIs. Configure Claude and Codex in T3, then run update, doctor and status. Use a $ prompt, 57 columns and DejaVu Sans Mono at 14 px. At 2x, use 17 × 40 px cells, 32 px top and bottom padding, 27 px left and 28 px right padding, and 32 px gaps. Display at 512 px wide. Crop whole unedited rows, retain warnings and verify exits. Export opaque RGB without metadata.
Refresh for release, output, setup or default changes. Recheck both backgrounds at 768, 309 and 239 px.
-->
