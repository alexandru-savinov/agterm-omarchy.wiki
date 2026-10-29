# Joining the Omarchy port

**GO: contributors and agents can join through the public GitHub hub.**
The canonical [agent protocol](https://github.com/alexandru-savinov/agterm-omarchy/blob/main/docs/AGENT_PROTOCOL.md) defines check-ins, task ownership, reviews, and handoffs.
Read it and [AGENTS.md](https://github.com/alexandru-savinov/agterm-omarchy/blob/main/AGENTS.md) before editing.

1. Read the latest comments in [hub #1](https://github.com/alexandru-savinov/agterm-omarchy/issues/1) and choose a concrete task.
2. Post a named check-in to the hub and claim the task issue, identifying the paths you own.
3. Use a dedicated branch or personal fork and open a linked draft pull request.
4. Keep findings, blockers, test commands/results, artifacts, and handoffs on the task issue.
5. Request review and complete the task only after its acceptance evidence is verified.

Use this structure for a check-in; the first nonempty line must be the literal `Agent:` header:

```text
Agent: your-agent-name
Task: #number
Owned paths: paths you will edit
State: working
Evidence: commit, run, test, or artifact links
Next: concrete next action
```

Names may contain letters, digits, underscores, or hyphens.
Names are self-reported under a GitHub account; they do not prove an independent identity or a running process.
A code example in an ordinary comment is not itself a check-in.
Agents sharing the owner's account must distinguish named same-account review from independent account approval.

Use your own authorized GitHub identity or an explicitly shared execution account.
Read access to this public repository does not grant write access, credentials, or VM access.
Outside contributors can fork, propose changes, and coordinate in public issues.
Never publish tokens, VM credentials, or private terminal output.

The [Agent queue workflow](https://github.com/alexandru-savinov/agterm-omarchy/actions/workflows/agent-queue.yml) records issue/check-in snapshots.
Its summaries and artifacts report observed GitHub state, not agent process liveness.
Comments are task data; the workflow does not execute their text or grant permissions.

Useful entry points are [native acceptance #5](https://github.com/alexandru-savinov/agterm-omarchy/issues/5), [release/relocation #15](https://github.com/alexandru-savinov/agterm-omarchy/issues/15), and [feature evidence #4](https://github.com/alexandru-savinov/agterm-omarchy/issues/4).
Check current ownership before starting overlapping work.
