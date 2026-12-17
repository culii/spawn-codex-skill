# Persistent project memory

## Locate the game's notes

Start with the creator's selected project and current chat context. In a fresh chat, use the active workspace and the game's canonical Spawn address or world ID to bind notes to the world. Use a matching checkout's verified remote to corroborate identity when needed. Resolve the world through [Spawn development](spawn-development.md#world-access-check) only when the task requires it. An offline game with no Spawn identity yet can use its dedicated planning workspace and add the verified identity later.

- In a dedicated planning workspace, use `<planning-root>/.spawn/`. A separate game checkout may live at `<planning-root>/.spawn-games/<owner>/<world>/`. Keep private notes outside that checkout. In a shared planning workspace, use `<planning-root>/.spawn/<owner>/<world>/`, with the same verified address components as the checkout. For an unbound concept that needs memory, use an unambiguous project folder until it has a verified address.
- If the active workspace is the game checkout, use its known private planning workspace. Otherwise, use `~/.spawn/projects/<owner>/<world>/` as the private planning root, with notes under its `.spawn/`. From a known nested game checkout, check its enclosing planning workspace first. A separate planning workspace with no detectable relationship can be reopened directly or identified by the creator.
- Reuse an established location and compatible private docs in the selected planning workspace, including a current plan or decision log. Link to detail where it already lives. If a workspace grows to host multiple games, use scoped folders for new games and reuse legacy root notes only for their explicitly identified game. Resolve competing locations or ambiguous worlds before writing. Continue any work that can proceed independently.

For each unbound game, use its distinct planning root or a stable local project identifier in a shared workspace. Resolve notes by that identity or the verified world, even when multiple display names are Untitled. Link the verified world identity to the existing project when it connects and keep the established paths. A display name or a rename alone cannot identify a world.

Derive paths from validated directory components and check resolved destinations, including symlinks and junctions. Keep private files outside every Spawn delivery checkout. For a planning root in a separate Git repository, keep private paths out of staging. When authorised to initialise storage, prefer a narrow root-relative rule in that repository's local Git excludes and verify it with `git check-ignore`. If the intended private location is tracked or cannot be isolated, use the home-directory fallback when it is safe, or another established private planning root. Check that fallback on resumption and leave existing files alone. Never automatically commit or push private notes.

## Choose what to read

Start with the matching row and reuse context already established in this chat. Honour applicable `AGENTS.md` requirements. If a memory file is missing, use the smallest relevant existing source.

| Request | Starting context |
| --- | --- |
| Standalone concept or one-off offline prompt | Supplied brief |
| Progress enquiry | Relevant `STATE.md` entry and its recorded verification scope |
| World connection or invitation | Relevant `STATE.md` connection checkpoint and `PROJECT.md` world, agent and checkout facts |
| Resume development or determine the next step | Active checkpoint in `STATE.md`, essential facts from `PROJECT.md` as needed, and [milestone progression](milestone-progression.md) for mandate, eligibility and remaining acceptance |
| Brainstorm for an existing game | Relevant `PROJECT.md` facts and applicable `DECISIONS.md` headings and entries. Consult specific gameplay or challenge sections as needed to avoid duplicating existing content or conflicting with established design |
| Design question | Matching design decisions and relevant linked documentation sections as needed |
| Savi has finished | Matching active checkpoint, relevant acceptance checks and [targeted saved Git evidence](verification.md#read-the-saved-change-first) |
| Implementation or bug fix | Applicable project instructions, relevant architecture, affected source files and any task state that governs the work |
| GDD planning | Supplied concept or design for initial planning. For continuation, start with `STATE.md` and follow the [milestone retrieval path](game-design.md#resume-and-maintain-a-milestone) |

Stop retrieving and proceed once the available context reliably answers the request and covers required checks. Expand only to resolve a specific missing fact, ambiguity, dependency or verification requirement. Use direct paths and search by heading, system or handoff ID. Open only the sections needed, especially when memory already covers the rest.

When resuming or recommending next steps, carry forward applicable creator decisions, including pauses, deferrals, rejected ideas, manual responsibilities and approval dependencies. If the current entry references a decision or leaves authority unclear, consult the relevant decision entry. Acknowledge any relevant hold and its recorded resumption condition. Work can remain outstanding while it is on hold. Resume or recommend it as an immediate next action only when the hold has been lifted for that scope. Apply later explicit creator instructions that change the decision.

## Keep a compact record

Initialise memory when explicitly requested or when a useful development checkpoint is reached and project-local writing is in scope. Start existing games from relevant docs, known chat context and verified evidence. Establish notes progressively for new games. Create only files that help now and leave unknown facts open.

- **PROJECT.md** holds stable facts. Include the display name, creator confirmation or provisional status, and any outstanding [naming question](game-design.md#establish-the-game-name). Keep the local project identity or canonical world, checkout and verified credential-free Git target, engine and tooling, core loop, architecture, pointers to the GDD and roadmap if present, and creator preferences where known. Update when these facts change. Aim for roughly 300–500 words when warranted.
- **STATE.md** holds the current position. Use headings and stable milestone, task or handoff IDs. For ongoing development, record the creator's approved scope and development instruction or its source. Record holds, ownership, manual gates and resumption conditions where applicable. Link to outcomes, dependencies and criteria in the roadmap. Capture outstanding checks and their owners separately from verified prerequisites, plus the next actionable step. For Savi work keep the note path, original baseline where available, transfer and review status, last verified revision or snapshot and evidence scope. Keep a compact resolved handoff marker and linked follow-up ID where useful for replay. Keep detailed reports in the shared tracked note. Aim for roughly 200–400 words for routine projects.
- **DECISIONS.md** holds lasting design or technical choices. Use a searchable heading per decision, such as `## Round reset — restore pickups from scene defaults`. Record the choice, rationale, affected systems, useful references and any superseding decision. Read only matching entries and their relevant successors.

Update at meaningful transitions such as an agreed milestone, prepared or confirmed transfer, verified handoff, consequential choice (including a creator pause or deferral), implementation checkpoint, issue resolution or creator playtest result. Batch related changes. A prepared prompt stays prepared until transfer is confirmed by the creator or other evidence. Track transfer separately from reported completion and independent verification.

For [world connection onboarding](spawn-development.md#world-connection-onboarding), use the existing planning-project identity until the world is verified. Keep invitation requested, deferred or verified access and any remaining checkout work in `STATE.md`, with verification time and evidence where known. Keep the verified world identity, public agent handle, credential-free remote, ref, checkout and engine in `PROJECT.md`, and the initial fetched revision in state. Keep existing design pointers. Save no invitation code, raw invitation text or credential.

Revise the matching entry in place. Reconcile superseded wording throughout the entry and in any affected milestone summary, including the next action, so each reflects the same current position. For example, if the creator defers manual playtesting, replace any superseded language that still treats confirmation or playtesting as the next step. Keep valid historical evidence with its revision and scope. Preserve unrelated active tasks, including work owned by other workers. Keep each fact in its owning file and link to existing detail where needed.

Before editing, reread the current relevant sections and compare with what the chat used. Apply a focused patch against current text and verify the edited sections. If the patch conflicts or someone updated the same task, reread and reconcile using the latest evidence. Where the conflict cannot be resolved, preserve the newer entry and put the unresolved finding in the reply. Keep each file readable on its own if an update stops partway through.

Honour read-only, planning-only and prompt-only scope. Update notes during planning or prompt work only when writing private project notes is within that scope. If writing is unavailable and continuity matters, provide a short carry-forward checkpoint with the target, current task or handoff ID, status, evidence and next owner. Keep secrets, temporary sign-in links and unnecessary conversation text out of all notes.

## Check authority and freshness

Game source and observable behaviour establish implementation. The GDD establishes design intent. Savi's shared note records reported results. Project memory supplies stable context, the last recorded development position and relevant decision rationale. Current creator instructions govern scope, assignments and authority for external actions.

For ordinary progress enquiries and brainstorming, use recorded project knowledge. Check the remote only if the creator asks for current remote verification or freshness materially affects the answer. Describe recorded status as such and identify the revision or scope of fresh verification when performed.

Reuse prior findings for the same target and revision within their recorded scope when relevant inputs are unchanged. Check affected working-tree changes for local work. For saved-world reviews, including Savi completion, follow the [verified fetch](spawn-development.md#fetch-the-verified-git-ref) and label any cached fallback. Follow the [implementation and delivery workflow](spawn-development.md#implement-and-deliver) for required Git and validation checks. If the revision changed, compare it to the recorded revision and inspect changed evidence relevant to the task, including affected bindings and dependencies. If a comparison is unavailable, inspect the current evidence needed for the task. Distinguish confirmed, reported, proposed and unresolved details. Reconcile contradictions in memory when writing is authorised.
