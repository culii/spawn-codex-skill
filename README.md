# Spawn Codex skill

`$spawn` helps Codex design, inspect, implement, and verify original games on Spawn.co. Use it to turn a game design document (GDD) into a playable milestone, edit an authorised checkout, write a copy-ready Savi prompt, or resume a mixed Codex and Savi handoff.

Version 0.1.0 is instruction-based. Planning and prompt drafting can work offline from supplied context. Implementation requires an authorised checkout or supported editing access. The creator sends prompts in private Savi chat. Game design, progress, and handoff records belong with each game.

## Keeping Codex usage low

By default Savi handles a complete gameplay change, including visuals, integration and first checks. Codex prepares a focused prompt and reviews the saved work when you return. Explicit assignments override this split. The skill leaves the model and reasoning controls to you.

Savi is asked to include a short entry in the game's existing tracked handoff note or `SPAWN_HANDOFF.md` with the normal save. Say `$spawn Savi finished belt-01` to resume. Codex checks the note, commit history and relevant changes first. If notes are unsupported, Git can still be enough. Browser inspection and replaying tests are optional when evidence already covers the request.

## Resume across chats

Open Codex in the same game planning workspace and invoke `$spawn`. Use a world or handoff ID when several are active. For a single matching handoff, `$spawn Savi has finished. Check the changes.` is enough to start a Git review. The creator still sends the prompt, and the game's tracked handoff note remains the shared implementation report.

Private memory lives in `.spawn/` in a dedicated planning workspace or `.spawn/<owner>/<world>/` in a shared one. A game checkout can use its existing private planning workspace or, when none is known, the private root at `~/.spawn/projects/<owner>/<world>/`. Memory stays outside Spawn delivery checkouts and routine commits or pushes.

- `PROJECT.md` keeps stable game, tooling and documentation context.
- `STATE.md` keeps the current milestone, active handoff and task status, verification scope and next action.
- `DECISIONS.md` keeps consequential decisions under searchable headings.

Codex can reuse compatible private notes and create these files gradually. Ask `$spawn Initialise project memory for this game from the current plan and relevant evidence.` to start explicitly. During authorised work, Codex updates notes at meaningful checkpoints so a new chat can pick up from them. Explicit read-only work leaves memory untouched. Small requests use only the context they need, and saved-world reviews still fetch the verified Git ref before relying on prior findings. See the [project memory workflow](spawn/references/project-memory.md) for storage, retrieval and freshness rules.

## Install and update

Copy the entire [`spawn/`](spawn/) folder from the desired release to one of these Codex discovery locations.

- **User-wide** — `~/.agents/skills/spawn/` (`%USERPROFILE%\.agents\skills\spawn\` on Windows).
- **One game repository** — `<game-repo>/.agents/skills/spawn/`.

Make sure `SKILL.md` is directly inside the installed `spawn/` directory. Open Codex in the game project and type `$spawn` to select the skill. If the skill does not appear, restart Codex. To update, check out the desired release of this repository and replace the installed `spawn/` folder with its complete copy. If you use both discovery locations, keep one active copy per game to avoid duplicate entries. [Official Codex skill guide](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

If the installation links to this repository's `spawn/` directory, checking out the desired version here updates the linked installation directly.

## Example requests

- `$spawn Read the GDD and propose the smallest playable milestone for the storm-rescue loop.`
- `$spawn Draft a Savi prompt for a sorting belt named IntakeBelt. Ask Savi for a short change report.`
- `$spawn Implement the scrap pickup counter in this checkout and run the relevant local checks. Keep the changes local.`
- `$spawn Savi finished handoff belt-01. Verify IntakeBelt against the baseline and wire the counter once its pickup interface is present.`

See [Spawn's agent guide](https://www.spawn.co/llms.txt) for the current platform capabilities.
