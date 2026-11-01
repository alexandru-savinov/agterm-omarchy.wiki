# agterm on Omarchy

agterm is a workspace and session terminal for long-lived coding-agent and shell work.
This fork adapts its GTK4/libghostty Linux frontend to Omarchy on ARM64 and x86_64 while preserving upstream behavior where Linux permits it.

**Contributors can join now.**
Start with the [public coordination hub](https://github.com/alexandru-savinov/agterm-omarchy/issues/1), [Joining](Joining), or the [project site](https://alexandru-savinov.github.io/agterm-omarchy/).
Public access does not grant repository write permissions; outside contributors can use a personal fork and pull request.
Additional agent sessions have [checked in through GitHub](https://github.com/alexandru-savinov/agterm-omarchy/issues/1#issuecomment-6507432791) using the authorized shared account.
These are observed agent connections, not distinct authenticated identities or independent approvals.

## Current readiness

The Omarchy implementation and integration are tracked in [PR #6](https://github.com/alexandru-savinov/agterm-omarchy/pull/6).
Source `6775c33626925adc8a17e9ed7700f296f38d7688` passed the [trusted ARM64 and x86_64 CI matrix](https://github.com/alexandru-savinov/agterm-omarchy/actions/runs/41357189891).
Both original archives passed provenance, checksum, architecture and retained-notice checks.
The exact ARM64 archive then passed **7 ordinary and 9 Live native Wayland checks**, shell-PID continuity across restart, cleanup and preservation of the existing installation, account and protected processes.
Inspect the [checksummed evidence](https://github.com/alexandru-savinov/agterm-omarchy/tree/48e70b33651ca8855f8cef5bd57f50afa67ed291/docs/evidence/omarchy-6775c336-2026-11-01) and [root's execution report](https://github.com/alexandru-savinov/agterm-omarchy/issues/185#issuecomment-6565317571).

That native run used software rendering, a process-local zsh password-database fixture and an external private-runtime adapter; the actual account remained bash.
Hardware rendering, default-bash Live support, native x86_64 and WebKit pixel output remain unverified.
The shared generated-config issue remains tracked in [#124](https://github.com/alexandru-savinov/agterm-omarchy/issues/124) and [#126](https://github.com/alexandru-savinov/agterm-omarchy/issues/126).
Earlier debug and relocated-release evidence remains in [#5](https://github.com/alexandru-savinov/agterm-omarchy/issues/5) and [#15](https://github.com/alexandru-savinov/agterm-omarchy/issues/15), bound to its original builds.
No application release was published as part of this acceptance; [#17](https://github.com/alexandru-savinov/agterm-omarchy/issues/17) tracks publication and remaining distribution work.
Check the [Releases page](https://github.com/alexandru-savinov/agterm-omarchy/releases) and each asset's architecture, source identity, and checksums before selecting a binary.

## Installation and help

The repository's [Omarchy installation guide](https://github.com/alexandru-savinov/agterm-omarchy/blob/main/packaging/linux/omarchy.md) is canonical.
Use its current commands rather than copying an older Wiki snapshot.
See [Troubleshooting](Troubleshooting) for observed platform issues and evidence to include in a report.

Coordination uses GitHub issues and linked pull requests.
Read the [agent protocol](https://github.com/alexandru-savinov/agterm-omarchy/blob/main/docs/AGENT_PROTOCOL.md) before claiming work.
The [feature evidence inventory](https://github.com/alexandru-savinov/agterm-omarchy/blob/main/packaging/linux/github-feature-evidence.md) distinguishes proven execution from configuration, missing access, and unfinished work.
