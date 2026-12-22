# Spawn Codex Skill

Turn a game idea into a playable milestone, hand it to Savi (Spawn’s in-world builder), and review the saved changes from a fresh Codex chat.

The hard part of switching between two AI tools is knowing what actually shipped. This skill gives each assignment a handoff ID, records the starting Git revision and checks the saved build against the original acceptance criteria. It keeps playtest questions open until someone has tried the game.

## Try it with a game idea

After [installation](#installation), open Codex in a planning folder and enter the following prompt. You can try this step offline with your own brief.

> $spawn Design a co-op game called Last Light. Two lighthouse keepers must find a fuse and restart the beacon before a ship reaches the rocks. Give me the smallest playable milestone and three ways to test it.

A first milestone could cover the entire rescue in one room. Here’s how a handoff for `beacon-01` might look.

| Acceptance criterion | Evidence to look for |
| --- | --- |
| Either player can pick up the fuse | Two players try to collect it at once. Only one receives it. |
| Installing the fuse restores the beacon | Both clients show the light and the same rescue outcome. |
| A new round resets the puzzle | The fuse returns to its starting point and the beacon turns off. |

Once you approve the plan and connect a Spawn world, ask Codex to prepare the build.

> $spawn Start development on beacon-01. Give me one prompt for Savi covering the puzzle, multiplayer state and reset behaviour.

Paste the prompt into private Savi chat. When Savi saves the work, open the same planning folder in a new Codex chat.

> $spawn Savi finished beacon-01. Review the saved changes and tell me what still needs playtesting.

Codex can inspect the reset logic in Git and flag a missing fuse respawn. Confirming what both players see still requires a multiplayer session. If the saved build needs a repair, Codex can prepare a follow-up using the same acceptance criteria.

## How it works

This is an instruction-based Codex skill. The [entry point](spawn/SKILL.md) routes each request to focused Markdown guides. The skill has no package dependencies or background service.

| Design decision | Implementation |
| --- | --- |
| Keep scope explicit | [Game design](spawn/references/game-design.md) turns a brief into playable milestones. [Progression rules](spawn/references/milestone-progression.md) track dependencies, creator holds and previously prepared assignments. |
| Preserve context across chats | [Project memory](spawn/references/project-memory.md) separates stable project facts, current state and decisions. A handoff ID links the private checkpoint to the game’s shared change report. |
| Verify the right build | [World access and Git](spawn/references/spawn-development.md) resolve the authorised world, checkout and Git ref. [Verification](spawn/references/verification.md) compares the saved revision with the baseline and records the limits of each check. |
| Coordinate the two tools | [Savi collaboration](spawn/references/savi-collaboration.md) groups related edits into one assignment. The creator sends prompts and decides whether to activate [Lock In](spawn/references/savi-lock-in.md). |

## Installation

1. Download or clone this repository. Copy the entire [spawn folder](spawn/) to one of the locations below.
2. Check that `SKILL.md` sits directly inside the installed `spawn/` folder.
3. Open Codex in your project and type `$spawn`. Restart Codex if the skill does not appear.

| Scope | Installation path |
| --- | --- |
| All projects on macOS or Linux | `~/.agents/skills/spawn/` |
| All projects on Windows | `%USERPROFILE%\.agents\skills\spawn\` |
| One repository | `<game-repo>/.agents/skills/spawn/` |

To update, replace the installed folder with the latest copy. If you linked it to this checkout, switching revisions updates the installed skill. Keep one active copy per project. [Codex skill discovery](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## Connect a world and resume work

Planning can start with a local brief. To work on a saved build, use an authorised checkout or connect a world through its **Code** page. Copy the builder invitation prompt into the Codex chat when requested. Accepting it grants the agent editor access. Keep invitations and tokens out of project files. [World connection guide](spawn/references/spawn-development.md#world-connection-onboarding)

By default, Savi handles gameplay implementation. You can also assign local work directly to Codex.

- `$spawn Implement the fuse pickup in this checkout, run the relevant checks and keep the changes local.`
- `$spawn What’s next?` reads the checkpoint and reports progress.
- `$spawn Continue development.` advances eligible work within the approved plan.

### Where project data lives

- **Private planning workspace** — `.spawn/` holds `PROJECT.md`, `STATE.md` and `DECISIONS.md`. Shared workspaces use `.spawn/<owner>/<world>/`. With only a game checkout, the fallback is `~/.spawn/projects/<owner>/<world>/`.
- **Game repository** — Savi can record the handoff ID and changes in an existing tracked note or `SPAWN_HANDOFF.md`. Git history can also support review when a note is unavailable.
- **Optional usage tracking** — Codex can record the Lock In balance you report in `~/.spawn/SAVI.md`. You confirm usage and refills.

## Licence

[MIT](LICENSE) © 2026 culii
