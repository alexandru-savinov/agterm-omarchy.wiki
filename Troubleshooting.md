# Troubleshooting

Use the current [Omarchy guide](https://github.com/alexandru-savinov/agterm-omarchy/blob/main/packaging/linux/omarchy.md) for installation and test commands.
These notes describe observed results from the ARM64 UTM guest; they do not replace the guide or promise identical behavior on every desktop.

## No EGL configuration available

The UTM guest could not create the GTK terminal GL surface with its inherited hardware-rendering setting.
The accepted ARM64 candidate passed using Mesa software rendering for the launched process:

```sh
LIBGL_ALWAYS_SOFTWARE=1 "$HOME/.local/bin/agterm-linux"
```

To retain the selection for command-line and desktop-menu launches, run from the provisioned source checkout:

```sh
mise exec swift@6.3.2 -- scripts/install-linux.sh --software-rendering
```

This reinstalls the Release payload and saves the app wrapper's renderer selection; add `--no-build` to use an existing Release build.
Reinstalling without a renderer flag preserves the stored selection.
Use `--default-rendering` to return to the inherited renderer environment.
These options do not change compositor or global graphics settings; child processes can inherit the app's software-rendering environment.
See [the exact candidate evidence](https://github.com/alexandru-savinov/agterm-omarchy/issues/185#issuecomment-6565317571), with [earlier debug](https://github.com/alexandru-savinov/agterm-omarchy/issues/5#issuecomment-6507246697) and [relocation](https://github.com/alexandru-savinov/agterm-omarchy/issues/15#issuecomment-6507327094) reports retained as history.

## Build, architecture, or shared-library failures

Use an archive matching the host architecture: ARM64/aarch64 and x86_64 binaries are different.
Use the repository setup helpers so Swift 6.3.2, Zig 0.16.0, the legacy libxml2 ABI, and the scoped ncurses compatibility path agree.
For direct Swift tests, source `linux/swift-env.sh` as described in the installation guide.
Do not replace system libraries or change global shell startup files to imitate a missing build environment.

Omarchy commonly places `/tmp` in RAM.
The setup helpers use disk-backed `/var/tmp` for large build/cache work unless `TMPDIR` explicitly overrides it.
Use the documented helpers; they expose no build-parallelism option.
The [native packaging report](https://github.com/alexandru-savinov/agterm-omarchy/issues/15#issuecomment-6507348032) records the verified toolchain, tests, relocation checks, and archive identity.

## Hyprland shortcuts and smoke tests

Recent Hyprland releases use Lua configuration and dispatch expressions.
The canonical guide provides separate examples for Lua and legacy configuration; choose one matching the running compositor.
The native smoke runner supports the observed Lua dispatch behavior and waits for the terminal surface to become ready before input assertions.
Run the smoke test from the actual Wayland desktop session so its Wayland and Hyprland environment is available.

Development tests need isolated application state and a dedicated control socket, plus a dedicated test desktop or a reviewed operator that isolates the frontend's generated runtime files.
`AGTERM_STATE_DIR` alone does not isolate the shared Ghostty paths described in [#124](https://github.com/alexandru-savinov/agterm-omarchy/issues/124) and [#126](https://github.com/alexandru-savinov/agterm-omarchy/issues/126).
The raw native harness retains the desktop's runtime directory and session bus; changing `XDG_RUNTIME_DIR` alone can also break Wayland access.
The recorded acceptance used a private frontend runtime with an explicit Wayland socket route, without changing application code.
The harness focuses windows and sends input, so the dedicated test desktop must be available for that purpose.
Pass the target socket explicitly using `agtermctl SUBCOMMAND --socket PATH` in the position required by that subcommand.
The CLI does not automatically consume `AGTERM_SOCKET`.
Do not test against an unrelated running session.

## Live mode and the login shell

Live mode retains upstream's requirement for zsh as the account's login shell, as reported by the password database.
Installing zsh or setting `SHELL` alone does not satisfy that requirement, and the installer does not change the account's shell.
On a bash account, ordinary shells and command restore remain available; Live mode reports its prerequisite and falls back to fresh shells.
The accepted native test used a process-local zsh fixture while preserving the actual bash account.
Use the guide's Live commands only with the documented shell and test-environment prerequisites.

## Reporting a reproducible failure

Find or open a task in the [issue tracker](https://github.com/alexandru-savinov/agterm-omarchy/issues).
Include architecture, source commit or release version, compositor/GTK versions, the exact command, observed result, and a concise sanitized log.
For rendering problems, include whether the process-local software-rendering override changed the outcome and the isolated smoke result.
Link the relevant build or test artifact when it is public.
Remove credentials, private host information, unrelated terminal contents, and private paths before sharing.
The [coordination hub](https://github.com/alexandru-savinov/agterm-omarchy/issues/1) identifies current work; [#185](https://github.com/alexandru-savinov/agterm-omarchy/issues/185) records the combined candidate's native acceptance and [#17](https://github.com/alexandru-savinov/agterm-omarchy/issues/17) tracks publication.
