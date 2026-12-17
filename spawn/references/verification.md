# Verification and handoff resumption

## Resolve the pending work

Match the completion signal by handoff ID or current context in [private project state](project-memory.md#choose-what-to-read) or the existing plan. Read the matching active or resolved entry, world, Git ref if present, baseline, note path, previous review and relevant acceptance checks. When one handoff clearly matches, proceed with the read-only fetch without asking for a checkout, copied note or report. If memory is incomplete, use the current request and relevant shared note or Git evidence for the identified world. Apply the [resumption rules](milestone-progression.md#continue-at-the-checkpoint) for repeated or ambiguous signals.

## Read the saved change first

1. Use the [world access check](spawn-development.md#world-access-check) to resolve the game, remote and ref, then [open or create the game checkout](spawn-development.md#open-or-create-the-game-checkout). Follow the [shared fetch steps](spawn-development.md#fetch-the-verified-git-ref), including the approval retry and cached-evidence fallback. Use the resolved commit ID for the review and apply the [memory freshness rules](project-memory.md#check-authority-and-freshness) to prior findings. If the same revision already covered the requested checks, reuse those findings and flag any expected save still missing.
2. Read the applicable game instructions and matching tracked handoff entry at the saved commit, for example `git show <saved>:SPAWN_HANDOFF.md`. Check ID, scope and freshness. If the note is absent, continue with relevant Git evidence. For a new review, when the baseline is an ancestor, use `git log --oneline <base>..<saved>` and `git diff --name-status <base> <saved>` to narrow inspection to relevant changes and bindings.
3. If Savi tested an older revision, or prior independent findings exist, check ancestry and compare that revision with the saved commit. Evaluate changes to the affected scripts, configuration, scene and bindings, and other dependencies of the check. A later note-only save can leave findings applicable. When implementation inputs change materially, revalidate the affected criteria. Record the saved hash, note path and tested or previously verified revision with evidence scope.
4. If history diverged, the baseline is missing or the project uses snapshots, inspect the affected saved state before carrying findings forward. Report any uncertainty about attribution or version coverage. Ask for a missing Savi detail only when it blocks progress.

## Limit runtime work

For routine reviews, stop once the requested questions are answered. Honour manual playtesting. If behaviour remains material and testing is authorised, prefer a focused state assertion or log. On supported Spawn 7 worlds use isolated `spawn play` for the applicable build or `spawn preview` for local checkout work. Verify which revision each actually exercises. Shared `--room dev` needs explicit scope. For an unresolved visual question reuse a capture or request one targeted engine frame such as `spawn look` where supported. Open a browser only on request or when a necessary check cannot be answered more cheaply. Never use it to automate private Savi chat.

## Check acceptance and act

- Map each relevant criterion to the saved implementation and its evidence. Follow the actual objects, bindings, state keys and interfaces, especially those a dependent task needs. Use targeted schema, syntax, project or runtime checks as appropriate. A completion report is a review signal. Syntax establishes parsing, and a Git diff establishes changes within its scope.
- Label independent findings, Savi-reported runtime results, staged or simulated checks, creator-verified gameplay, and missing evidence. Keep runtime, device and creator acceptance open where their required evidence is missing. Report the revision or snapshot, scope and outstanding checks, including any cached fallback.
- When implementation falls short, use [focused repairs](savi-collaboration.md#repair-demonstrated-gaps) within scope. Check whether a dependent change is already present before implementing or assigning it. For ongoing work, follow [checkpoint continuation](milestone-progression.md#continue-at-the-checkpoint) when authorised. For bounded requests, return the requested review or work and stop.
