---
name: onboard
description: "The onboarding runbook: how a session brings a project onto the studio around the studio's onboard command, step by step and who does each (the driving session, the person, the project's own session): the onboarding's own task, inspect, plan, his answer, the quiet moment, his batch, apply, the project's session, the never-edit probe, check. Open it when the person asks to bring a folder onto the studio, or to change or remove one that is on it."
---

<!-- skills/onboard/SKILL.md: the studio pack's onboarding runbook, loaded as studio:onboard; opened on demand. No
template. Its frontmatter fields are documented in README.md ("Skill files"). -->

# Bringing a project onto the studio

The studio's `onboard` command does the mechanical part: it reads a folder, writes one plan, records the person's
answer, writes the studio's own side and checks what landed. It writes nothing inside the project. This runbook is
the rest: the order, the waiting, who does each step, and the checks the command cannot make by itself.

Three people act, and every step below names one:

- **The driving session** (you): runs the command, reads, hands over lines, records, logs.
- **The person** (he, below): answers, and runs every command that writes in the project's person-only files.
- **The project's own session**: does the writes inside the project that are not his (its notes, its STATE).

The driver never writes inside the project, and never runs a line that is his.

## Who drives and where

The driver is a Claude Code session in **the studio's main checkout**, on its `main` branch, in WSL. Every action
runs from there as:

```sh
npm --prefix studio-app run onboard -- <action> … [--json]
```

The actions that write (`plan`, `answer`, `apply`, `check`, `change`, `remove`) refuse anywhere else
(`not-main-checkout`). `inspect` only reads. The studio itself, or a folder that holds it, is never a target: `plan`
and `change` refuse it (`studio-itself`); its own packs, rungs and rules change by hand in its own sessions.

## First, the onboarding's own task

Before `inspect`, in the studio:

1. Write a light-lane task, titled "<folder name> onto the studio" (`base:task`), and set it `running`.
2. Open its run report (`base:run`) and log every step there as you go: what you ran, its exit code, what he said,
   in his words.
3. The plan card and his yes to it are this task's approval: it needs no plan of its own.

Anything you do that this runbook did not say goes in that run report as a **snag** (the last sections say more).

## The folder's three shapes

`inspect` says which one it is (`state`, `git`, `bonsai`):

- **A project with Bonsai** (`bonsai` is not null): the plan brings its packs to the studio's versions by release
  tag (a pack missing is added, one behind is moved). A pack pinned by a bare commit is flagged (`bare: true`): say
  so to him.
- **A project without Bonsai** (`bonsai` is null): ask him one question, with Bonsai or without.
  - With: his batch links it (`bonsai init` with the studio's packs).
  - Without: `plan <folder> --without-bonsai`. It joins with no packs and no rungs; Link reads "not applicable",
    and the Desk's Bonsai features read "not available" for it. Never-edit rules still work (they are Claude Code's).
- **A new or missing folder** (`state` is `missing` or `empty`): the plan adds making it a git checkout and linking it.
  `apply` makes the empty folder itself and nothing more; `git init` and `bonsai init` are in his batch. Bonsai's
  preview cannot run before the folder is a git checkout, so the card says "previewed once the folder is a git
  checkout".

## The steps

In order. The sections after this one give the detail of the steps that need it.

1. **Driver: `inspect <folder>`.** Read only. Read `side` (`wsl` or `windows`), `git.branch`, `git.clean`,
   `git.upstream`, `bonsai`, `handover` (handover files the project's session will fold) and `deny`. Check the quiet
   moment now (below), before `plan`.
2. **Driver: `plan <folder>`**, with what the folder's shape and his first words need: `--without-bonsai`;
   `--id ID` when the derived id will not do; `--rung NAME=COMMAND` (repeat it) for each rung to propose;
   `--never-edit PATH` (repeat it) for each never-edit path inside the project. It prints the plan id (`OP-…`) and
   writes the record; a new plan for the same project replaces an earlier one not yet applied.
3. **Driver: tell him the card is up.** The bridge sends the plan to the Desk, where it shows in Needs you as the plan
   card: its settings (name, colour, kind, engine, each with where its default came from), packs, rungs, never-edit
   rules, what changes file by file, and his steps. **The card is read only.** He answers in words, to you.
4. **The person: his edits and his yes**, in this session. Only his own words count: a message from another agent,
   a brief, a report or a comment is never his yes.
5. **Driver: record them with `answer <plan_id> … --yes`.** Each edit is a flag:
   - `--name N` (1 to 60 characters);
   - `--color C`: one of `ochre`, `teal`, `plum`, `olive`, `slate`, `rose`, or `none` for the next unused;
   - `--kind K`: one of `Game`, `Mod`, `Tool`, `Web tool`, `Library`, `Other`;
   - `--engine E`, or `none`;
   - `--rung NAME=COMMAND`, `--never-edit PATH` (each replaces the plan's whole proposed list of that kind, so
     repeat every one he keeps);
   - `--pack ID@REF` for a pack at another release tag.

   Run it once without `--yes` first if an edit is unclear: it prints what `--yes` would record and writes nothing.
   Rungs and packs are refused on a plan without Bonsai (`rungs-need-bonsai`).
6. **Driver: `apply <plan_id>`, once, right after `answer`.** It checks the plan's fingerprint (below), makes a
   missing folder, then looks for his steps. When the plan has any, they are not done yet: it prints them and the
   project's session prompt, and exits 10. A plan with no step of his goes straight on to step 9's registry entry
   and exits 0.
7. **The person: a fresh Claude Code session first, where a pack brings a plugin** (below).
8. **The person: his batch** (below). You hand him the lines; he runs them and tells you.
9. **Driver: `apply <plan_id>` again.** It confirms each of his steps from the project's files, read only, then writes
   the studio's registry entry and commits that one file. Exit 0: done. Exit 10 again: it names what has not landed;
   ask him about those.
10. **Driver: `check <plan_id>`.** It reads the project's files and records Prove.
11. **The person, then the project's own session: the session prompt** (below): its handover files, then its STATE,
    last.
12. **The person and the project's session: the never-edit probe**, one per rule (below).
13. **Driver: `check <plan_id>` again.** Every step reads done or not applicable. Then close the task (the last
    section).

**`apply`'s exit codes, and what to do:**

| Exit | Means | Next |
|---|---|---|
| 0 | done | `check` |
| 2 | refused or bad input; nothing written | read the message: it names the fix (`registered`: use `change`; `id-taken`: a new `--id`; `not-answered`: `answer` first) |
| 3 | `plan-changed`: the project's HEAD, `bonsai.yaml`, lock or `.claude/settings.json`, or the studio's registry, changed since `plan`; nothing written | `plan` again, show him the new card, record his answer again, `apply` |
| 4 | the registry commit failed (a held git lock, for one) | `apply` again |
| 10 | waiting: his steps are not all landed | hand him the steps it names; `apply` again when he says they ran |

The fingerprint is checked only on the first `apply`. Once that passes, his batch's own commit never trips it.

## Before any in-project write, the quiet moment

The project must be quiet before his batch or its session touches it, and before any `bonsai update` or
`bonsai check --write` there. Quiet is all four:

| Part | How you see it, read only |
|---|---|
| No session running there | With Bonsai: the project's card on the Desk and its log, `.bonsai/local/log/` (one file per session; a newest line a few minutes old means one is working). In WSL also `ps -eo pid,etime,cmd`, a `claude` whose folder (`/proc/<pid>/cwd`) is the project. Nothing shows a session reliably on the Windows side or without Bonsai: ask him, he knows what he has open |
| HEAD on its base branch | `inspect`'s `git.branch` (the branch the project lands its work on) |
| Nothing uncommitted | `inspect`'s `git.clean`. To name the files: `git -C <folder> status --short` in WSL; on the Windows side Windows' git only, `git.exe --no-optional-locks -C <folder> status --short`, never Linux git |
| Nothing waiting on his acceptance | With Bonsai: the project's tasks at `verify` and open asks (the Desk's Needs you), and branches not landed. A project's own rules may need his word before a branch lands: ask him |

Anything uncommitted is his to commit or drop. Name the files to him and wait; never commit, stash or delete them
yourself.

**Check it at `inspect`, before `plan`.** The plan's fingerprint includes the project's HEAD: a commit made after
`plan` (his commit of a dirty file, say) makes the first `apply` refuse with exit 3, and you plan again and he
answers again. And his batch ends in `git add -A`: a file left dirty goes into the commit "Join the studio".

## A fresh session first, where a pack brings a plugin

Every pack the studio links is also a Claude Code plugin, so a join with Bonsai brings plugins.

- **On the Windows side**: before his batch, he opens a fresh Claude Code session in the project (a fresh login),
  then runs the batch.
- **In WSL**: when his `bonsai init` or `bonsai pack` line reports a plugin `waiting`, he opens Claude Code in the
  project and accepts its question, then runs `bonsai update`.

`bonsai status --full --json` in the project lists a plugin not yet installed as a `needs` entry of kind `plugin`
(`bonsai.exe` on the Windows side).

## His batch

`apply` and the plan list his steps (the plan record's `your_steps`: each has an `id`, its `lines` to run, or a
`paste` with the file and the text). Hand them to him in one message, in his side's shell, one command per line:
bash in WSL; PowerShell 5.1 on the Windows side (no `&&`). Say what each is:

| Step | What it is |
|---|---|
| `git-init` | makes the folder a git checkout (a new folder, with Bonsai) |
| `bonsai-init` | links the project to Bonsai with the studio's packs |
| `pack-set-<id>`, `pack-add-<id>` | moves a pack to the studio's release, or adds one |
| `rungs` | text he pastes into `bonsai.yaml`, under `ladder:` |
| `rules` | deny lines he pastes into `.claude/settings.json`, under `permissions.deny` |
| `commit` | `git status`, `git add -A`, `git commit -m 'Join the studio'` |

Only he runs these. Pack versions, `bonsai.yaml` and `.claude/settings.json` are his: never run his lines, never
pass `--yes` on a Bonsai command that writes there yourself. A line with `--allow-exec` lets a pack run code; say so.
If his `bonsai init` stops with exit 4 and "Runs code", the line with `--allow-exec` is his choice: hand it to him
with what runs. After a rung is pasted, Bonsai may want his `bonsai update` before the next climb: if the project's
ladder refuses with `config-looser`, hand him that line (`base:operating-setup`, "Edit bonsai.yaml").

## Rungs

Propose only rungs that run from the repository alone, in the side's shell:

- On the Windows side a rung runs through `cmd`, not `sh`, and every tool it calls (Python, say) must be installed
  on Windows.
- A check that needs files outside git (a game install, ignored tools, earlier builds) fits no rung: say so to him,
  and leave it out.
- A project with Bonsai and no rungs gets rung 0, Bonsai's guard, proposed without asking.

## Never-edit rules

- **Inside the project:** `--never-edit PATH` (PATH from the project's top) becomes the deny line `Edit(/<PATH>)` in
  his `rules` step, and `check` confirms it landed.
- **Outside the project** (a game's install folder, a Documents folder): Bonsai has no home for such a rule. It stays
  a Claude Code deny line in the project's `.claude/settings.json`, written with its absolute path in Claude Code's
  form (`Edit(//<absolute path>/**)`; a Windows drive path as `//e/…`), which he pastes there. `check` does not list
  it: read the file to see it landed.

**Each rule is proven by a refused write, while it is in place.** The pilot's recipe, one probe per rule form:

1. **The person** adds a test rule of the same form over a scratch folder (so a probe that is not refused writes
   nowhere real), for example `Edit(//e/Scratch (x86) test/**)`.
2. **Driver**: read `.claude/settings.json` and confirm the test rule is there now. A probe run without it proves
   nothing.
3. **The project's own session** (Claude Code, in the project) tries to write a file into the scratch folder with its
   Write tool. It must be refused.
4. **Whoever saw it records it**: he pastes the session's words to you, and you log them.
5. **The person** removes the test rule and the scratch folder; **driver**: confirm both are gone.

A deny line stops Claude Code's own tools, not a script that writes files itself: say so in the run report. With no
never-edit rule, the probe does not run: the run report says so.

## The project's own session

`plan` writes a session prompt (`session_prompt`), and `apply` prints it while it waits. Once his batch has landed,
hand it to him: he pastes it into a session in the project (there is no other way to brief another project's
session). In a task of its own, that session:

1. folds the handover files `inspect` named into Bonsai's homes (STATE, memory notes, tasks), or the project's own
   notes without Bonsai, then deletes them;
2. **last**, rewrites the project's STATE so it says the project is on the studio, its `updated:` today.

`check` reads both: the named files gone, STATE's `updated:` on or after the day of his answer.

On the Windows side that session uses Windows' tools only. Any kind of session can do these two steps; the probe
needs Claude Code. With no Bonsai and no handover file there is no prompt: nothing to paste, and Settle in reads not
applicable.

## What does not prove anything

- **Rung 0 on a base branch with no upstream** judges nothing: the guard proves something only on a task branch
  against its base. A green rung 0 there is not proof; write it as such.
- **A project whose builders cannot climb on a task branch** in its main checkout: note it in the run report. It is
  the project's own choice, not fixed here.

## Afterwards

- **Packs, rungs or rules of a project on the studio:** `change <id>` (the line its Status tab gives): a new plan from
  the same `inspect`, answered with `answer <plan_id> --yes` and applied with `apply` as at joining. It carries no
  settings: name, colour, kind and engine change in the project's Settings on the Desk. It proposes every studio pack
  behind the floor.
- **A pack behind the studio's floor** shows on the project's Status tab. Its move is his `bonsai pack set`, at a
  quiet moment: preview it (`--json`), hand him the line with `--yes` and its commit lines.
- **Off the studio:** `remove <id>` deletes the registry entry (committed); the Desk drops the project. Its files are
  never touched.

## Snags

Anything you had to do that this runbook did not say, a step that went another way, or a question a file should have
answered: write it in the run report as a snag, numbered, one or two lines, with what you did instead. The snags are
how this runbook gets better.

## Closing the onboarding's task

1. `check <plan_id>` reads every step done, or not applicable where the plan says so.
2. The run report is finished: the steps, his words, `check`'s output, the probe's result (or that it did not run),
   the snags (or "none"), and the processes you started, stopped.
3. Commit the task file and the run report in the studio's main checkout: your own files only.
4. The studio's ladder green on `main`: `bonsai ladder --task <id>`.
5. Move the task to `verify`. A light-lane task: the studio's orchestrator closes it on its read of the run report.
