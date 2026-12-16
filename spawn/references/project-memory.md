# Persistent project memory

## Locate the game's notes

Start with the creator's selected project and current chat context. In a fresh chat, use the active workspace and the game's canonical Spawn address or world ID to bind notes to the world. Use a matching checkout's verified remote to corroborate identity when needed. Resolve the world through [Spawn development](spawn-development.md#world-access-check) only when the task requires it. An offline game with no Spawn identity yet can use its dedicated planning workspace and add the verified identity later.

- In a dedicated planning workspace, use `<planning-root>/.spawn/`. A separate game checkout may live at `<planning-root>/.spawn-games/<owner>/<world>/`. Keep private notes outside that checkout. In a shared planning workspace, use `<planning-root>/.spawn/<owner>/<world>/`, with the same verified address components as the checkout. For an unbound concept that needs memory, use an unambiguous project folder until it has a verified address.
- If the active workspace is the game checkout, use its known private planning workspace. Otherwise, use `~/.spawn/projects/<owner>/<world>/` as the private planning root, with notes under its `.spawn/`. From a known nested game checkout, check its enclosing planning workspace first. A separate planning workspace with no detectable relationship can be reopened directly or identified by the creator.
- Reuse an established location and compatible private docs in the selected planning workspace, including a current plan or decision log. Link to detail where it already lives. If a workspace grows to host multiple games, use scoped folders for new games and reuse legacy root notes only for their explicitly identified game. Resolve competing locations or ambiguous worlds before writing. Continue any work that can proceed independently.

Derive paths from validated directory components and check resolved destinations, including symlinks and junctions. Keep private files outside every Spawn delivery checkout. For a planning root in a separate Git repository, keep private paths out of staging. When authorised to initialise storage, prefer a narrow root-relative rule in that repository's local Git excludes and verify it with `git check-ignore`. If the intended private location is tracked or cannot be isolated, use the home-directory fallback when it is safe, or another established private planning root. Check that fallback on resumption and leave existing files alone. Never automatically commit or push private notes.

## Choose what to read

Reuse still-applicable context from this chat. Look up direct paths and search by heading, system or handoff ID. Treat a missing file as a cue to use the smallest relevant existing source and continue.

| Request | Starting context |
| --- | --- |
| Standalone concept or one-off offline prompt | Supplied brief |
| Existing game design | Relevant stable facts and decision headings |
| Resume development | Current milestone and active tasks in state, plus essential project facts |
| Savi has finished | Matching active handoff, linked acceptance checks and targeted saved Git evidence |
| Specific bug | Affected state and implementation |
| GDD milestone | Current milestone and applicable GDD sections |
| Progress summary | Recorded state with its verification scope, refreshed when requested or needed for accuracy |

Read the relevant slice before expanding to supporting docs or code. Avoid loading the full GDD, source tree, handoff history or decision log as routine setup.

## Keep a compact record

Initialise memory when explicitly requested or when a useful development checkpoint is reached and project-local writing is in scope. Start existing games from relevant docs, known chat context and verified evidence. Establish notes progressively for new games. Create only files that help now and leave unknown facts open.

- **PROJECT.md** holds stable facts. Include the game and canonical world, checkout and verified credential-free Git target, engine and tooling, core loop, architecture, document pointers and creator preferences where known. Update when these facts change. Aim for roughly 300–500 words when warranted.
- **STATE.md** holds the current position. Use headings for the milestone and active tasks, with stable task or handoff IDs. Capture expected outcomes, dependencies, blockers, creator playtesting and the next action and owner. Include the baseline where available and the last verified revision or snapshot with scope and evidence. For Savi work keep the note path, transfer status and links to the brief or acceptance checks. Keep detailed implementation reports in the shared tracked handoff note. Aim for roughly 200–400 words for routine projects.
- **DECISIONS.md** holds lasting design or technical choices. Use a searchable heading per decision, such as `## Round reset — restore pickups from scene defaults`. Record the choice, rationale, affected systems, useful references and any superseding decision. Read only matching entries and their relevant successors.

Update at meaningful transitions such as an agreed milestone, prepared or confirmed transfer, verified handoff, consequential choice, implementation checkpoint, issue resolution or creator playtest result. Batch related changes and consolidate obsolete state. Preserve active work, including tasks owned by other workers. A prepared prompt stays prepared until transfer is confirmed by the creator or other evidence. Track transfer separately from reported completion and independent verification.

Before editing, reread the current relevant sections and compare with what the chat used. Apply a focused patch against current text and verify the edited sections. If the patch conflicts or someone updated the same task, reread and reconcile using the latest evidence. Where the conflict cannot be resolved, preserve the newer entry and put the unresolved finding in the reply. Keep each file readable on its own if an update stops partway through.

Honour read-only, planning-only and prompt-only scope. Update notes during planning or prompt work only when writing private project notes is within that scope. If writing is unavailable and continuity matters, provide a short carry-forward checkpoint with the target, current task or handoff ID, status, evidence and next owner. Keep secrets, temporary sign-in links and unnecessary conversation text out of all notes.

## Check authority and freshness

Game source and observable behaviour establish implementation. The GDD establishes design intent. Savi's shared note records reported results. Project memory supplies stable context, the last recorded development position and relevant decision rationale. Current creator instructions govern scope, assignments and authority for external actions.

Treat memory as potentially stale. Reuse prior findings for the same target and revision within their recorded scope when relevant inputs are unchanged. Check affected working-tree changes for local work. For saved-world reviews, follow the [verified fetch](spawn-development.md#fetch-the-verified-git-ref) to establish remote freshness and label any cached fallback. If the revision changed, compare the recorded revision to the current one and inspect only changed evidence relevant to the task, including affected bindings and dependencies. If a comparison is unavailable, inspect the current evidence needed for the task. Distinguish confirmed, reported, proposed and unresolved details. Reconcile contradictions in memory when writing is authorised.
