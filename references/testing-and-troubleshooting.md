# Verification and Troubleshooting

Read this reference when planning tests, diagnosing a failed build or launch, or deciding what evidence is sufficient for handoff.

## Verification Matrix

| Layer | Purpose | Minimum evidence |
| --- | --- | --- |
| Build | Compilation, resources, dependency graph | Exact command and successful result |
| Pure logic | Codecs, validation, deterministic rules | Passing test output |
| GameTest/integration | Real game-state behavior | Passing test or specific blocker |
| Dedicated server | Registry, side isolation, load, persistence | Startup and exercised path |
| Client/manual | Input, rendering, layout, feedback | Observed result and environment |
| Compatibility | Original mod plus required addons | Exact versions and tested scenarios |
| Artifact | JAR/assets/metadata completeness | Inspected output |

When a lower layer fails, stop and diagnose it before treating higher-level results as meaningful.

## Baseline Commands

Use the project's actual wrapper and documented task:

```text
<project>/gradlew.bat build
<project>/gradlew.bat runGameTestServer
<project>/gradlew.bat runClient
<project>/gradlew.bat runServer
```

Adapt the executable for the host platform. Record the exact task, JDK, NeoForge version, and whether the run occurred in a sandbox or authoritative host environment.

## Classify Failures

Separate:

- source compilation failure;
- generated resource or metadata failure;
- dependency or repository resolution failure;
- asset download or network failure;
- mod-loading or registration failure;
- server/client side-isolation failure;
- test runtime failure;
- assertion failure;
- visual or interaction failure.

Do not describe a dependency failure as a source failure or a successful compile as a successful game run.

## Build Diagnosis

1. Read the first causal Gradle error, not only the final summary.
2. Confirm the intended Java toolchain and project wrapper.
3. Reproduce with the smallest relevant task.
4. Check whether the failure is caused by source, generated files, dependency metadata, repository access, or the execution environment.
5. Compare behavior with the same command in the authoritative host environment when sandbox restrictions are suspected.
6. Avoid broad cache or build-directory deletion until the cause is understood.
7. Use `--refresh-dependencies` only when stale dependency metadata is demonstrated, not as a default fix.
8. Keep local-only workaround repositories and files outside paths removed by `clean`.

If a plugin-managed tool configuration bypasses normal repository or proxy settings, verify the exact requested artifact and module provenance in the matching dependency source before creating a mirror. Do not invent metadata or mix versions.

## Runtime Diagnosis

- Reproduce with a clean, documented client or server run.
- Verify that client-only classes are not loaded on the dedicated server.
- Check dependency presence, version selection, load order, registration phase, and config timing.
- For synchronization bugs, compare authoritative state, transmitted state, and reconstructed client state.
- For persistence bugs, test the oldest supported data shape and a save/restart cycle.
- For addon bugs, reproduce with only the minimum required dependency set.

## Addon Compatibility Matrix

Test at least the combinations appropriate to the declared support:

- required original-mod version present;
- supported NeoForge/Minecraft version;
- dedicated server;
- optional integrations present or absent;
- older saved data, when migration is supported;
- one added third-party mod only if it is part of the claimed compatibility surface.

Do not claim broad mod compatibility from a single successful launch.

## Reporting

Report:

- command and environment;
- observed result;
- what was exercised;
- what was not exercised;
- first meaningful error;
- temporary workaround and its scope;
- remaining reproduction instructions.
