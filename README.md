<h1 align="center"><img src="docs/readme/hero.svg" width="768" alt="t3-pstack"></h1>

Choose which providers and models build and review a change in one T3 Code thread.

With the documented setup, `t3-pstack` loads only when [T3 Code](https://github.com/pingdotgg/t3code) launches the agent. Plain terminal launches stay separate, so your direct CLI sessions remain untouched.

[Install](#install-update-and-check) · [Choose models](#choose-models) · [Orca](https://github.com/chhoumann/orca-pstack)

## Try a review

After setup, open a branch with a diff and paste this into a new T3 Code thread:

```text
Use poteto-mode to run
interrogate on my diff.
Report only. No fixes.
```

Reviewers run checks against your change. Your thread reruns their commands, combines duplicates, and reports reproducible findings. "No verified findings" is a valid result. The request asks reviewers to leave fixes to you, without a technical read-only guarantee.

## Install, update, and check

You need [T3 Code](https://github.com/pingdotgg/t3code), the agent CLIs you plan to use on `PATH`, Git, `npm`/`npx`, and Node 20 or later.

**Upgrading from 2.x?** Running the installer removes standalone discovery immediately, before you finish T3 Code setup. Check the [upgrade guide](docs/SETUP.md#upgrading) first.

Run `install` from your home folder on the machine that runs your agents so project npm settings do not affect the fetch. Unpinned `npx` fetches the latest commit on `main`. The installer writes private plugin files and prints the settings to add in T3 Code:

```shell
npx -y github:chhoumann/t3-pstack install
```

### Set up T3 Code

The installer never edits T3 Code settings. Missing a launch setting for an enabled provider instance with an available CLI reports `setup needed` and exits 1.

Open **Settings > Providers** in T3 Code and copy the printed absolute paths into every provider instance you use, including built-in defaults and project-enabled instances:

- **Claude Code:** Append the printed `CLAUDE_CODE_PLUGIN_DIRS` path in Environment.
- **Codex:** Use an existing installation (managed Codex ignores launch arguments) and append the printed `-c` enable flag to Launch arguments, or to a nonempty `T3CODE_CODEX_LAUNCH_ARGS`.
- **Antigravity:** No setting needed on Antigravity 1.5+; T3 already uses a private profile.
- **OpenCode 1 or 2:** Leave `serverUrl` blank and set the printed private `OPENCODE_CONFIG` in Environment.
- **Kiro:** Set the exact printed private `KIRO_HOME` per instance in Environment. A separate login may be needed, and the hook needs `sh`.

Turn Sensitive off only for non-secret paths. For a path already saved as Sensitive, re-enter it first so the Sensitive toggle is available. Keep credentials sensitive. Keep these variables in T3 Code only. See [Provider settings](docs/SETUP.md#provider-settings) for exact syntax and OpenCode overlays.

Run `update` after setup so Kiro installs into its private home:

```shell
npx -y github:chhoumann/t3-pstack update
```

### Check the install

Run `doctor` and `status` from your home folder, outside any provider environment. Both inspect your setup without requesting installer changes:

```shell
npx -y github:chhoumann/t3-pstack doctor
```

```shell
npx -y github:chhoumann/t3-pstack status
```

`doctor` lists every checked home, setting, and warning. `status` prints one summary line when clean, or full details when warnings or failures remain. A `standalone clean` result covers checked locations only and can appear alongside `setup needed`.

Restart your provider servers and open a fresh T3 Code thread.

<details>
<summary>See install and status output</summary>

Terminal excerpts from t3-pstack 3.0.0 before and after provider setup and `update`.

<p align="center">
  <a href="docs/readme/install-status.png"><img src="docs/readme/install-status.png" width="512" alt="T3 install reports setup needed. After provider setup and update, status shows T3 on, standalone clean and session hook on, with two warnings."></a>
</p>

Install exited 1 with `2 checks failed, 2 warnings.` and
`T3 on | setup needed | standalone clean | session hook on`.

After adding Claude's plugin path and Codex's launch arguments in T3 Code,
`update`, `doctor` and `status` each exited 0 with
`Every check passes, 2 warnings.` and
`T3 on | standalone clean | session hook on`.

The warnings covered an unconfigured, disabled OpenCode instance and a
missing model sheet. Without a sheet, each skill uses its defaults. npm also warned
that it used `.gitignore` to decide which files to package.

</details>

## Choose models

Run setup in a T3 Code thread to check T3's provider capabilities and assign models to jobs (roles):

- **Claude Code, Antigravity:** `/t3-pstack:setup-pstack`
- **Codex:** `$t3-pstack:setup-pstack`
- **OpenCode:** `setup-pstack`
- **Kiro:** `/setup-pstack`

Setup writes your per-machine model sheet at `~/.config/t3-pstack/models.md` (`$XDG_CONFIG_HOME/t3-pstack/models.md` when set). Any role without a line uses its skill's default.

For example, assigning Opus and Gemini to `interrogate reviewers` from the three-entry default panel gives each reviewer a separate child task through `delegate_task`, and the parent thread reruns each reported command itself. Instance IDs depend on your T3 configuration. See [the model sheet](docs/SETUP.md#model-sheet) for the example line, all nine roles, and syntax rules.

<p align="center">
  <img src="docs/readme/review.svg" width="480" alt="The interrogate reviewers role selects Opus and Gemini. The thread calls delegate_task for each reviewer and reruns their commands.">
</p>

Start a fresh T3 Code thread after editing the sheet, then try the [review prompt](#try-a-review). You can also use [`arena`](plugins/pstack/skills/arena/SKILL.md) to compare solutions or [`swarm`](plugins/pstack/skills/swarm/SKILL.md) to split independent work.

## Turn pstack off or on

Turn `t3-pstack` off:

```shell
npx -y github:chhoumann/t3-pstack disable
```

Turn it back on and reinstall:

```shell
npx -y github:chhoumann/t3-pstack enable
```

`disable` writes `~/.local/share/t3-pstack/off` and removes active discovery where ownership permits. `enable` clears that marker and reinstalls, which can need network access. Keep your T3 Code settings, restart provider servers, and open fresh threads; existing histories stay.

To stop automatic routing while keeping skills callable, put `session hook: off` on its own line in your model sheet. Check state with [`status`](#check-the-install), or see [Troubleshooting](docs/SETUP.md#troubleshooting) for recovery.

## Updates

Run the [`update` command](#set-up-t3-code) after each release so private copies refresh and Codex trusts the updated hook, or after adding a provider CLI. Updates preserve an off marker.

To inspect a specific release instead of `main`, pin its tag:

```shell
npx -y github:chhoumann/t3-pstack#v3.0.0 doctor
```

See [CHANGES.md](CHANGES.md) and [Releases](https://github.com/chhoumann/t3-pstack/releases) for release notes, [Custom locations](docs/SETUP.md#custom-locations) for flags and forks, and [Troubleshooting](docs/SETUP.md#troubleshooting) for rollback and recovery.

## Coexistence

`t3-pstack` coexists with [orca-pstack](https://github.com/chhoumann/orca-pstack) ([1.0.0 or later](https://github.com/chhoumann/orca-pstack/releases/tag/v1.0.0)) for [Orca](https://github.com/stablyai/orca) when both are scoped. Each app keeps its own paths, model sheet, and switch. Older installations need separate migration.

## Data handling

`t3-pstack` adds no server or telemetry. Content your agents read, including transcripts, can go to your selected model providers. Local scripts run with your local access, and GitHub workflows use your GitHub CLI login. Report vulnerabilities privately per [SECURITY.md](SECURITY.md) and bugs per [CONTRIBUTING.md](CONTRIBUTING.md).

## Contributing and license

The plugin carries 68 skill directories, 24 of them `principle-*` leaves, and 4 agents. Those bundled agent definitions are separate from the skills, role defaults, and available provider CLIs you configure in T3 Code. This port is synced against upstream `aa9d1df`. Bug reports, documentation fixes, and T3 improvements are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md).

`t3-pstack` is [MIT-licensed](LICENSE), with T3 modifications and additions © 2026 Christian Bager Bach Houmann. It builds on:

- Lauren Tan's (poteto's) [pstack](https://github.com/cursor/plugins/tree/main/pstack) in `cursor/plugins`, MIT, © 2026 Lauren Tan.
- [pstack-claude](https://github.com/michael-denyer/pstack-claude), MIT, © 2026 Michael Denyer.
- Skills imported from [cursor-team-kit](https://github.com/cursor/plugins/tree/main/cursor-team-kit), MIT, © 2026 Cursor ([LICENSE-cursor-team-kit](LICENSE-cursor-team-kit)).
- Skills and review agents imported from [thermos](https://github.com/cursor/plugins/tree/main/thermos), MIT, © 2026 Cursor ([LICENSE-thermos](LICENSE-thermos)).

See [NOTICE.md](NOTICE.md) for upstream component commits, tooling genealogy, and license provenance.
