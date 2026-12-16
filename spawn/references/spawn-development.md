# Spawn development

## World access check

1. Look for a selected world link or `@owner/world`, a game-local checkpoint or an existing checkout with a matching Spawn remote. Avoid displaying credentials in remote URLs. A game title or folder name alone cannot identify the world. Reuse a known target across turns. Resolve conflicting targets before accessing a world.
2. If the target is missing, ask once in the creator-facing reply, outside the Savi prompt. For example, “Before you send this to Savi, can you share the Scrap Swarm game link or @owner/world so I can check access and record the starting revision?” Explain what is still unverified. Continue with any independent deliverables. Respect a declined or deferred connection.
3. When authorised to inspect the world, reuse the existing signed-in agent through the supported client or authenticated read-only `GET /api/agent/v1/me`. Match the intended world, permissions and ref. A public game link identifies the target. Editor access needs separate evidence. For a mixed handoff, capture the starting revision before scene changes where possible. If work already began, label any missing baseline honestly.
4. If the existing agent lacks build access, ask the creator to add its verified `@@handle` via the world's Crew sheet or supply the world's one-time build invite. If an existing linked agent has lost access to its credential, use Spawn's Reconnect flow. For first-time setup, request the world-specific invite only when needed. Never request a durable token in chat. Use the [agent guide](https://www.spawn.co/llms.txt) for current steps.

Report only the next needed action. Avoid repeated setup prompts for the same unresolved request. Connecting for inspection does not authorise creating an account, joining a play session, sending a build request, editing or publishing. Respect the original scope when the creator supplies the target.

## Establish the work surface

For local work, anchor the task to the intended checkout and inspect its applicable `AGENTS.md`, current revision, working tree, and relevant entry points. Preserve existing user edits and use the project's engine and patterns. Concept work can start from a brief alone. For remote work, bind the intended world ID or address, Git URL and ref, and current account's access using the checkout or Spawn's authorised account and access information. Check these again when the target changes or before remote writes if the state may have changed.

Spawn supports browser multiplayer games. Current Git-backed worlds use the repository as the editable game tree. Spawn's guide describes a Tome layout with YAML object rows and JavaScript for behaviours and HUD, identifies Spawn 7 projects by their engine core, and mentions a legacy document lane on older worlds. Use the world's own instructions and engine docs to resolve file layouts, schema, and API contracts. Read only the relevant sections of `api-reference.md` where supplied, or the authenticated world docs endpoint. Savi's in-world tool names belong to her environment. Use the matching supported Git, HTTP, or browser capability available to Codex. [Spawn agent guide](https://www.spawn.co/llms.txt)

## Implement and deliver

- Trace the behaviour from object or scene to script, game state, and player feedback as applicable. Reuse existing input, time, randomness, state, and multiplayer conventions. Check save compatibility when changing persisted state and reset behaviour when changing a round or scene.
- Edit the authorised checkout and run the project's targeted validation. When a runtime is available and authorised, check the affected player flow and relevant script errors. For follow-up verification, use [verification](verification.md).
- Keep local work local unless authorised to deliver. For a push, verify the intended world, remote, exact ref, incoming changes, and what that ref serves. Spawn documents that pushes to `main` can propagate to open rooms on `main`. A preview URL or branch label alone does not prove isolation. Confirm a safe target before private-dev delivery. Preserve concurrent changes and resolve a rejected push against the updated base before retrying. Check the resulting revision and remote verdict if you push.
- Public publication is a separate Spawn operation and requires separate authorisation. Use existing authorised access. Linking accounts, requesting build access, creating worlds, and uploading assets are separate external actions. Keep credentials in supported secret storage or the environment, out of prompts, notes, and commits.

Spawn documents world and build access, Git updates, asset uploads, and authenticated room inspection. Room inspection depends on access and, for some checks, an active room. Use the project and current contract to select the relevant tools. [Spawn agent guide](https://www.spawn.co/llms.txt) · [Spawn OpenAPI contract](https://www.spawn.co/openapi.json)
