# Troubleshooting

Use the current [Omarchy guide](https://github.com/alexandru-savinov/agterm-omarchy/blob/omarchy/packaging/linux/omarchy.md) for installation and test commands.
These notes describe observed results from the ARM64 UTM guest; they do not replace the guide or promise identical behavior on every desktop.

## No EGL configuration available

The UTM guest could not create the GTK terminal GL surface with its inherited hardware-rendering setting.
Both debug and relocated release acceptance passed using Mesa software rendering for the launched process:

```sh
LIBGL_ALWAYS_SOFTWARE=1 ~/.local/bin/agterm-linux
```

This is a per-process workaround, not a required global desktop setting.
See [debug evidence](https://github.com/alexandru-savinov/agterm-omarchy/issues/5#issuecomment-6507246697) and [relocated release evidence](https://github.com/alexandru-savinov/agterm-omarchy/issues/15#issuecomment-6507327094).
The tested desktop used Hyprland 0.56.1, GTK 4.22.4, and GLib 2.88.3.

## Build, architecture, or shared-library failures

Use an archive matching the host architecture: ARM64/aarch64 and x86_64 binaries are different.
Use the repository setup helpers so Swift 6.3.2, Zig 0.16.0, the legacy libxml2 ABI, and the scoped ncurses compatibility path agree.
For direct Swift tests, source `linux/swift-env.sh` as described in the installation guide.
Do not replace system libraries or change global shell startup files to imitate a missing build environment.

Omarchy commonly places `/tmp` in RAM.
The setup helpers use disk-backed `/var/tmp` for large build/cache work unless `TMPDIR` explicitly overrides it.
On a constrained VM, use the documented helpers and bounded build parallelism.
The [native packaging report](https://github.com/alexandru-savinov/agterm-omarchy/issues/15#issuecomment-6507348032) records the verified toolchain, tests, relocation checks, and archive identity.

## Hyprland shortcuts and smoke tests

Recent Hyprland releases use Lua configuration and dispatch expressions.
The canonical guide provides separate examples for Lua and legacy configuration; choose one matching the running compositor.
The native smoke runner supports the observed Lua dispatch behavior and waits for the terminal surface to become ready before input assertions.
Run the smoke test from the actual Wayland desktop session so its Wayland and Hyprland environment is available.

Development tests must use isolated application state and a dedicated control socket.
Pass the target socket explicitly using `agtermctl SUBCOMMAND --socket PATH` in the position required by that subcommand.
The CLI does not automatically consume `AGTERM_SOCKET`.
Do not test against an unrelated running session.

## Reporting a reproducible failure

Find or open a task in the [issue tracker](https://github.com/alexandru-savinov/agterm-omarchy/issues).
Include architecture, source commit or release version, compositor/GTK versions, the exact command, observed result, and a concise sanitized log.
For rendering problems, include whether the process-local software-rendering override changed the outcome and the isolated smoke result.
Link the relevant build or test artifact when it is public.
Remove credentials, private host information, unrelated terminal contents, and private paths before sharing.
Use [#5](https://github.com/alexandru-savinov/agterm-omarchy/issues/5) for native acceptance coordination and [#15](https://github.com/alexandru-savinov/agterm-omarchy/issues/15) for current release/relocation evidence.
