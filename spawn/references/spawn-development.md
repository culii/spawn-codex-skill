# Spawn development

## Establish the work surface

For local work, anchor the task to the intended checkout and inspect its applicable `AGENTS.md`, current revision, working tree, and relevant entry points. Preserve existing user edits and use the project's engine and patterns. Concept work can start from a brief alone. For remote work, bind the intended world ID or address, Git URL and ref, and current account's access using the checkout or Spawn's authorised account and access information. Check these again when the target changes or before remote writes if the state may have changed.

Spawn supports browser multiplayer games. Current Git-backed worlds use the repository as the editable game tree. Spawn's guide describes a Tome layout with YAML object rows and JavaScript for behaviours and HUD, identifies Spawn 7 projects by their engine core, and mentions a legacy document lane on older worlds. Use the world's own instructions and engine docs to resolve file layouts, schema, and API contracts. Read only the relevant sections of `api-reference.md` where supplied, or the authenticated world docs endpoint. Savi's in-world tool names belong to her environment. Use the matching supported Git, HTTP, or browser capability available to Codex. [Spawn agent guide](https://www.spawn.co/llms.txt)

## Implement and deliver

- Trace the behaviour from object or scene to script, game state, and player feedback as applicable. Reuse existing input, time, randomness, state, and multiplayer conventions. Check save compatibility when changing persisted state and reset behaviour when changing a round or scene.
- Edit the authorised checkout and run the project's targeted validation. When a runtime is available and authorised, check the affected player flow and relevant script errors. For follow-up verification, use [verification](verification.md).
- Keep local work local unless authorised to deliver. For a push, verify the intended world, remote, exact ref, incoming changes, and what that ref serves. Spawn documents that pushes to `main` can propagate to open rooms on `main`. A preview URL or branch label alone does not prove isolation. Confirm a safe target before private-dev delivery. Preserve concurrent changes and resolve a rejected push against the updated base before retrying. Check the resulting revision and remote verdict if you push.
- Public publication is a separate Spawn operation and requires separate authorisation. Use existing authorised access. Linking accounts, requesting build access, creating worlds, and uploading assets are separate external actions. Keep credentials in supported secret storage or the environment, out of prompts, notes, and commits.

Spawn documents world and build access, Git updates, asset uploads, and authenticated room inspection. Room inspection depends on access and, for some checks, an active room. Use the project and current contract to select the relevant tools. [Spawn agent guide](https://www.spawn.co/llms.txt) · [Spawn OpenAPI contract](https://www.spawn.co/openapi.json)
