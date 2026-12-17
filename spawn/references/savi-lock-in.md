# Savi Lock In resource memory

## Platform evidence

Spawn describes Lock In as a deeper pass on one build. In private Savi chat, `/lock-in` with the task requests a plan. The creator reviews it and presses **Lock In** to start. Spawn's FAQ gives general daily guidance. In the creator's observed Spawn Fuel interface, the remaining count is displayed and a reset countdown becomes visible at zero. Use the creator's current report from Spawn Fuel as balance and countdown evidence. Maximum allowance, account-wide scope, rollover and replenishment remain unconfirmed for the observed allowance. The documented agent interface offers no Lock In balance or activation endpoint. [Spawn FAQ](https://www.spawn.co/about#what-is-lock-in), [Spawn agent guide](https://www.spawn.co/llms.txt)

## Onboard during development

When first setting up an ongoing game development project, or when Lock In becomes relevant, use current chat evidence and check for an applicable private record. Relevant work includes creator updates, a handoff with a Lock In signal or a candidate for a materially useful deeper pass. Skip the check for standalone questions, casual brainstorming, ordinary progress, routine Savi tasks and unrelated work.

Reuse a compatible private record or prefer `~/.spawn/SAVI.md`, resolved in the creator's home outside game, planning and skill repositories. For a confirmed account-wide allowance, use a single account entry across all its worlds. If several accounts or other verified scopes are in use, use separate entries keyed by the applicable stable non-secret identity. A world owner can differ from the account using Savi. Until scope is known, retain an observation with its account or world context and avoid applying it to another project. Resolve ambiguous account or scope only when it affects the work.

If no applicable confirmed balance exists, ask once during the current work: “How many Lock Ins does Spawn Fuel show you have left?” Accept a count already supplied in conversation and save it as the starting snapshot. An applicable balance of zero counts as confirmed. Handle expired balances through the refresh step below. Continue planning and other authorised work immediately while the question is open. A dedicated setup prompt is unnecessary.

Persist the question and its status in the applicable entry when writing is in scope, even before a balance is known. Record asked, declined or deferred as appropriate. An unanswered question stays asked across chats. Resume onboarding when the creator reopens it, supplies the balance or reaches a resumption condition they gave. For unbound projects use the known planning-project identity until it can be linked to the world. If writing is out of scope, carry the question status in the chat checkpoint. Store only evidence needed for decisions, with no credentials or sensitive account data.

## Keep the record compact

Use ordinary Markdown and reuse equivalent fields in existing notes. Omit unknown fields or label them unknown.

- **Scope and rules.** Account or other verified scope, total allowance, applicable timezone, next reset and confirmed recurrence or replenishment rule. Keep source and confidence when they differ by fact.
- **Availability.** Latest confirmed balance or availability, its observation time, confirmation time if different, source and confidence. Note explicitly included uses or the period it covers when known. Keep any locally calculated balance or uncertainty labelled and tied to that evidence. Mark expired balances as historical.
- **Questions.** Record onboarding status and any once-per-depletion countdown or once-per-expiry refresh request. Link the latter questions to the depletion or expiry they concern.
- **Pending.** World and handoff attempt ID, and facts such as recommended, provisionally allocated or prompt prepared. Preparation and allocation can coexist. Mark cancellations or unused attempts when established. A pending allocation is a planning commitment.
- **Confirmed uses.** Recent dated use keys, quantities and evidence, with any balance observation that already includes them. Keep older reconciled keys as compact markers if a repeat could otherwise be counted again. Keep unrelated pending entries across projects and reset boundaries until their status is known.

## Reconcile a report or confirmation

1. Reread the current scoped record immediately before editing. Merge the new evidence with intervening updates and preserve unrelated entries. Use an edit that checks the expected current text, with the balance and its use entry updated together. Verify the result. If the record changed, retry from the fresh contents with the same use key. If conflicting evidence or concurrent changes leave availability uncertain, preserve both relevant facts, label the uncertainty and seek confirmation only if consequential.
2. Bind each reported use to the canonical world (prefer a stable world ID) and the existing handoff attempt ID. Use a new linked attempt ID for a distinct activation, or a reliable activation identifier if the same handoff is reused. Recover an existing key before adding a use. Repeated completion or consumption reports for the same key leave the count unchanged. If the attempt is ambiguous, retain the report without counting it again until it can be resolved.
3. Record confirmed consumption only on reliable evidence of actual use, such as the creator saying they used Lock In for that attempt or a supported platform receipt. Recommendations, plans, prompt preparation or transfer, and ordinary build completion leave the balance intact. Cancellation or a failed build does not imply a credit. Record refunds or other adjustments only when confirmed.
4. Treat a confirmed remaining count as a snapshot at its observation time. Use the newest applicable authoritative snapshot and apply only confirmed uses that clearly happened after, or are known to be excluded from, that snapshot in the same accounting period. A count reported as after a use already includes it. Log the use and keep the reported count intact, even if the reports arrive separately. A later authoritative count supersedes the local estimate as of its observation and can reflect out-of-band use. Preserve the confirmation history. If inclusion, ordering or the reset boundary cannot be determined, preserve the last confirmed count as historical evidence and mark current availability uncertain. A use with no usable starting count still gets recorded and leaves the balance unknown.

## Capture the countdown at zero

After reconciling a use, if a confirmed debit from a usable balance brings it to zero, ask what countdown Spawn Fuel shows. Do the same if the first or refreshed count confirms zero. Ask once for that depletion, including across chats. Repeated use reports and repeated zero observations in the same depletion leave the question status unchanged. A positive balance needs no countdown question. If the creator volunteers countdown evidence, preserve it with its context.

Add the displayed duration to the time the creator observed it, using an offset-aware time and elapsed duration. For a reading described as current, use the report time and label it accordingly. Persist the observation time, displayed duration, time zone or UTC offset, and estimated reset timestamp. For example, observing `2h 15m` at `2026-12-16T22:30:00Z` gives `2026-12-17T00:45:00Z`. Keep the estimate at the precision of the display. If an older reading lacks an observation time, retain the evidence without inventing a timestamp. Retain explicit dates and timezones when supplied.

## Reconcile after the expected reset

On the next relevant invocation, if the reset timestamp has been reached or the creator confirms a reset, mark the previous period's balance expired and treat current availability as unknown until refreshed. Preserve its snapshot and use keys for reconciliation. A fresh applicable count observed after the reset supersedes the expired balance, closes the outstanding question and retires the old countdown as historical evidence. A positive Fuel reading after depletion can also resolve that depletion before its estimated deadline. If no fresh count exists, ask once for the updated Spawn Fuel count when availability matters. Continue other work, and honour unanswered, declined or deferred requests for the same expiry.

A countdown estimates reset timing. It supplies no replenishment amount or maximum allowance. Where independently confirmed rules and timing support a projection, keep it labelled expected pending a fresh count. Evaluate on relevant invocations, with no polling or scheduled work.

## Recommend a Lock In

Favour a deeper pass for a substantial first playable prototype, difficult multiplayer integration, interconnected mechanics, major progression or persistence, a large coherent package, or recurring failures a deeper pass could resolve. For small balance or UI changes, minor content, ordinary corrections or simple mechanics, use a standard Savi prompt. Weigh expected correction cycles saved against competing allocations, likely upcoming milestones, balance freshness and time until reset. Account-wide allocations affect recommendations across games. Avoid treating an expected or stale estimate as confirmed availability.

When recommending Lock In and the applicable balance supports the allocation, put `/lock-in` at the very start of the single copy-ready prompt, followed by the task and the [Savi handoff request](savi-collaboration.md#shared-handoff-note). Put the brief reason and any useful balance or reset information outside the prompt. The creator can paste it as supplied, review Savi's plan and decide whether to activate.

If current availability is unknown and matters, use the [balance question](#onboard-during-development) or [expiry refresh](#reconcile-after-the-expected-reset) as applicable and continue preparing the task. Give one usable standard prompt or a conditional recommendation, without duplicating the brief or presenting availability as confirmed. At zero, assign suitable standard work while the reset is pending. Keep ordinary standard assignments free of resource discussion unless a question or update is due. Only confirmed use affects accounting.
