# Addon Research and Reuse

Read this reference when creating an addon, integrating with another mod, choosing between reuse and independent implementation, or checking licensing and compatibility.

## Fix the Compatibility Target

Record:

- Minecraft version;
- NeoForge and ModDev Gradle versions;
- Java toolchain;
- original mod name and released version;
- source commit or tag corresponding to that release;
- required versus optional dependency;
- required physical sides;
- supported client and dedicated-server configurations;
- any known incompatible mods or loaders.

Source code on the original mod's default branch may not match the released JAR. Prefer the release tag, commit, source JAR, or published API documentation that corresponds to the target version.

## Research Sources

Use sources in roughly this order:

1. NeoForge documentation and the project's dependency source.
2. The original mod's official documentation, source, API notes, and release notes at the matching version.
3. Maintained similar mods or addons with public source and clear licenses.
4. Curated distribution pages, wikis, and issue trackers for version support and known limitations.
5. Community examples only as clues; verify their APIs against the project's actual dependency versions.

For each candidate that materially affects the design, record:

- project and version;
- license;
- public integration API;
- required dependencies;
- maintenance status;
- client/server scope;
- reason to reuse, adapt, or reject it.

## Choose the Integration Mode

Prefer, in order:

1. Use a documented public API or event without modifying the original mod.
2. Use a supported data format, tag, recipe, registry entry, or config option.
3. Use a documented optional-compatibility pattern.
4. Isolate a necessary internal API dependency behind a narrow adapter.
5. Use a narrow Mixin when no stable public extension point exists.

Independent implementation is appropriate when candidates are incompatible, unmaintained, license-incompatible, client-only when server support is required, or more complex than the requested behavior.

## License and Provenance

- Reading public source does not automatically permit copying it.
- Do not copy code from a project whose license forbids reuse.
- When a license permits adaptation, preserve required notices and record the source and version.
- Do not present code found online as newly authored code.
- Public behavior may be studied for interoperability, but follow the project's license and the host platform's rules.
- If reuse is uncertain, implement independently through public interfaces or ask the user before taking a risk.

## Preserve Original-Mod Semantics

When integrating:

- use the original mod's registered IDs, data, tags, and lifecycle;
- keep the original mod as the owner of its own state;
- avoid duplicate caches that can drift from the original state;
- use the original mod's events or APIs before patching its methods;
- preserve server authority and side separation;
- avoid registering equivalent content under a different source of truth;
- adapt to missing optional dependencies without crashing.

High integration quality means behaving like part of the original system through stable interfaces, not depending deeply on private implementation details.

## Internal API Fallback

If only an internal API can provide the feature:

- document why no public path exists;
- isolate the call behind one adapter class or service;
- avoid spreading direct internal references across the codebase;
- guard for the expected mod/version;
- provide a no-op or degraded mode where possible;
- test against the exact dependency version;
- include the risk in the handoff.

## Questions Worth Asking

Ask before substantial work when the answer is not available in the repository:

- Is this a standalone mod or an addon to an existing mod?
- Which mod and release should be targeted?
- Must the original mod be present, or should compatibility be optional?
- Which physical sides and Minecraft/NeoForge versions matter?
- Should existing project files be modified?
- Is the goal behavioral compatibility, data interoperability, UI integration, or a completely new system?

Do not ask these mechanically when the context already answers them.
