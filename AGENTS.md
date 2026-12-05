# DiscUtilsFs agent instructions

Read [README.md](README.md), [ARCHITECTURE.md](ARCHITECTURE.md), [BUILD.md](BUILD.md) and [CONTRIBUTING.md](CONTRIBUTING.md). A thin mount application over DiscUtils and its Dokan/FUSE integrations, not a separate filesystem implementation.

- Keep filesystem parsing, container formats and filesystem operations in DiscUtils, adapter semantics in DiscUtils.MountDokan/MountFuse, and native FUSE/Dokan interop in their appropriate upstream projects. Fix shared defects there instead of adding application-specific workarounds.
- Preserve source selection, raw-device fallback, logical-volume numbering (--part=0 whole disk; positive one-based DiscUtils volume order), one-based WIM index, mount options and argument forwarding. Do not conflate OS partition numbering with DiscUtils volume order.
- Image/device modes are read-only unless -w requests direct backing writes. Respect filesystem CanWrite and read-only fallback; do not invent overlays, write support or commit/discard behavior. Tmp/discard modes have deliberately different persistence semantics.
- Preserve mount/unmount lifetime, stream ownership, alignment, sector size and native platform branches. PhysicalDeviceStream uses OS-specific geometry/ioctl calls; validate ABI, error propagation, handle ownership and bounds rather than assuming Linux constants work on FreeBSD or Windows.
- Verify actual native runtime availability and mount behavior separately from build. Test with disposable images and empty mountpoints; verify read-only enforcement, direct write persistence on a copy, cleanup, and failure paths. Never mount production devices writable for regression tests.
- Preserve declared targets, conditional compilation, nullable annotations, local style and warning policy. Record package versions and native backend versions. Do not change signing, package publishing or merge PRs without maintainer authorization.
