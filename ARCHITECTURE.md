# DiscUtilsFs architecture

A thin mount application over DiscUtils and its Dokan/FUSE integrations, not a separate filesystem implementation.

| Component | Responsibility |
| --- | --- |
| Program.cs | CLI, source selection, filesystem detection, mount option translation, backend lifetime |
| PhysicalDeviceStream.cs | Native device length and sector geometry using platform-specific calls |
| ConsoleLogger.cs | Application diagnostics |
| DiscUtils packages | Container/volume/filesystem detection and implementation; virtual filesystem and stream types |
| MountDokan / MountFuse packages | Filesystem adapter behavior and native mount integration |

Flow: parse options → open the selected backing source with requested access → select logical volume or filesystem → construct adapter → mount and hold resources until unmount. The raw path wraps device streams with alignment support. WIM index and volume indices are application contracts, not OS partition numbering. Temporary and discard modes use virtual filesystem implementations with memory or discarded data; they are not overlays for existing images.

The application decides read/write intent, exposes options and manages lifetime. DiscUtils determines actual filesystem capability and adapters may expose fewer operations. Default image access is read-only; -w writes directly to backing storage with no transactional rollback. Avoid conflating adapter enforcement, backing-stream access and filesystem CanWrite. Verify ownership and disposal of every layer.

Native platform branches include Windows device control, Linux ioctls and FreeBSD ioctls. Do not replace their constants or layouts without target-specific evidence. Managed build compatibility and runtime native compatibility are distinct. Keep application-specific policy here and shared fixes upstream.
