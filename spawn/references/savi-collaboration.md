# Savi collaboration

## Assign and prepare

Keep each worker's explicit scope. Order dependent work by the interface it needs. Codex can handle independent local work while waiting for a Savi deliverable. When both workers could edit the same files or objects, define who owns them for the current milestone and refresh evidence before integrating.

Give the creator a copy-ready prompt per coherent change. Include the world or scene context, the player-visible outcome, the assigned work, exact names or interfaces when integration depends on them, constraints, and a few observable completion checks. Mark proposed names as proposed and distinguish them from current objects. For multiple prompts, state their order and attach only the references assigned to each. Consult the current editor constraints if prompt size or attachments affect the handoff.

Use a short ID unique within the game, such as `belt-01`. Keep it stable for the same brief. Include it in the prompt and ask for one short report after the final prompt. If scope or expected output materially changes, issue a new ID and link it to the prior handoff where relevant.

```text
SPAWN RETURN <handoff-id>
Status: complete / partial / blocked
Changes by prompt: changed files, object names or IDs, and interfaces
Checks and results:
Remaining work or deviations:
Integration notes and saved revision if available:
```

## Transfer and resume

Spawn's documented agent interface provides no private Savi chat endpoint. The creator normally pastes the prompt and assigned references into the private Savi chat for the selected world. Treat room chat and DMs as different surfaces. Only record a prompt as sent when there is evidence of transfer or the creator confirms sending it. [Spawn agent guide](https://www.spawn.co/llms.txt)

For work that spans turns, use an existing game-local notes file or, when useful and permitted, a compact checkpoint in the game's docs. Record the handoff ID, target and baseline revision or snapshot, requested outcomes, expected interfaces, transfer status, and next dependent action. Record the revision and checks that support completion when known. Keep credentials and unnecessary chat text out of the record. If you cannot write there, give the creator a short checkpoint they can carry forward.

A user saying Savi finished is enough to start checking. A pasted report is optional and serves as evidence about where to look. Follow [verification](verification.md) to decide whether to integrate, wait for accessible evidence, or prepare a focused repair. The skill resumes when invoked. Any ongoing monitoring needs separately authorised tooling.
