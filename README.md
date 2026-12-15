# corhub

corhub is the shared shell for Claude Code projects. Every project installation clones this repository. It supplies the operating brief, the rules, skills and agents a session loads, and the skeleton each new project starts from.

A project's own files do not live in this repository. They live in a separate repository named `nexus-<project>`, checked out inside the clone at `corhub/nexus/`.

## How an installation is laid out

```
<root>/
  CLAUDE.md            beacon: stops a wrong-folder launch; makes sure the brief is loaded
  corhub/              clone of this repository
    CLAUDE.md          the brief: operating rules for the session
    .claude/           rules, skills, agents, output style
    bin/               nexus-git, vendor-sync
    skeleton/          templates copied into a new project
    nexus/             the project; Claude Code is launched here
  <target repos>/      the repositories this project works on, beside corhub
  reference/           repositories this project only reads, one clone each
```

`<root>` is any folder. One `<root>` is one installation of one project.

Three kinds of repository are involved, and they are never mixed:

| Kind | Access | Holds |
|---|---|---|
| Project repository: `nexus-<project>`, at `corhub/nexus/` | read and write, by the session | the project's record: charters, plans, work items and rulings. Never code. |
| Target repository | read and write; pushed only when you say | all versioned work product |
| Reference repository | read only | material to consult; never changed or pushed |

## Set up a new project

Each machine needs `git`, with your name and email set (`git config --global user.name` and `user.email`), and Node.js. The GitHub CLI (`gh`) is needed too; the session offers to install it if it is missing.

1. Create a GitHub repository for the project that holds a README and nothing else: tick "Add a README file", and leave the `.gitignore` template and the licence at None. Its name must begin with `nexus-`, for example `nexus-billing`.
2. Pick a `<root>` folder and clone corhub into it:
   ```
   git clone https://github.com/2ndcortex-labs/corhub <root>/corhub
   ```
3. Copy the beacon into place:
   ```
   cp <root>/corhub/skeleton/beacon/CLAUDE.md <root>/CLAUDE.md
   ```
4. Copy the machine settings into place:
   ```
   cp <root>/corhub/skeleton/settings/settings.local.json <root>/corhub/.claude/settings.local.json
   ```
5. Launch, and send any message:
   ```
   cd <root>/corhub/nexus && claude
   ```

The session then walks you through the rest. It asks for the repository URL. If the GitHub CLI (`gh`) is missing it offers to install it. If `gh` is not logged in, it tells you which repository to make a token for and gives you one command to run in a second terminal:

```
<root>/corhub/bin/corhub-github-auth
```

That command asks for the token without showing it and finishes the setup. Go back to the session and say "done".

The token should be fine-grained, limited to the project repository, with Contents read and write and an expiry. Never paste a token into a Claude Code session; sessions are saved as plain text.

The session runs its startup checks on your first message, whatever that message is. On first launch it asks for the `nexus-` repository URL, sets up the project's git, copies the skeleton into `nexus/`, and pushes. Do not create anything in `nexus/` yourself beforehand.

To join a project that already exists, do the same steps and give the existing `nexus-` URL. The session checks the project out and asks you to relaunch.

The session accepts only those two kinds of repository: a new one holding just `README.md`, or an existing corhub project. Anything else is refused, with a note on what it found.

## Day to day

- Always launch from `<root>/corhub/nexus/`. Add `--resume` to continue an earlier session.
- To add a target repository (a repository this project will work on), type `/corhub-target-repo-setup`. The session checks that your token can both read and update it, tells you how to widen the token if not, clones it beside `corhub/`, and asks whether to keep it attached to the project permanently.
- Building is refused until a target repository is set. A project that will never have one is recorded as such on your instruction, and then builds documents only.
- If you use Claude Code's auto mode, the session gives you two lines to add to your own settings for each target repository; it never changes those settings itself.
- To add a reference repository (a repository this project reads for guidance and never changes), type `/corhub-reference-repo-setup`. The session clones it into `<root>/reference/`, keeps it fresh, and never edits or pushes it. A public one needs no token; a private one needs a token already on the machine that covers it.
- Roadwork has project settings, and none is required. Type `/roadwork-config` to list them; `nexus/roadwork/docs/settings.md` explains each. Never type a token into a session: ask the session for the terminal line, which it gives with the full path for this installation.
- Repositories under more than one GitHub owner are supported. A fine-grained token belongs to one owner, so each additional owner gets its own token; the session tells you when one is needed and gives you the command.
- Claude Code asks permission the first time a session reaches a folder outside `nexus/`, such as a target repository. Approve what the work needs.
- Each launch pulls corhub and runs eight startup checks on your first message, before any work. If one fails, the session says which and what it needs from you.
- Never edit files in `corhub/` on an installed machine, apart from `nexus/`. Claude Code itself keeps one file there, `corhub/.claude/settings.local.json`; leave it in place. The next launch detects the change and halts. Changes to corhub are made in this repository and reach every installation by pull.

## How the project is versioned

`nexus/` has no `.git` folder. A `.git` there would stop Claude Code from finding corhub's rules, skills and agents. The project's git data is kept in `corhub/.nexus-git/` instead, and `bin/nexus-git` is plain git pointed at it:

```
corhub/bin/nexus-git status
corhub/bin/nexus-git log --oneline
```

From inside `nexus/`, a bare `git` command addresses corhub, not the project. Use `nexus-git` for the project.

## What is in this repository

| Path | What it is |
|---|---|
| `CLAUDE.md` | The brief. Defines the startup checks, what the session may edit, and how project commits and pushes happen. |
| `.claude/rules/` | The Roadwork constitution (core and level files). |
| `.claude/skills/` | Twenty Roadwork skills, the unlazy skill, and corhub's own `corhub-target-repo-setup` and `corhub-reference-repo-setup`. `MANIFEST` lists them. |
| `.claude/agents/` | Six subagents: reader, finder, explorer, researcher, builder, reviewer. |
| `.claude/output-styles/` | The "Terse bullets" response style. The machine settings file selects it; change it in a session with `/output-style`. |
| `bin/nexus-git` | Git wrapper for the project repository. |
| `bin/corhub-github-auth` | Run by you in a second terminal: takes a GitHub token unseen. With no argument it logs `gh` in for the project repository's owner; with a repository URL it adds a token for a repository under another owner. |
| `bin/corhub-git-credential` | Used by git, not by you: hands over the right token for a repository under another owner. |
| `bin/vendor-sync` | Keeps the vendored upstream files in step with `vendor.lock`. |
| `vendor.lock` | The pinned commit of each upstream. |
| `skeleton/nexus/` | Starting content for a new project, including the Roadwork register. |
| `skeleton/settings/settings.local.json` | Starting settings for a machine: selects the "Terse bullets" style. Copied to `.claude/settings.local.json` at setup; Claude Code then keeps your style choice and folder approvals in that copy, which git ignores. |
| `skeleton/beacon/CLAUDE.md` | The beacon template. Copied to `<root>/CLAUDE.md` at setup; re-copy it when the session reports that yours is out of date. |
| `nexus/` | Empty apart from `.gitkeep`. The project is checked out here on an installed machine. |

## Vendored upstreams

The rules, skills, agents and register skeleton are copied from two upstream repositories and are never edited here:

- Roadwork: https://github.com/2ndcortex-labs/roadwork
- unlazy: https://github.com/Leonxlnx/unlazy

`vendor.lock` records the commit each copy came from. To work with them, use a maintainer's clone of corhub, not an installed one:

```
bin/vendor-sync check              # is an upstream ahead of its pin?
bin/vendor-sync verify             # do the vendored files match the pins?
bin/vendor-sync update roadwork    # re-vendor at upstream head and move the pin
```

`update` commits nothing. Review the result, commit, and open a pull request. A workflow runs `verify` on every push and pull request, and opens an issue weekly when an upstream has moved past its pin.

## Changing corhub

Edit in a maintainer's clone and push to `main`. Installed machines pick the change up at their next launch. A change to `CLAUDE.md` or anything under `.claude/` makes a running session stop and ask to be relaunched, since those files are only read at session start.
