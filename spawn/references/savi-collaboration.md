# Savi collaboration

## Assign and prepare

Keep each worker's explicit scope. Order dependent work by the interface it needs. Codex can handle independent authorised local work while waiting for a Savi deliverable. When both workers could edit the same files or objects, define who owns them for the current milestone and refresh evidence before integrating.

Consider the whole milestone first. Give Savi the largest coherent playable outcome she can reasonably build and verify, including applicable environments, gameplay and scripts, art, UI and feedback, audio, controls, multiplayer, persistence, integration, initial checks, routine debugging and reporting. Split only when dependencies, integration risk, platform or prompt limits, independent complex systems, demonstrated delivery problems or an intervening creator decision justify it. Record the order and prepare only the next actionable package unless the creator requests more.

Give the creator one concise, copy-ready prompt per package. For milestone work, use the active criteria and linked design sections. Include the world or scene context, intended player experience, essential requirements, relevant existing systems, integration names and interfaces, constraints, scope boundaries and observable acceptance checks. Label proposed names so Savi can tell which objects exist. Delegate routine implementation choices and use pseudocode or detailed object structures only when a real constraint calls for them. Use the shared report below for routine handoffs.

### Use resources Savi can access

Savi works in her Spawn development environment. Ask her to inspect the current game and use her available engine references and native tools. Codex's `AGENTS.md`, private `.spawn/` notes, GDDs, roadmaps, local checkouts and paths, Git tools, external sites and attachments may be unavailable to Savi. Keep applicable instructions binding on Codex. Extract the requirements, interfaces and constraints Savi needs into the prompt itself. Reference shared documents or attachments only when Savi's access is established or the prompt provides an adequate fallback. Treat differences in file visibility and revisions as possible and use the tracked note or chat fallback below.

For a plausible deeper pass, follow [Lock In recommendation and accounting](savi-lock-in.md#recommend-a-lock-in) when rendering the prompt. Standard and deeper assignments both use the same handoff format.

### Repair demonstrated gaps

Return suitable repairs to Savi first. Batch related verified defects and include the intended and observed behaviour, concise evidence, the required correction, constraints that preserve working functionality, and focused acceptance checks. Reuse context Savi can access and repeat original requirements only when they help the repair. Use a new attempt ID linked to the prior handoff and keep the milestone baseline and relevant verified evidence.

Switch to Codex diagnosis when prior attempts demonstrate a recurring failure, Savi lacks a necessary capability, the issue needs architecture or precise repository investigation, or the creator assigns it to Codex. Let the failure evidence and likely efficiency guide escalation. Direct implementation and delivery follow the creator's scope and the [Git workflow](spawn-development.md#implement-and-deliver).

## Shared handoff note

Use a short ID unique within the game, such as `belt-01`. Keep it stable for the same brief. If scope or expected output materially changes, issue a new ID and link it to the prior handoff. Use the existing tracked handoff file where available, otherwise prefer `SPAWN_HANDOFF.md` at the game root if the world permits project notes. For offline drafting state the fallback. Keep the note out of runtime assets and player data.

Include this request in the actual Savi prompt, substituting the ID and path. Ask for one note in the normal save, with no extra push just for documentation.

```text
With the final changes, update <note-path> in the game project. Keep the
entry short, replace only this handoff's entry and preserve other open work.
If you control the commit message, include [<handoff-id>] and the outcome.
If project notes are unsupported, return the same details in chat instead.

SPAWN RETURN <handoff-id> · complete / partial / blocked
Changed and why — paths, object IDs, interfaces and relevant values
Checked — actual Player Mode results, staged or time-skipped checks, untested cases
Open — remaining work, deviations and next owner
Revision — starting revision and any known saved revision
```

## Transfer and resume

Spawn's documented agent interface provides no private Savi chat endpoint. The creator normally pastes the prompt and assigned references into the private Savi chat for the selected world. Treat room chat and DMs as different surfaces. Only record a prompt as sent when there is evidence of transfer or the creator confirms sending it. [Spawn agent guide](https://www.spawn.co/llms.txt)

For work that spans chats, keep the active handoff in [private project state](project-memory.md#keep-a-compact-record). Record its ID, target, baseline, transfer status, acceptance checks or their location, shared note path and next dependent action. Keep Savi's detailed implementation report in the tracked handoff note. Update the private checkpoint at authorised transitions or give the creator a compact carry-forward record when writing is out of scope.

A user saying Savi finished is enough to start checking. Look for the note on the saved game revision before asking for a pasted report. Follow [verification](verification.md). When Codex finishes an authorised change, update the same entry with its own contribution, evidence and next owner. For read-only reviews keep the record in the reply. Resume on a supported creator interaction.
