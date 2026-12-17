# Spawn Codex skill

`$spawn` helps Codex design, inspect, implement, and verify original games on Spawn.co. Use it to turn a game design document (GDD) into a playable milestone, edit an authorised checkout, write a copy-ready Savi prompt, or resume a mixed Codex and Savi handoff.

The skill is instruction-based. Planning and prompt drafting can work offline from supplied context. Implementation requires an authorised checkout or supported editing access. The creator sends prompts in private Savi chat. Game design, progress, and handoff records belong with each game.

## Keeping Codex usage low

By default Savi handles a complete gameplay change, including visuals, integration and first checks. Codex prepares a focused prompt and reviews the saved work when you return. Explicit assignments override this split. The skill leaves the model and reasoning controls to you.

Savi is asked to include a short entry in the game's existing tracked handoff note or `SPAWN_HANDOFF.md` with the normal save. Say `$spawn Savi finished belt-01` to resume. Codex checks the note, commit history and relevant changes first. If notes are unsupported, Git can still be enough. Browser inspection and replaying tests are optional when evidence already covers the request.

## Resume across chats

Open Codex in the same game planning workspace and invoke `$spawn`. Use a world or handoff ID when several are active. For a single matching handoff, `$spawn Savi has finished. Check the changes.` is enough to start a Git review. The creator still sends the prompt, and the game's tracked handoff note remains the shared implementation report.

Private memory lives in `.spawn/` in a dedicated planning workspace or `.spawn/<owner>/<world>/` in a shared one. A game checkout can use its existing private planning workspace or, when none is known, the private root at `~/.spawn/projects/<owner>/<world>/`. Memory stays outside Spawn delivery checkouts and routine commits or pushes.

- `PROJECT.md` keeps stable game, tooling and documentation context.
- `STATE.md` keeps the current milestone, active handoff and task status, verification scope and next action.
- `DECISIONS.md` keeps consequential decisions under searchable headings.

Codex can reuse compatible private notes and create these files gradually. Ask `$spawn Initialise project memory for this game from the current plan and relevant evidence.` to start explicitly. During authorised work, Codex updates the relevant checkpoint in place so a new chat can pick up current status, including creator holds. Explicit read-only work leaves memory untouched. Routine progress can use recorded state alone, and saved-world reviews still fetch the verified Git ref. See the [project memory workflow](spawn/references/project-memory.md) for storage, retrieval and freshness rules.

## Develop a game from a concept

Start in conversation with the game you want to play. Codex adopts the name you give it or asks once while planning continues under **Untitled**. You can name or rename it later in the local plan while keeping the same world and checkout. Codex can draft a lightweight GDD, reuse a supplied design, and turn approved scope into playable milestones. Small changes can work directly from the brief. In a dedicated planning workspace, new design files normally live at `design/GDD.md` and `design/MILESTONES.md`. Shared workspaces keep each game's design in its own private scope. [Game design and milestones](spawn/references/game-design.md)

When the initial plan is ready or implementation is approaching, Codex checks whether the project already has a Spawn connection. If it needs one, create a blank Spawn world if necessary, open its **Code** page, and paste the copied builder invitation prompt into the same chat. An authorised connection gives the existing agent editor access and prepares a dedicated local checkout. You can defer connection and continue planning. [World connection onboarding](spawn/references/spawn-development.md#world-connection-onboarding)

Once you approve the plan and authorise development, Codex selects eligible work, expands relevant design sections, and prepares a Savi assignment. On completion it checks the saved build against the milestone criteria, records outstanding checks, and prepares the next eligible assignment or a focused repair. Independent work can proceed while creator playtesting is pending. Work that needs those results waits. “What's next?” gives you a status answer. “Continue development” advances authorised work. [Ongoing milestone progression](spawn/references/milestone-progression.md)

## Use Savi Lock In selectively

When you start a game development project or Lock In becomes relevant, Codex can ask once for the count in Spawn Fuel and keep working while you reply. It keeps the count in private `~/.spawn/SAVI.md` and reuses it where the allowance applies. At zero it can record the countdown and prepare suitable standard work. When a deeper pass is worthwhile and availability is confirmed, the copy-ready prompt starts with `/lock-in`. Preparing it leaves the balance intact. You paste the prompt, review Savi's plan and decide whether to press Lock In. [Lock In workflow](spawn/references/savi-lock-in.md)

## Install and update

Copy the entire [`spawn/`](spawn/) folder from the desired release to one of these Codex discovery locations.

- **User-wide** — `~/.agents/skills/spawn/` (`%USERPROFILE%\.agents\skills\spawn\` on Windows).
- **One game repository** — `<game-repo>/.agents/skills/spawn/`.

Make sure `SKILL.md` is directly inside the installed `spawn/` directory. Open Codex in the game project and type `$spawn` to select the skill. If the skill does not appear, restart Codex. To update, check out the desired release of this repository and replace the installed `spawn/` folder with its complete copy. If you use both discovery locations, keep one active copy per game to avoid duplicate entries. [Official Codex skill guide](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

If the installation links to this repository's `spawn/` directory, checking out the desired version here updates the linked installation directly.

## Example requests

- `$spawn Help me design a co-op game about repairing a drifting lighthouse. Start with a lightweight GDD and a first playable loop.`
- `$spawn The GDD and roadmap are approved. Let's start development.`
- `$spawn Savi has finished. Continue development.`
- `$spawn What's next?`
- `$spawn I finished playtesting. The repair objective was clear, but the touch controls felt cramped. Fix the outstanding issues.`
- `$spawn Review Savi's latest handoff only.`
- `$spawn Would this multiplayer milestone benefit from Lock In? Give me the prompt you recommend.`
- `$spawn I used a Lock In for handoff rescue-02. Savi says I have one left after that use.`
- `$spawn Draft a Savi prompt for a sorting belt named IntakeBelt. Ask Savi for a short change report.`
- `$spawn Implement the scrap pickup counter in this checkout and run the relevant local checks. Keep the changes local.`
- `$spawn Savi finished handoff belt-01. Verify IntakeBelt against the baseline and wire the counter once its pickup interface is present.`

See [Spawn's agent guide](https://www.spawn.co/llms.txt) for the current platform capabilities.
