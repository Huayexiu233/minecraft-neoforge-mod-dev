# NeoForge Subsystem Guidance

Read only the sections relevant to the current change. Verify API names and signatures against the project's actual dependency sources.

## Menus and Screens

- Reuse a vanilla or original-mod menu/screen when its interaction and layout fit.
- Prefer extension through public hooks over replacing the entire screen.
- Register the server menu type and the client screen factory consistently.
- Keep client factory data aligned with what the server writes.
- Set and validate ownership, distance, block, entity, or life conditions as appropriate.
- Implement `quickMoveStack` when shift-click or inventory-transfer integrations should work.
- Verify slot coordinates and visual alignment against the actual texture or sprite.
- Prevent result slots and temporary containers from duplicating or retaining items.
- Handle empty, full, invalid, and closed states.
- Keep client-only classes out of dedicated-server paths.

## Networking

- Give payloads stable namespaced identities.
- Use bounded, version-aware codecs and validate lengths and values before acting.
- Register networking during the correct initialization phase.
- Validate menu, entity, container, and player identity on the server.
- Treat client messages as intent, never as proof of an authoritative result.
- Handle duplicate, stale, malformed, and out-of-order requests where they can occur.
- Test synchronization after respawn, reopen, reload, and state reconstruction.
- Document ordering assumptions when custom payloads accompany vanilla state updates.
- Keep clientbound handlers separated from server-only classes.

## Persistence and State

- Keep one canonical owner for mutable persistent state.
- Namespace saved-data identifiers and include schema evolution where needed.
- Prefer stable Codecs over ad-hoc map or NBT access.
- Define defaults and migration behavior for missing or old fields.
- Clamp safety-sensitive decoded values.
- Make global, per-level, per-entity, and per-player ownership explicit.
- Test save/load and restart behavior rather than inferring it.
- Treat malformed saved data as recoverable when a safe fallback is possible.

For typed item state, use a registered data component with a persistent and, where required, network-synchronized codec. Read legacy formats before writing the new representation, and do not mutate state during rendering-only reads.

## Data Packs and Reload

- Discover content from the intended namespaces.
- Validate entries and report useful identifiers.
- Build a complete replacement snapshot before publishing it.
- Preserve the previous valid snapshot when a reload fails.
- Respect ordered dependencies between data sources.
- Perform parsing and preparation off the game thread when the reload API requires it.
- Publish immutable or safely published state and apply game-state changes in the intended executor.
- Avoid partially applying new data.

## Configuration

- Load config before code paths that consume it.
- Choose conservative defaults for optional integrations.
- Keep one source of truth for values shared by code, config, and data packs.
- Use data packs for pack-authorable game content and config for environment or operator settings when that separation fits the project.

## Mixins

Use Mixin only after checking public APIs, events, data formats, and extension points.

- Keep injections narrow and target the smallest required point.
- Separate client and server behavior.
- Avoid changing unrelated vanilla or mod behavior.
- Guard optional dependencies and loaded state.
- Include Mixin configuration and metadata in the final artifact.
- Test the injected path in a real launch, not only a compile.
- Document the target version and upgrade risk.

## Compatibility

- Check the original mod's public extension points before private classes.
- Guard optional-mod calls and keep one failed integration from crashing unrelated features.
- Avoid unchecked casts to modded entity, item, block, or menu types.
- Prefer interfaces, events, tags, data contracts, and capability-like APIs.
- Record supported dependency versions and deliberately unverified combinations.
