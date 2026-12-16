# Savi collaboration

## Assign and prepare

Keep each worker's explicit scope. Order dependent work by the interface it needs. Codex can handle independent local work while waiting for a Savi deliverable. When both workers could edit the same files or objects, define who owns them for the current milestone and refresh evidence before integrating.

By default, hand Savi a complete outcome from scene through gameplay, persistence, interface, integration and relevant checks. Include only the pieces that apply. Keep Codex's role to concise direction and evidence review unless assigned more. When Savi can fix a gap, return a targeted repair prompt. Avoid redoing Savi's checks if the evidence already answers the question. Reuse existing captures. Generate new references only when requested or needed for a specific design decision.

Give the creator a copy-ready prompt per coherent change. For milestone work, use the [active milestone and linked design sections](game-design.md#resume-and-maintain-a-milestone). Include the world or scene context, the player-visible outcome, the assigned work, exact names or interfaces when integration depends on them, constraints, and a few observable completion checks. Mark proposed names as proposed and distinguish them from current objects. Delegate routine implementation choices to Savi. For multiple prompts, state their order and attach only the references assigned to each. Consult the current editor constraints if prompt size or attachments affect the handoff.

For a plausible deeper pass, check [Lock In recommendation and accounting](savi-lock-in.md#recommend-a-lock-in) before adding `/lock-in`. Use the same handoff ID and shared note request. A saved change or ordinary completion signal establishes neither activation nor consumption.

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

A user saying Savi finished is enough to start checking. Look for the note on the saved game revision before asking for a pasted report. Follow [verification](verification.md). When Codex finishes an authorised change, update the same entry with its own contribution, evidence and next owner. For read-only reviews keep the record in the reply. The skill resumes when invoked. Any ongoing monitoring needs separately authorised tooling.
