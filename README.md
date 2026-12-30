# Kino · Public beta

**Run coding agents in parallel and review their work on one board.**

Open a Git repository in Kino, describe what you want to build, and split the
work into tasks. Each task gets its own Git worktree. You can inspect a diff,
answer a question, or ask for a second review while the other agents keep working.

[Download the beta](#download) · [Try your first task](#try-your-first-task) · [All releases](https://github.com/LiansTech/kino-releases/releases) · [Give feedback](https://github.com/LiansTech/kino-releases/issues/new/choose)

![Kino board showing three agents at work, a task waiting for approval and a finished change ready for review](assets/releases/board.png)

## Download

**[Kino 1.4.0-beta.8](https://github.com/LiansTech/kino-releases/releases/tag/v1.4.0-beta.8)** is free to download and use. Your coding agent's usual usage limits and charges apply.

| Platform | Download |
| --- | --- |
| macOS · Apple silicon | [Download DMG](https://github.com/LiansTech/kino-releases/releases/download/v1.4.0-beta.8/kino-1.4.0-beta.8-mac-arm64.dmg) |
| macOS · Intel | [Download DMG](https://github.com/LiansTech/kino-releases/releases/download/v1.4.0-beta.8/kino-1.4.0-beta.8-mac-x64.dmg) |
| Windows · x64 | [Download installer](https://github.com/LiansTech/kino-releases/releases/download/v1.4.0-beta.8/kino-1.4.0-beta.8-win-x64.exe) |
| Linux · x64 | [Download AppImage](https://github.com/LiansTech/kino-releases/releases/download/v1.4.0-beta.8/kino-1.4.0-beta.8-linux-x64.AppImage) or [tar.xz archive](https://github.com/LiansTech/kino-releases/releases/download/v1.4.0-beta.8/kino-1.4.0-beta.8-linux-x64.tar.xz) |

The macOS and Windows builds are unsigned. Your operating system may warn you
or block installation. Only install a build if you trust its source.

- **macOS** — Open the DMG and drag Kino to Applications. Check **Apple menu → About This Mac** if you're unsure which build to use. If Kino is blocked, see [Apple's guidance](https://support.apple.com/en-us/102445).
- **Windows** — Open the downloaded `.exe` and follow the installer.
- **Linux** — Mark the AppImage as executable and open it, or extract the archive and run `./kino` from the extracted folder.

## Try your first task

You'll need Git and a coding agent you can run from your terminal.
Sign in to **Claude Code** (`claude`), **Codex** (`codex`), or another supported
agent before you open Kino. You can use a local board without a GitHub account.

<details>
<summary>Other supported agents</summary>

Kino also works with Gemini CLI, Cursor CLI, GitHub Copilot CLI, Amp, OpenCode,
Droid, CCR, Qwen Code and agents that support the Agent Client Protocol (ACP).
If Kino can't find your agent, check that its command is on your `PATH`.

</details>

1. Open a small, trusted Git repository with at least one commit. Kino stores the local board, settings and worktrees in `.kino/`. Keep that folder out of Git.
2. Choose **New task**. For a project with a test suite, try this prompt.

   > Find the command that runs the tests. Run it and add a short “Running tests” section to the README. Change only the README. If the tests fail, report the failure and leave the code alone.

3. Pick your agent and choose **Create & dispatch**. Open the card to follow the commands, see the results and answer questions.
4. Check the diff against the command the agent ran. Choose **Run reviewer** for a second opinion. If the reviewer finds a problem, use **Fix with agent** to address it.
5. For a local task, choose **Ship…**, check the target branch and select **Merge** when ready. With GitHub connected, you can choose **Open PR** to share the change for review.

<details>
<summary>See setup, a task and a live run</summary>

![Kino setup checklist showing where to connect an agent](assets/releases/setup-checklist.png)

![Task with reproduction steps and a verification checklist](assets/releases/task-spec.png)

![Run thread showing the agent's commands, elapsed time and usage](assets/releases/run-thread.png)

</details>

## Run a sprint in parallel

Use **Plan sprint** to describe a larger change. The planner proposes tasks
and their dependencies. Check the order graph before starting. For example,
one agent can update the help page while another builds a new API endpoint.
A third task that tests the endpoint can wait until the API is ready.

![Order graph showing which tasks can start together and which depend on earlier changes](assets/releases/order-graph.png)

Start **Autopilot** to pick up ready tasks as agents become available.
Set the parallel task limit, the number of review and fix rounds, and how
changes land. Choose **Open PRs** if you want to review each pull request
yourself. **Merge when checks are green** lets Kino merge automatically.

<details>
<summary>See Autopilot, review and shipping</summary>

![Autopilot settings for parallel tasks, fix rounds and pull requests](assets/releases/autopilot-launch.png)

![Autopilot running several tasks while another is in review](assets/releases/autopilot-board.png)

![A completed run with options to ship or request a review](assets/releases/card-review-gate.png)

![Board showing pull requests on completed tasks](assets/releases/board-shipping.png)

</details>

## What's coming next

The features below are in development. The downloads and screenshots above
show **1.4.0-beta.8**.

- **Goals** let you start with an outcome, edit the proposed tasks and see which ones can run together.
- **Flows** let you choose what happens to each task. For example, run tests and a code review in parallel, then pause for your approval before merging.

## Permissions and costs

A Git worktree keeps each task's changes separate. It doesn't sandbox the
agent. Depending on its permissions, an agent can read files, run commands
on your computer and send code to its provider. Start with a repository
that contains no secrets. Review changes before merging.

Kino uses your existing agent credentials. Set a budget for individual runs
and Autopilot sessions in **Settings → Tweaks**. For GitHub issues and pull requests,
install the GitHub CLI and run `gh auth login`.

## Updates and feedback

Choose **Check for updates** in Kino's account menu or visit
[all releases](https://github.com/LiansTech/kino-releases/releases).
To get a notification for each beta, select **Watch → Custom → Releases**
on this repository.

Choose **Feedback** in Kino or [report a bug or request a feature](https://github.com/LiansTech/kino-releases/issues/new/choose).
For bugs, include your Kino version, operating system, agent and steps to
reproduce the problem. Reports are public. Remove secrets and private code
from logs and screenshots before posting.

## License

Copyright © 2026 LiansTech. All rights reserved. Kino is proprietary and
free to download and use. Redistribution is prohibited. Bundled open-source
components retain their own licenses.
