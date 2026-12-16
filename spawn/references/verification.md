# Verification and handoff resumption

## Resolve the pending work

Match the completion signal to the active handoff in [private project state](project-memory.md#choose-what-to-read) or the existing plan. Extract its ID, world, Git ref if present, baseline, note path and relevant acceptance checks. When one handoff clearly matches, proceed with the read-only fetch without asking for a checkout, copied note or report. If memory is incomplete, use the current request and relevant shared note or Git evidence for the identified world. If several match and the choice affects the work, ask which one. Authorisation comes from the creator.

## Read the saved change first

1. Use the [world access check](spawn-development.md#world-access-check) to resolve the game, remote and ref, then [open or create the game checkout](spawn-development.md#open-or-create-the-game-checkout). Follow the [shared fetch steps](spawn-development.md#fetch-the-verified-git-ref), including the approval retry and cached-evidence fallback. Use the resolved commit ID for the review and apply the [memory freshness rules](project-memory.md#check-authority-and-freshness) to prior findings. If the same revision already covered the requested checks, reuse those findings and flag any expected save still missing.
2. Read the applicable game instructions and matching tracked handoff entry at the saved commit, for example `git show <saved>:SPAWN_HANDOFF.md`. Check ID, scope and freshness. If the handoff names a commit behind the tip, verify its ancestry and inspect relevant subsequent changes for reversions or overwrites. Record the verified saved commit hash alongside the handoff note path in the checkpoint or review reply. If the note is absent, continue with relevant Git evidence. If the recorded baseline is available and is an ancestor, inspect `git log --oneline <base>..<saved>` and `git diff --name-status <base> <saved>` before reading targeted diffs and bindings.
3. If history diverged, the baseline is missing or the project uses snapshots, inspect the saved state at the reviewed commit and state what you can establish about the outcome and what you cannot attribute to the handoff. Ask for a missing Savi detail only if it blocks the next action. Separate reported Player Mode results, staged tests, independent checks and untested behaviour.

## Limit runtime work

For routine reviews, stop once the requested questions are answered. Honour manual playtesting. If behaviour remains material and testing is authorised, prefer a focused state assertion or log. On supported Spawn 7 worlds use isolated `spawn play` for the applicable build or `spawn preview` for local checkout work. Verify which revision each actually exercises. Shared `--room dev` needs explicit scope. For an unresolved visual question reuse a capture or request one targeted engine frame such as `spawn look` where supported. Open a browser only on request or when a necessary check cannot be answered more cheaply. Never use it to automate private Savi chat.

## Check acceptance and act

- Map required outcomes to concrete paths, object identities, script bindings, state keys, or interfaces. Check the actual interface needed by a dependent task. Run targeted schema, syntax, or project checks where available.
- Limit claims to available evidence. A Git diff alone cannot prove Savi's authorship or gameplay quality.
- If evidence is stale or inaccessible, report the missing evidence and keep affected dependencies pending. If evidence shows partial delivery, describe the gaps and prepare a repair prompt for those gaps only when useful. Give a new attempt its own ID and retain the original baseline for the overall outcome.
- When the prerequisite is verified, check whether the dependent change is already present. Implement the remaining authorised work, run its checks and update private state when writing is in scope. On repeated completion, use the checkpoint and current state to avoid duplicate edits. Recheck affected conditions only when evidence has changed.
- Report what was checked, against which revision or snapshot, and any outstanding runtime or creator checks. Keep local and delivered status accurate even when all locally available checks pass.
- For milestone work, use the [roadmap criteria and completion rules](game-design.md#resume-and-maintain-a-milestone) to update the affected entry and checkpoint when authorised.
