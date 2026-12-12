<h1 align="center"><img src="docs/readme/hero.svg" width="768" alt="t3-pstack"></h1>

Choose which providers and models build and review a change in one T3 Code thread.

With the documented setup, `t3-pstack` loads only when [T3 Code](https://github.com/pingdotgg/t3code) launches the agent, leaving plain terminal sessions untouched.

[Install](#install-update-and-check) · [Choose models](#choose-models) · [Orca](https://github.com/chhoumann/orca-pstack)

## Try a review

After setup, open a branch with changes and paste this into a new T3 Code thread:

```text
Use poteto-mode to run
interrogate on my diff.
Report only. No fixes.
```

Each reviewer tries to break your change and backs up its findings with a command. The parent thread reruns those commands, merges duplicates, and reports only what reproduces, including "no verified findings" when nothing breaks. "No fixes" is an instruction to the reviewers, not a technical read-only guarantee.

## Install, update, and check

You need [T3 Code](https://github.com/pingdotgg/t3code), the agent CLIs you use on `PATH`, Git, `npm`/`npx`, and Node 20 or later.

Upgrading from 2.x removes standalone discovery immediately, before you finish T3 setup; read the [upgrade guide](docs/SETUP.md#upgrading) first.

Run `install` from your home folder on the agent machine so project npm settings cannot affect it. Without a tag, `npx` runs `main`, writes private plugin files, and prints the T3 Code settings:

```shell
npx -y github:chhoumann/t3-pstack install
```

### Set up T3 Code

The installer never edits T3 Code settings. If an enabled provider has its CLI on `PATH` without a launch setting, `install` prints `setup needed` and exits 1.

Open **Settings > Providers** in T3 Code and copy the printed settings (with exact absolute paths) into each instance you use, including built-in defaults and project-enabled ones:

- **Claude Code:** Append the printed `CLAUDE_CODE_PLUGIN_DIRS` path in Environment.
- **Codex:** Use an existing installation, since managed Codex ignores launch arguments, and append the printed `-c` enable flag to Launch arguments or a nonempty `T3CODE_CODEX_LAUNCH_ARGS`.
- **Antigravity:** Nothing to configure on Antigravity 1.5+, because T3 already gives each instance a private profile.
- **OpenCode 1 or 2:** Leave `serverUrl` blank and set the printed `OPENCODE_CONFIG` path in Environment.
- **Kiro:** Set the printed private `KIRO_HOME` for each instance in Environment. You may need to sign in again, and the hook requires `sh`.

Turn Sensitive off only for these non-secret paths, and keep credentials sensitive. If a path is already saved as Sensitive, re-enter it first to unlock the toggle. Keep these variables in T3 Code only, never your shell or project; [Provider settings](docs/SETUP.md#provider-settings) has exact syntax, separators, and OpenCode overlays.

After saving, run `update` so Kiro populates its private home and the installer picks up your settings:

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

`doctor` lists every checked home, setting, and warning; `status` prints one summary line when clean and full details otherwise. `standalone clean` covers only the homes inspected on that run and can appear alongside `setup needed`.

Restart provider servers and open a fresh T3 Code thread.

<details>
<summary>See install and status output</summary>

Terminal excerpts from t3-pstack 3.0.0 before and after provider setup and `update`.

<p align="center">
  <a href="docs/readme/install-status.png"><img src="docs/readme/install-status.png" width="512" alt="T3 install reports setup needed and two failed checks. After provider setup and update, status shows standalone clean, session hook on and two warnings."></a>
</p>

Before setup, `install` exited 1 with `2 checks failed, 2 warnings.` and `T3 on | setup needed | standalone clean | session hook on`.

After adding Claude's plugin path and Codex's launch arguments in T3 Code, `update`, `doctor`, and `status` each exited 0 with `Every check passes, 2 warnings.` and `T3 on | standalone clean | session hook on`.

The two warnings were an unconfigured, disabled OpenCode instance and a missing model sheet (without one, each skill uses its defaults). During `install`, npm also warned that it used `.gitignore` to choose packaged files.

</details>

## Choose models

Run setup in a T3 Code thread to read T3's provider capabilities and assign a model to each role:

- **Claude Code, Antigravity:** `/t3-pstack:setup-pstack`
- **Codex:** `$t3-pstack:setup-pstack`
- **OpenCode:** `setup-pstack`
- **Kiro:** `/setup-pstack`

Setup writes one model sheet per machine at `~/.config/t3-pstack/models.md` (or `$XDG_CONFIG_HOME/t3-pstack/models.md`), assigning models to jobs. Any omitted role uses its skill's default.

Below, choosing Opus and Gemini for `interrogate reviewers` from the three-entry default panel gives each reviewer its own `delegate_task` child while the parent thread reruns their commands. Because instance IDs depend on your T3 setup, check [the model sheet](docs/SETUP.md#model-sheet) for the example line, all nine roles, and the grammar.

<p align="center">
  <img src="docs/readme/review.svg" width="480" alt="The interrogate reviewers role selects Opus and Gemini. The thread calls delegate_task for each reviewer and reruns their commands.">
</p>

Start a fresh T3 Code thread after editing the sheet, then try the [review prompt](#try-a-review). You can also use [`arena`](plugins/pstack/skills/arena/SKILL.md) to compare solutions or [`swarm`](plugins/pstack/skills/swarm/SKILL.md) to split independent work.

## Turn pstack off or on

`disable` writes `~/.local/share/t3-pstack/off` and removes active discovery where ownership permits:

```shell
npx -y github:chhoumann/t3-pstack disable
```

`enable` clears that marker and reinstalls, which can require network access:

```shell
npx -y github:chhoumann/t3-pstack enable
```

Keep your T3 Code settings through switches, restart provider servers, and open fresh threads. Existing histories stay intact.

To stop automatic routing while keeping skills callable, add `session hook: off` on its own line in your model sheet. Check state with [`status`](#check-the-install), or see [Troubleshooting](docs/SETUP.md#troubleshooting) for recovery.

## Updates

Run the [`update` command](#set-up-t3-code) after each release to refresh private copies and re-trust the Codex hook, or whenever you add a provider CLI. If `t3-pstack` is disabled, `update` leaves it off.

To inspect a specific release instead of `main`, pin its tag:

```shell
npx -y github:chhoumann/t3-pstack#v3.0.0 doctor
```

See [CHANGES.md](CHANGES.md) and [Releases](https://github.com/chhoumann/t3-pstack/releases) for release notes, [Custom locations](docs/SETUP.md#custom-locations) for flags and forks, and [Troubleshooting](docs/SETUP.md#troubleshooting) for rollback and recovery.

## Coexistence

You can run `t3-pstack` alongside [orca-pstack](https://github.com/chhoumann/orca-pstack) ([1.0.0 or later](https://github.com/chhoumann/orca-pstack/releases/tag/v1.0.0)) for [Orca](https://github.com/stablyai/orca). Each port keeps its own paths, model sheet, and switch; older installations need separate migration.

## Data handling

`t3-pstack` runs no server and sends no telemetry. Anything your agents read, including transcripts, can go to your chosen model providers. Bundled scripts run locally with your permissions, and GitHub workflows use your `gh` login. See [SECURITY.md](SECURITY.md) for private security reports and [CONTRIBUTING.md](CONTRIBUTING.md) for bugs.

## Contributing and license

The plugin carries 68 skill directories, 24 of them `principle-*` leaves, and 4 agents. Those bundled agent definitions are distinct from the skills, role defaults, and provider CLIs in T3 Code. This port is synced against upstream `aa9d1df`. Contributions, bug reports, and documentation fixes are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md).

`t3-pstack` is [MIT-licensed](LICENSE), with T3 modifications and additions © 2026 Christian Bager Bach Houmann. It builds on:

- Lauren Tan's (poteto's) [pstack](https://github.com/cursor/plugins/tree/main/pstack) in `cursor/plugins`, MIT, © 2026 Lauren Tan.
- [pstack-claude](https://github.com/michael-denyer/pstack-claude), MIT, © 2026 Michael Denyer.
- Skills imported from [cursor-team-kit](https://github.com/cursor/plugins/tree/main/cursor-team-kit), MIT, © 2026 Cursor ([LICENSE-cursor-team-kit](LICENSE-cursor-team-kit)).
- Skills and review agents imported from [thermos](https://github.com/cursor/plugins/tree/main/thermos), MIT, © 2026 Cursor ([LICENSE-thermos](LICENSE-thermos)).

See [NOTICE.md](NOTICE.md) for upstream commits, tooling history, and license details.
