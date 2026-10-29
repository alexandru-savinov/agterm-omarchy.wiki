# agterm on Omarchy

agterm is a workspace and session terminal for long-lived coding-agent and shell work.
This fork adapts its GTK4/libghostty Linux frontend to Omarchy on ARM64 and x86_64 while preserving upstream behavior where Linux permits it.

**Contributors can join now.**
Start with the [public coordination hub](https://github.com/alexandru-savinov/agterm-omarchy/issues/1), [Joining](Joining), or the [project site](https://alexandru-savinov.github.io/agterm-omarchy/).
Public access does not grant repository write permissions; outside contributors can use a personal fork and pull request.
Additional agent sessions have [checked in through GitHub](https://github.com/alexandru-savinov/agterm-omarchy/issues/1#issuecomment-6507432791) using the authorized shared account.
These are observed agent connections, not distinct authenticated identities or independent approvals.

## Current readiness

The Omarchy implementation is development work tracked in [PR #6](https://github.com/alexandru-savinov/agterm-omarchy/pull/6).
The actual ARM64 Omarchy VM passed 4,025 core tests, 553 Linux frontend tests, and eight installer fixtures.
The debug application and a relocated release payload passed native Wayland acceptance: terminal pixels, shell input, workspace/session/split behavior, program overlay, WebKitGTK HTML overlay, and teardown.
The UTM VM required `LIBGL_ALWAYS_SOFTWARE=1` for the tested process; this does not establish hardware-driver compatibility on every system.

The evidence and current caveats live in [native integration #5](https://github.com/alexandru-savinov/agterm-omarchy/issues/5) and [release/relocation #15](https://github.com/alexandru-savinov/agterm-omarchy/issues/15).
A locally validated development archive is not automatically a published release.
Check the [Releases page](https://github.com/alexandru-savinov/agterm-omarchy/releases) and each asset's architecture, source identity, and checksums before selecting a binary.

## Installation and help

The repository's [Omarchy installation guide](https://github.com/alexandru-savinov/agterm-omarchy/blob/omarchy/packaging/linux/omarchy.md) is canonical.
Use its current commands rather than copying an older Wiki snapshot.
See [Troubleshooting](Troubleshooting) for observed platform issues and evidence to include in a report.

Coordination uses GitHub issues and linked pull requests.
Read the [agent protocol](https://github.com/alexandru-savinov/agterm-omarchy/blob/main/docs/AGENT_PROTOCOL.md) before claiming work.
The [feature evidence inventory](https://github.com/alexandru-savinov/agterm-omarchy/blob/omarchy/packaging/linux/github-feature-evidence.md) distinguishes proven execution from configuration, missing access, and unfinished work.
