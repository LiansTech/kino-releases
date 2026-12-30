<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/logo-dark.svg">
    <img src="docs/assets/readme/logo-light.svg" alt="" width="72" height="72">
  </picture><br>
  Kino
</h1>

<p align="center">
  <strong>Your coding agents, working as a team.</strong><br>
  Build the flow they follow. Start Autopilot. Approve what lands.
</p>

<p align="center">
  <a href="https://github.com/LiansTech/kino-releases/releases">Download</a> ·
  <a href="https://github.com/LiansTech/kino-releases/issues/new/choose">Feedback</a>
</p>

<p align="center">
  <img src="docs/assets/readme/kino.webp" alt="Animated demo. A flow is built from steps that run side by side, with one path for bugs and another for features, and a different agent for each step. Then Autopilot starts, ten agents work at once, and twelve tasks move from Todo to Done." width="960">
</p>

Kino is a desktop app that runs the coding agents you already use. Describe a
goal, and Kino splits it into tasks. Each task gets its own copy of your repo,
so many agents can work at once.

Kino is free for macOS, Windows and Linux. The Goals and Flows shown here
were added after `1.4.0-beta.8`.

## Build your own flow

A flow decides what happens to every task: who builds it, which checks run, who
reviews it and when it merges. Run steps side by side, repeat them until nothing
is left to fix or they reach your limit, or send bugs one way and features
another.

![A review flow. A Reviewer, a Designer and the repo's tests run side by side, a Verifier removes false alarms and a Builder fixes what was found. It repeats up to two times, until nothing is left to fix.](docs/assets/readme/flow.webp)

Kino comes with a flow that works from the start. Change it on **Harness →
Flows**, or edit the files in `.kino/flows/` and share them with your repo.

## Let Autopilot run it

Autopilot takes a goal and works through it. It starts each task once the tasks
it depends on are done, sends it through your flow, and holds anything it can't
finish. You choose how many agents work at once.

![Autopilot with four agents. The first task is done, and four more are being reviewed at the same time.](docs/assets/readme/autopilot.webp)

By default, nothing merges until you press **Done**, and tasks that depend on it
wait until you do. To let Autopilot carry on without you, connect GitHub and add
**Merge when checks pass** to your Review flow.

## Use the agents you already have

Kino runs 10 coding CLIs, plus any other CLI that supports
[ACP](https://agentclientprotocol.com). It uses the sign-in each one already
has, and you can mix them in one flow.

| Can plan, build and review             | Can build                                                                    |
| -------------------------------------- | ---------------------------------------------------------------------------- |
| Claude Code, Codex, Claude Code Router | Gemini, Cursor, GitHub Copilot, Amp, OpenCode, Droid, Qwen Code, any ACP CLI |

Claude Code and Codex are tested. The others are in beta.

## Make your own

**Agents.** Kino comes with a Planner, Builder, Reviewer and Verifier. Add your
own, such as a Designer or a security reviewer, and give each one its own
instructions, model and skills. Agents that write code can use your MCP servers
too.

![The list of agents. Planner, Builder, Reviewer and Verifier come with Kino. A Designer was added and runs on a different model.](docs/assets/readme/agents.webp)

**Skills.** Import the skills you already use, add them from a GitHub repo or
write your own. Then choose which agents get them. Skills work with Claude Code
and Claude Code Router.

<p align="center">
  <img src="docs/assets/readme/skills.webp" alt="Adding skills from a GitHub repo. A search for design shows four skills, and one is selected." width="480">
</p>

## How it works

**1. Plan.** Tell the planner what you want. It asks what it needs to know, then
writes the tasks and works out their order.

![A plan with six tasks in three waves. One task starts first, four can run at the same time, and the last one waits for them.](docs/assets/readme/goal.webp)

**2. Build.** Start Autopilot, or move a task to **In progress** yourself. The
agent works on its own branch, and you can follow every step.

![The Kanban board during an Autopilot run. One task waits in Todo, one is being built, three are in review and one is in Done.](docs/assets/readme/board.webp)

**3. Review.** Agents check the change and fix what they find, then the task
waits for you. Autopilot does this for every task. For a task you started
yourself, press **Review**.

**4. Approve.** Read the diff or open a preview. **Done** merges the task on
your computer, or merges its pull request if it has one. **Ship…** opens a pull
request or merges into another branch.

![A finished task, ready to merge. The page shows its diff and buttons for Open preview, Done and Ship.](docs/assets/readme/review.webp)

## Everything else

**Plan**

- **Kanban board:** see every task move from Todo to Done, and drag one to In
  progress to start it.
- **Order graph:** see what can start now and what each task waits for.
- **Issues:** tasks stay on your computer. You can also
  use your repo's GitHub issues, but goals only work on local boards.
- **Sentry:** bring in new errors as tasks.
- **Chat:** ask an agent about your code or your board.

**Build**

- **Checks:** set a command, such as your tests, and it runs after every build.
  A failure goes back to the Builder.
- **Questions:** when an agent needs a decision, pick an answer and it carries
  on.
- **Memory:** agents remember what you decided and what didn't work.
- **Usage limits:** when one provider runs out, Kino asks before it moves the
  work to the next.

**Review and ship**

- **Try a flow:** test it on a real task before you publish it.
- **Preview:** open a running version of the task before you merge.
- **GitHub:** open pull requests, wait for CI and merge from your flow.

**Stay in control**

- **Budgets:** set a cost limit for each run or each Autopilot session. It works
  for agents whose cost Kino can read.
- **Stats:** see what you spend, by agent.
- **Notifications:** hear from Kino when it needs you or when work stops.

## Before your first task

Builds aren't signed yet, so macOS and Windows will warn you the first time.

Agents run on your computer without asking before each command.

- **Files.** Kino limits where Codex can write. It limits Claude Code too on
  macOS, and on Linux with bubblewrap and socat. In every other case, an agent
  can change any file you can. So can the Playwright tests that Claude Code runs
  on macOS.
- **Privacy.** Your board stays on your computer unless you use GitHub issues,
  and you need no Kino account. A pull request includes the task's title and
  description. The agents send your code to their own providers.
- **Pushing.** With the usual flows, Kino pushes nothing until you open a pull
  request. After that, it pushes later fixes too. Agents are blocked from a
  plain `git push`, but they can get around it.

Start with a repo you don't mind breaking.

## License

Proprietary. Copyright (c) 2026 LiansTech. All rights reserved. Kino is free to
use but not open source.
