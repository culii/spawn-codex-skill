# Savi Lock In resource memory

## Platform evidence

Spawn describes Lock In as a deeper pass on one build. In private Savi chat, `/lock-in` with the task requests a plan. The creator reviews it and presses **Lock In** to start. Spawn's FAQ advertises one per day. This is general guidance, with no verified account balance, scope, reset time or timezone, rollover rule, or charge and refund details for failed or cancelled attempts. Use the selected account's current Savi or UI evidence, including details relayed by the creator, for those facts. The documented agent interface offers no Lock In balance or activation endpoint. [Spawn FAQ](https://www.spawn.co/about#what-is-lock-in), [Spawn agent guide](https://www.spawn.co/llms.txt)

## Locate and initialise when relevant

Use current chat evidence first. Read the applicable private record when the creator asks about or updates Lock In, for a handoff with a specific Lock In signal, or when a deeper pass could materially improve the assignment. Skip the record for basic brainstorming, ordinary progress, simple local inspection and routine Savi tasks.

Reuse a compatible private record or prefer `~/.spawn/SAVI.md`, resolved in the creator's home outside game, planning and skill repositories. For a confirmed account-wide allowance, use a single account entry across all its worlds. If several accounts or other verified scopes are in use, use separate entries keyed by the applicable stable non-secret identity. A world owner can differ from the account using Savi. Until scope is known, retain an observation with its account or world context and avoid applying it to another project. Resolve ambiguous account or scope only when it affects the work.

Write in scope, at the first useful update or allocation. If needed for a decision, ask once for remaining availability and reset details in one request, adding a scope question only if relevant. Keep any partial answer and, when writing, note any outstanding request so another chat can avoid repeating it. Unknown stays unknown and ordinary work continues. Record updates from natural conversation, such as a balance seen in Savi, a specific use, or a reset. Store only the evidence needed for decisions, with no credentials or sensitive account data.

## Keep the record compact

Use ordinary Markdown and reuse equivalent fields in existing notes. Omit unknown fields or label them unknown.

- **Scope and rules.** Account or other verified scope, total allowance, applicable timezone, next reset and confirmed recurrence or replenishment rule. Keep source and confidence when they differ by fact.
- **Availability.** Latest confirmed balance or availability, its observation time, confirmation time if different, source and confidence. Note explicitly included uses or the period it covers when known. Keep any locally calculated balance or uncertainty labelled and tied to that evidence.
- **Pending.** World and handoff attempt ID, and facts such as recommended, provisionally allocated or prompt prepared. Preparation and allocation can coexist. Mark cancellations or unused attempts when established. A pending allocation is a planning commitment.
- **Confirmed uses.** Recent dated use keys, quantities and evidence, with any balance observation that already includes them. Keep older reconciled keys as compact markers if a repeat could otherwise be counted again. Keep unrelated pending entries across projects and reset boundaries until their status is known.

## Reconcile a report or confirmation

1. Reread the current scoped record immediately before editing. Merge the new evidence with intervening updates and preserve unrelated entries. Use an edit that checks the expected current text, with the balance and its use entry updated together. Verify the result. If the record changed, retry from the fresh contents with the same use key. If conflicting evidence or concurrent changes leave availability uncertain, preserve both relevant facts, label the uncertainty and seek confirmation only if consequential.
2. Bind each reported use to the canonical world (prefer a stable world ID) and the existing handoff attempt ID. Use a new linked attempt ID for a distinct activation, or a reliable activation identifier if the same handoff is reused. Recover an existing key before adding a use. Repeated completion or consumption reports for the same key leave the count unchanged. If the attempt is ambiguous, retain the report without counting it again until it can be resolved.
3. Record confirmed consumption only on reliable evidence of actual use, such as the creator saying they used Lock In for that attempt or a supported platform receipt. Recommendations, plans, prompt preparation or transfer, and ordinary build completion leave the balance intact. Cancellation or a failed build does not imply a credit. Record refunds or other adjustments only when confirmed.
4. Treat a confirmed remaining count as a snapshot at its observation time. Use the newest applicable authoritative snapshot and apply only confirmed uses that clearly happened after, or are known to be excluded from, that snapshot in the same accounting period. A count reported as after a use already includes it. Log the use and keep the reported count intact, even if the reports arrive separately. A later authoritative count supersedes the local estimate as of its observation and can reflect out-of-band use. Preserve the confirmation history. If inclusion, ordering or the reset boundary cannot be determined, preserve the last confirmed count as historical evidence and mark current availability uncertain. A use with no usable starting count still gets recorded and leaves the balance unknown.

## Evaluate resets on demand

Record explicit dates, times and timezones when supplied. Preserve ambiguous wording such as “Monday” if the date or zone is unclear. Evaluate using the actual time and the applicable zone when the resource matters. Calculate an expected balance only if confirmed timing and replenishment rules make it computable from the known evidence. Apply the documented rule, including any cap, carryover, partial replenishment or rolling window, and confirmed uses the calculation covers. Keep the confirmed snapshot and label the result as expected until refreshed by account evidence.

If the boundary may have passed but the rule or timing is uncertain, or the creator says it reset without a confirmed count or computable rule, retain the old evidence and treat current availability as unknown. Use reminders from Savi relayed by the creator when available. Evaluate on invocation, with no polling or scheduled work.

## Recommend a Lock In

Favour a deeper pass for a substantial first playable prototype, difficult multiplayer integration, interconnected mechanics, major progression or persistence, a large coherent package, or recurring failures a deeper pass could resolve. For small balance or UI changes, minor content, ordinary corrections or simple mechanics, use a standard Savi prompt. Weigh expected correction cycles saved against competing allocations, likely upcoming milestones, balance freshness and time until reset. Account-wide allocations affect recommendations across games. Avoid treating an expected or stale estimate as confirmed availability.

When recommending Lock In, give a brief reason, relevant availability and reset evidence when useful, and one copy-ready prompt prefixed with `/lock-in` on the supported surface. Include the existing [Savi handoff request](savi-collaboration.md#shared-handoff-note). If availability is unknown and it matters, offer a standard prompt or make the Lock In recommendation conditional on what the creator sees in Savi. Keep the creator in control of submission, plan review and activation. Prompt preparation and record updates grant no authority to send or activate.
