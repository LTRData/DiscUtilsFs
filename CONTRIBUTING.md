# Contributing to DiscUtilsFs

Read [AGENTS.md](AGENTS.md), [ARCHITECTURE.md](ARCHITECTURE.md) and [BUILD.md](BUILD.md). Identify the affected application, operation, target framework, OS and dependency versions. Keep changes focused; preserve existing CLI/API contracts and conditional compatibility paths unless a deliberate change is approved. Fix reusable functionality in its owning library and coordinate dependency updates rather than duplicating it.

Use disposable images and mountpoints; independently verify image bytes after read-only tests and persisted content after explicit writable tests. Include native mount/unmount and failure cases on each affected platform; do not infer support from a managed build.

Reference applicable format/API specifications and versions when relevant; distinguish normative requirements, observed behavior and assumptions. Follow existing code style, editor settings, XML documentation and nullable requirements. Add focused regression cases with independent expected results, check affected frameworks and warnings, and report exact commands, results, unresolved fixtures and untested platforms. Do not weaken tests or suppress warnings to obtain a pass.

Preserve MIT and applicable third-party terms, existing asset and dependency provenance, and intentional interoperability arrangements. Maintainers decide releases, signing, publishing and merges. Development validation must not publish packages or require private release credentials.
