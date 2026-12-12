# t3-pstack setup guide

Reference for configuring [T3 Code](https://github.com/pingdotgg/t3code) provider instances, upgrading from 2.x, passing custom homes, editing the model sheet, and troubleshooting `t3-pstack`. Start with [README.md](../README.md) for the quick path.

## Provider settings

The installer reads `${T3CODE_HOME:-~/.t3}/userdata/settings.json` and never writes to it. Below, `D` stands for the absolute path to `~/.local/share/t3-pstack`. Always paste the exact absolute paths the installer prints instead of `~`, because T3 passes environment variables literally and Kiro ignores non-absolute or home-containing `KIRO_HOME` paths.

Configure every provider instance you use in T3 Code, including built-in defaults (`claudeAgent`, `codex`, `antigravity`, `opencode`), custom instances, and instances turned on only through project overrides (`projectSettingsOverrides`). OpenCode and Kiro are off by default unless enabled in T3 settings or in a project override.

**Turn Sensitive off only for the non-secret path and launch variables below.** T3 hides Sensitive environment values from `settings.json`, so the installer cannot verify them (`unchecked (secret)`). If you already saved a path as Sensitive, re-enter the path first to make the Sensitive toggle available, then turn Sensitive off. Keep API keys, tokens, and credentials sensitive. Keep these launch settings inside **Settings > Providers** in T3 Code only; putting them in your shell environment or a project config exposes `t3-pstack` outside T3 and fails `doctor`.

- **Claude Code (`claudeAgent`):** Set `CLAUDE_CODE_PLUGIN_DIRS=D/plugin` in **Environment** with Sensitive off. If `CLAUDE_CODE_PLUGIN_DIRS` already has entries, append the path using `:` on macOS and Linux or `;` on Windows. One private copy serves every Claude account on the machine.
- **Codex (`codex`):** Choose an existing Codex installation (`setupMode` must not be `managed`). T3's managed Codex replaces launch arguments and cannot load `t3-pstack`. Append `-c plugins.t3-pstack@t3-pstack.enabled=true` to **Launch arguments**. If the instance sets a nonempty `T3CODE_CODEX_LAUNCH_ARGS` environment variable, append that flag there instead with Sensitive off, because it overrides Launch arguments. A standalone Codex launch can show an installed, disabled `t3-pstack@t3-pstack` row; that is expected.
- **Antigravity (`antigravity`):** No launch setting is required. T3 gives each instance a private profile under `${T3CODE_HOME:-~/.t3}/userdata/providers/antigravity/<sha256-of-instance-id>`. Requires Antigravity 1.5 or later, because 1.4.x ACP runtimes load neither plugins nor session-start hooks. Do not enable `t3-pstack` globally in `~/.gemini/config/config.json`.
- **OpenCode 1 or 2 (`opencode`):** Off by default. Leave `serverUrl` blank so T3 launches a dedicated server; with an external `serverUrl`, T3 attaches no MCP tools and the installer cannot verify discovery. Set `OPENCODE_CONFIG=D/opencode.json` in **Environment** with Sensitive off. If you already set `OPENCODE_CONFIG`, merge shared settings into your base OpenCode config before switching, and do not add a static plugin entry to `OPENCODE_CONFIG_CONTENT`. See [OpenCode current setup](OPENCODE.md#current-setup).
- **Kiro (`kiro`):** Off by default. Set `KIRO_HOME=D/kiro/<instance-id>` in **Environment** using the exact absolute directory printed for that instance, with Sensitive off. If the instance ID contains characters outside `[a-zA-Z0-9_-]`, the directory uses the SHA-256 hex digest of the ID. Keep it separate from `~/.kiro`, any shell `KIRO_HOME`, and symlinks back into shared discovery. No credentials are copied, so a separate Kiro login may be needed. Kiro's session-start hook requires `sh`.

After saving your settings in T3 Code, run `update` from your home folder so Kiro populates its private home and the installer checks every instance, then run `doctor`, restart provider servers, and open a fresh T3 Code thread:

```shell
npx -y github:chhoumann/t3-pstack update
```

## Upgrading

Upgrading from 2.x to 3.0.0 moves `t3-pstack` from global discovery to T3-only launches:

1. Run `npx -y github:chhoumann/t3-pstack update` from your home folder. The installer immediately retires recognized global loaders and disables Codex standalone discovery, even before you configure T3 Code. New T3 threads lack `t3-pstack` until setup finishes.
2. Copy the printed settings into every T3 provider instance you use (see [Provider settings](#provider-settings)), turning Sensitive off only for non-secret paths.
3. Run `npx -y github:chhoumann/t3-pstack update` again, then check with `npx -y github:chhoumann/t3-pstack doctor`.
4. Restart provider servers and open fresh T3 Code threads. Existing thread histories stay intact.

What the installer retires and preserves per provider:

- **Claude Code:** Installs one private copy at `D/plugin`, uninstalls verified user-scope `t3-pstack` marketplace registrations with `--keep-data`, and removes the verified single-plugin marketplace so auto-updates stop. Claude accounts, transcripts, and plugin data stay in place. Non-user scopes (project or local) and entries in `settings.local.json` or `managed-settings.json` are left for your review.
- **Codex:** Sets `plugins."t3-pstack@t3-pstack".enabled = false` in user config so standalone launches stay clean, while showing a disabled row in direct Codex launches. Pins Git marketplaces to the release tag (`v3.0.0`), stages and verifies the plugin tree and frozen hook (`tools/frozen-hooks.json`), and trusts the hook through `codex app-server`. Codex 0.164 and later reset hook trust whenever plugin files change, so run `update` after every release. On `disable`, the installer removes the plugin registration, cache, and verified single-plugin Git marketplace so a refresh under T3's launch arguments cannot reinstall the plugin. Local marketplaces remain, and shared or unverified Git marketplaces are reported for manual review.
- **Antigravity:** Installs into each T3 profile and removes recognized global copies at `~/.gemini/config/plugins/t3-pstack`. Reports any global enable override in `~/.gemini/config/config.json`.
- **OpenCode:** Removes the generated global loader (`plugins/t3-pstack.js`) and owned `t3-pstack` copy from OpenCode's config folder.
- **Kiro:** Removes verified skill links, `hooks/t3-pstack.json`, and the owned `t3-pstack` copy from shared homes. Separate Kiro accounts stay separate.

**Warnings and unknown copies.** Missing launch settings on an enabled instance with an available CLI produce `setup needed` and exit 1. Disabled instances and instances whose CLI is missing on `PATH` produce warnings with the settings to add before using them. One exception is a Claude Code or Codex home that already holds a `t3-pstack` cache or marketplace while its CLI is missing; that fails as unchecked. Before replacing or removing an owned copy, the installer saves unexpected extra files to a backup directory (`t3-pstack.saved-<uuid>`) and prints its path. Unrecognized directories, symlinks, modified hook files, unverified marketplace sources, and plain or same-name skills in `~/.agents/skills`, `~/.gemini/config/skills`, or host `skills/` folders are never deleted automatically; inspect and move or rename them as reported.

Migrating `t3-pstack` does not migrate [orca-pstack](https://github.com/chhoumann/orca-pstack). Run each port's own installer separately.

## Custom locations

The installer checks default homes (`~/.claude`, `~/.codex`, `${XDG_CONFIG_HOME:-~/.config}/opencode`, and `~/.kiro` when present), shell overrides (`CLAUDE_CONFIG_DIR`, `CODEX_HOME`, `KIRO_HOME`, `OPENCODE_CONFIG_DIR`), T3 settings instances, distinct Codex shadow homes, and any homes you pass by flag. It stores no path history or provider list, so repeat every custom environment variable and flag on every invocation.

- **`T3CODE_HOME`:** Set the same `T3CODE_HOME` on every run so the installer always reads `${T3CODE_HOME:-~/.t3}/userdata/settings.json`.
- **Additional and hidden homes:** Pass `--claude-home <dir>`, `--codex-home <dir>`, or `--kiro-home <dir>` (each flag can be repeated) to include older, custom, or secret-configured provider homes. If a T3 instance marks `CLAUDE_CONFIG_DIR`, `CODEX_HOME`, or `KIRO_HOME` as Sensitive, the installer reports `provider home unchecked (secret)` until you turn Sensitive off or pass the matching flag.
- **Codex shadow homes:** T3's auth overlay links `config.toml`, `plugins`, and `skills` to the shared home. If a shadow home shares only one of `config.toml` or `plugins`, `doctor` reports a partial shadow to repair before updating.
- **Checked scope:** A `standalone clean` summary covers only the homes inspected on that run.
- **Forks and `--source`:** Running `npx -y github:<owner>/t3-pstack <verb>` automatically uses `<owner>/t3-pstack` as the source. A remote `--source <owner/repo|git URL>` selects the marketplace source while private plugin files still come from the installer package you invoked. A local directory `--source ./t3-pstack` supplies both the private plugin files and the local marketplace and needs no release tag. Repeat the same `--source` on every command. Keep credentials, tokens, query strings, and URL fragments out of source URLs; the installer rejects credentialed URLs.
- **Diagnostic flags:** Pass `--catalog <file>` to validate model sheet targets against a saved `orchestrator_capabilities` JSON, or `--json` for structured output.

## Model sheet

`t3-pstack` uses one model sheet per machine at `~/.config/t3-pstack/models.md` (`$XDG_CONFIG_HOME/t3-pstack/models.md` when set). The model sheet assigns T3 provider instances, models, and reasoning options to jobs (roles).

**Legacy per-home lookup.** Releases before 2.0.0-rc.3 kept `t3-pstack-models.md` inside `$CLAUDE_CONFIG_DIR` (`~/.claude`) or `$CODEX_HOME` (`~/.codex`). `install` and `update` move a consistent legacy home sheet to the machine path and leave a symlink in each Claude Code and Codex home. Where the OS refuses symlinks, such as Windows without Developer Mode, the installer writes a copy and `doctor` warns that the copy will not track later edits. While the machine sheet is absent, the session-start hook and `setup-pstack` still fall back to that legacy file on Claude Code and Codex.

**Interactive setup.** Run the matching chat input in a T3 Code thread so `setup-pstack` reads T3's `orchestrator_capabilities` and writes a validated sheet:

- **Claude Code, Antigravity:** `/t3-pstack:setup-pstack`
- **Codex:** `$t3-pstack:setup-pstack`
- **OpenCode:** `setup-pstack`
- **Kiro:** `/setup-pstack`

**Sheet grammar** (checked by `plugins/pstack/skills/setup-pstack/scripts/t3-sheet.mjs`):

- Each setting is one `<role>: <value>` line: lowercase role name, one space after the colon, no indentation or Markdown markup. Blank lines and `#` comments are ignored.
- A concrete entry has the form `<providerInstanceId>/<modelId>` followed by optional space-separated `<optionId>=<value>` pairs. Parsing splits on the first `/`, so model IDs containing `/`, such as `opencode/opencode/deepseek-v4.1-flash-free`, stay intact. Provider instance IDs and option names come from `orchestrator_capabilities` and can differ per machine: `effort` on Claude, `reasoningEffort` on Codex and Grok, `thought_level` on Antigravity, and `agent` or `variant` on OpenCode.
- `inherit-parent` (alias `auto`) takes no options and causes `delegate_task` to omit `target`, running the child task on the parent thread's model.
- List roles (`arena runners`, `interrogate reviewers`, `arena cross-judge pool`) take comma-separated entries with at least two concrete model families and no duplicate concrete targets. A model's family is the first segment of the model ID's last `/` part, such as `claude`, `gpt`, or `gemini`, except `claude-fable-*` is its own family (`claude-fable`). `inherit-parent` and `auto` do not count toward the two-family minimum. In `arena runners` and `interrogate reviewers`, each alias entry still runs a seat.
- `session hook: on` or `session hook: off` on its own line controls automatic routing in new T3 threads while leaving skills callable on request.

**Roles and shipped defaults.** These nine roles come from `plugins/pstack/models.json`. Any omitted role uses its skill's built-in default:

- **Default tier** (`claudeAgent/claude-opus-5-5 effort=xhigh`): `feature, refactoring` (one role label), `bug-fix`, `perf-issue`, `hillclimb`, `judgment and prose`.
- **Fast tier** (`claudeAgent/claude-opus-5-5 effort=high`): `swarm workers`.
- **Panels** (`claudeAgent/claude-fable-5-2 effort=high, claudeAgent/claude-opus-5-5 effort=high, antigravity/gemini-4-neon thought_level=xhigh`): `arena runners`, `interrogate reviewers`.
- **Cross-judge pool** (`claudeAgent/claude-opus-5-5 effort=high, antigravity/gemini-4-neon thought_level=xhigh`): `arena cross-judge pool`. Arena picks one judge from this ordered list using a vendor other than the parent thread's. Fable and Claude share one vendor, `inherit-parent` and `auto` never judge, and candidates never run simultaneously.

Retired role lines from older sheets pass `doctor` with a warning until `setup-pstack` drops them.

**Two-reviewer example.** Choosing two entries from the three-entry shipped panel looks like this. Two entries is an example user choice, not the default:

```text
interrogate reviewers: claudeAgent/claude-opus-5-5 effort=high, antigravity/gemini-4-neon thought_level=xhigh
```

In a T3 Code thread, `interrogate` calls `delegate_task` once per reviewer with `role: "review"` and that entry's `providerInstanceId`, `model`, and `options` in `target`, or omits `target` for `inherit-parent` or `auto`. It copies uncommitted changes into each reviewer's worktree, reruns every reported command, deduplicates verified findings, and lists a dispatch ledger.

**Refresh and validation.** The session-start hook reads the sheet when a thread starts (and after compaction on Claude Code and Kiro), so start a fresh T3 Code thread after editing the sheet. `doctor` validates sheet syntax; pass `--catalog <file>` or run `t3-sheet.mjs <sheet.md> <catalog.json>` to verify targets and options against your T3 provider catalog.

## Troubleshooting

**Exit codes and summary lines.** Separate incomplete T3 setup from installation errors:

- **Exit 0:** Every check passed. Warnings still exit 0, so review any `warn` lines printed by `doctor` or `status`.
- **Exit 1:** At least one check failed (`setup needed` or `incomplete`).
- **Exit 2:** Usage error or caught top-level error, such as a credentialed `--source` URL or an unrecognized non-file entry at `~/.local/share/t3-pstack/off`.
- **`T3 on` / `T3 off`:** Reflects `~/.local/share/t3-pstack/off`, not whether setup is complete.
- **`setup needed`:** An enabled provider instance with an available CLI lacks its T3 launch setting. Add the printed setting with Sensitive off for non-secret paths, run `update`, then run `doctor`.
- **`incomplete`:** A non-launch check failed, such as missing or changed plugin files, an untrusted Codex hook, unknown ownership, a standalone leak, or an invalid model sheet. Follow each `fix:` line from `doctor`.
- **`standalone clean` / `standalone unchecked`:** `standalone clean` covers checked locations only and can appear alongside `setup needed`. `standalone unchecked` means T3 settings could not be read, a provider home variable was hidden as Sensitive, a CLI was missing on `PATH`, or same-name skills need review.
- **`session hook on` / `session hook off` / `session hook unchecked`:** Shows the sheet's hook state. `skills available on request` appears when `T3 on` and `session hook: off`.
- **`host settings unverified`:** Appears when T3's `settings.json` was missing, unreadable, or listed zero supported provider instances.

**Common fixes:**

- **Shell environment leak (`CLAUDE_CODE_PLUGIN_DIRS` or `OPENCODE_CONFIG` includes the T3 plugin):** Remove the variable from your shell environment and keep it only in T3 Code's provider instance Environment.
- **Managed Codex (`is managed by T3 and ignores launch arguments`):** Switch the Codex instance in T3 Code to an existing Codex installation.
- **Codex hook untrusted or modified:** Run `npx -y github:chhoumann/t3-pstack update` so the installer re-verifies the plugin and trusts the hook.
- **OpenCode external `serverUrl` or existing overlay:** Leave `serverUrl` blank for a dedicated server, or review [OpenCode current setup](OPENCODE.md#current-setup).
- **Optional GitHub PR workflow tools:** PR workflows such as `babysit` (`watch-pr`) and `shipping` optionally use the GitHub CLI (`gh`) and [Bun](https://bun.sh/). Neither is required to install `t3-pstack` or run local reviews.

**Going back to 2.11.1.** Follow the rollback instructions in the [3.0.0 release notes](../CHANGES.md#300---load-pstack-only-on-t3-launches). Run `disable`, undo the T3 launch settings above, and run the pinned 2.11.1 install command listed there. Before rolling back, note these caveats:

- Rolling back restores global discovery outside T3 Code.
- Delete the empty off marker (`rm ~/.local/share/t3-pstack/off`, or `Remove-Item ~/.local/share/t3-pstack/off` in PowerShell). Otherwise a later `update` removes the global install and leaves `t3-pstack` off.
- Pin `#v2.11.1` on every installer command while staying on 2.11.1.
- Claude Code may still fetch the latest marketplace version and report a version mismatch.

When returning to 3.0.0, run `npx -y github:chhoumann/t3-pstack update` and repeat [Provider settings](#provider-settings).

<!-- README artwork
Edit docs/readme/hero.svg and docs/readme/review.svg directly. Outline t3-pstack in Inter Display Bold 700 at 70 px, tracking -1.5 px, x 36, baseline 99, fitted width 312.
Field #101827, boxes #19273B, frame and dots #425775, text #F5F8FF, arrows #C3CDDF, prefix and left #FFB36B, right #FF8FAF.
For docs/readme/install-status.png (3.0.0), run the README install command in a clean home with T3 Code and real CLIs. Configure Claude and Codex in T3, then run update, doctor and status. Use a $ prompt, 48 columns, DejaVu Sans Mono 16 px at 2x, 22 px rows, 16 px padding and gaps. Crop whole unedited rows, retain warnings and verify exits. Export opaque RGB without metadata.
Refresh for release, output, setup or default changes. Recheck both backgrounds at 768, 309 and 239 px.
-->
