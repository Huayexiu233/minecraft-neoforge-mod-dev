---
name: minecraft-neoforge-mod-dev
description: Plan, implement, test, and debug Minecraft NeoForge mods and addons. Use for NeoForge feature work, menus, networking, persistence, data packs, compatibility integration, Mixin use, testing, or build troubleshooting; prefer verified APIs, server-authoritative state, licensed reuse, and confirmed user intent.
metadata:
  short-description: Develop NeoForge mods and addons systematically
---

# Minecraft NeoForge Mod Development

Use this skill for NeoForge feature work, addon integration, debugging, testing, and handoff. The goal is not merely to compile. Preserve compatible game behavior, use verified APIs, keep authoritative state on the correct side, and leave enough documentation for the next developer to continue safely.

Treat the project's Minecraft, NeoForge, ModDev Gradle, Java, and dependency versions as authoritative. Check the project's dependency sources or same-version documentation before relying on remembered API names or signatures.

## Start Here

### 1. Resolve material ambiguity

Before substantial research or implementation, establish:

- whether this is a new mod, an addon, or a change to an existing project;
- the target Minecraft and NeoForge versions and required loader/build tooling;
- for an addon, the original mod and supported release;
- whether the original mod is a required dependency or optional compatibility;
- required physical sides and the desired user-visible behavior;
- whether existing project files may be modified.

If the answer would materially change architecture, dependencies, compatibility, or user-visible behavior, ask the user a small set of focused questions before proceeding. Do not ask about details that can be inferred safely from the repository. For a clear request, proceed and state any assumptions.

### 2. Establish the baseline

- Read applicable repository instructions, project documentation, and relevant source before editing.
- Identify the current behavior, requested behavior, and any documented historical decisions that conflict with the code.
- Locate the affected registration, lifecycle, networking, persistence, data, resource, compatibility, and test paths.
- Build before modifying when the baseline is uncertain.
- Record the exact command and observed result. Do not describe an unrun test as passed.

### 3. Research before greenfield or addon design

For a new mod, addon, or substantial new subsystem, perform focused research before choosing an implementation. Small fixes in an understood project do not require a broad mod survey.

- Search NeoForge documentation and the original mod's documentation/source for the targeted release.
- Search for maintained similar mods and addons using public source, release pages, wikis, issue trackers, and compatibility notes.
- Compare candidates by supported game version, required loader versions, maintenance state, license, client/server scope, public extension points, and server behavior.
- Prefer a documented API, event, data format, or extension point over duplicating the original mod's logic.
- If no suitable reference, compatible API, or lawful reuse path exists, implement the behavior independently.
- Record a short decision note: candidates checked, relevant versions/licenses, chosen approach, and rejected approaches.

Reading source does not grant permission to copy it. Do not reuse code whose license forbids it. Read [references/addon-and-reuse.md](references/addon-and-reuse.md) before substantial addon work or when reuse and licensing are unclear.

## Choose the Least Invasive Design

Evaluate options in this order and choose the first approach that satisfies the requirement without hiding a real blocker:

1. Can vanilla or the target mod's documented public API already provide the behavior?
2. Can a data pack, tag, recipe, item component, config option, codec, or event provide it?
3. Can a normal registration or extension point provide it while preserving the original system's semantics?
4. Is a custom implementation genuinely necessary?
5. Is a narrow, side-aware Mixin genuinely necessary because no stable extension point exists?
6. Can a failed optional integration be isolated without crashing the game or unrelated features?

For an addon, reuse the original mod's registered objects, data structures, events, and public helpers before creating parallel systems. Do not treat an internal class as stable merely because it is accessible.

## Engineering Invariants

- **Server authority:** For synchronized or persistent gameplay state, the server validates and mutates authoritative state. The client sends intent and renders synchronized results. Client-only preview state is acceptable when it cannot affect the authoritative result.
- **Repeat-safe changes:** Player-triggered state changes must reject duplicates, stale requests, invalid identities, and partial success. Validate first, then commit once.
- **Single source of truth:** Keep one canonical representation of mutable state. Derive display values, summaries, and caches rather than allowing parallel copies to diverge.
- **Data-driven where useful:** Use data packs for designer-tunable content and config for deployment-specific settings when the project benefits. Do not force every constant into data files.
- **Lifecycle safety:** Account for registration order, reload, respawn, re-open, save/load, and server/client separation at the point the feature is introduced.
- **Compatibility before invasiveness:** Prefer public extension points. Keep optional integrations failure-isolated and avoid hard casts to modded types without a presence check or documented dependency.
- **Maintainable progress:** Keep the project buildable after each coherent slice. Add tests at the lowest reliable layer.
- **Honest reporting:** Separate source failures, dependency failures, runtime failures, assertion failures, and manual verification. State what was not tested.

## Implement in Vertical Slices

A useful slice includes every part needed for the requested behavior to function:

- registration and lifecycle wiring;
- authoritative server logic;
- display-only client behavior;
- resources, translations, tags, recipes, or data files;
- network validation and synchronization where applicable;
- persistence and migration where applicable;
- tests or deterministic verification hooks;
- relevant project documentation or handoff updates.

Do not defer registration, synchronization, or validation when the feature cannot work without them.

## Addon Interoperability

Before writing an addon:

- Match the original mod's target release, not an arbitrary branch or newer source snapshot.
- Decide explicitly whether the dependency is required or optional.
- Prefer public APIs, events, extension points, tags, and data contracts.
- Preserve the original mod's ownership of its own state instead of maintaining an unsynchronized duplicate.
- If an internal API is unavoidable, isolate every call, guard its absence, document the exact tested version, and provide a safe fallback.
- Do not use Mixin to bypass an available public extension point without a concrete reason.
- Respect the original mod's side separation and server-authoritative behavior.
- For optional compatibility, the addon must still load and behave predictably when the original mod is absent.

## Verify Proportionally to Risk

Use the lowest reliable layer first:

1. Build/static checks using the project's actual build command.
2. Pure logic or unit tests for codecs, conversions, validation, and deterministic rules.
3. GameTests or integration tests for game-state changes in a real server environment.
4. Dedicated-server startup and runtime checks.
5. Client/manual checks for rendering, input, layout, and interaction feedback.
6. Addon compatibility checks against the supported original-mod version.
7. Artifact inspection for required resources, metadata, Mixin manifests, and generated files.

For optional addon compatibility, test both dependency-present and dependency-absent startup paths when practical. For a required dependency, record the exact dependency version used. When the environment prevents a layer from running, record the command and blocker.

Read [references/testing-and-troubleshooting.md](references/testing-and-troubleshooting.md) for verification matrices and build-failure diagnosis.

## Debugging Protocol

1. Reproduce or trace the exact failing path.
2. Compare against the matching vanilla or original-mod implementation from project dependencies, not memory.
3. Reduce the problem to the smallest failing invariant.
4. Classify it as data, registration, lifecycle, synchronization, persistence, rendering, dependency, or logic.
5. Fix the authoritative path before masking the visible symptom.
6. Add a regression check at the lowest reliable layer.
7. Rebuild and rerun the affected verification level.
8. Report the observed behavior and remaining uncertainty.

## Documentation and Handoff

Update project documentation when it exists. At minimum, leave a concise handoff record containing the current architecture, build/run commands, supported versions, compatibility strategy, tests actually run, known issues, and next actions.

Do not require a fixed document set for every project. Preserve useful historical decisions by labeling them as historical rather than presenting old approaches as current architecture. Use [references/handoff-template.md](references/handoff-template.md) when a project has no established handoff format.

## Definition of Done

A change is ready to hand off only when:

- user intent and target versions are explicit;
- new-mod/addon research and licensing decisions are recorded when relevant;
- the chosen integration uses the least invasive viable mechanism;
- authoritative state and client behavior agree;
- duplicate, malformed, stale, and partial-update paths are handled where applicable;
- required resources and metadata are present in the artifact;
- relevant automated tests pass, or the exact blocker is recorded;
- client/server and dependency-presence checks are completed or explicitly marked unverified;
- the final artifact path and runtime status are recorded.

## Reference Routing

- Addon research, licenses, similar projects, and compatibility: [references/addon-and-reuse.md](references/addon-and-reuse.md)
- Menus, networking, persistence, data packs, config, and Mixin use: [references/neoforge-subsystems.md](references/neoforge-subsystems.md)
- Verification strategy and build/runtime diagnosis: [references/testing-and-troubleshooting.md](references/testing-and-troubleshooting.md)
- Handoff structure: [references/handoff-template.md](references/handoff-template.md)
