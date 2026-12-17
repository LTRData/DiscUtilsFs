# Building and verifying DiscUtilsFs

Use a .NET SDK that supports net11.0 and DiscUtilsFs.slnx or the single project. Directory.Build.props declares net11.0, net10.0, netstandard2.1 and net48, enables nullable, sets root output paths and contains package/signing metadata. .NET Standard is not a standalone runtime; install the appropriate Framework reference assemblies for net48.

```sh
dotnet build DiscUtilsFs/DiscUtilsFs.csproj -c Release -f net10.0
```

Output is Release/net10.0/DiscUtilsFs.dll. Direct NuGet references are floating LTRData.DiscUtils, LTRData.DiscUtils.MountDokan, LTRData.DiscUtils.MountFuse, LTRData.FuseDotNet and DokanNet. Record resolved package versions; for changes across repositories use a local feed and verify the actual restored versions, not a published release. Preserve signing configuration; report missing prerequisites rather than bypassing signing.

Windows needs a compatible Dokan 2.x driver/runtime; Linux and FreeBSD need FUSE 3, kernel support and permission to mount. FreeBSD uses modern .NET on x64 as documented in README. Consult FuseDotNet and the DiscUtils adapter documentation for native loading requirements. Building managed code does not install these runtimes.

No automated test suite is checked in. On the intended OS, use a small disposable disk image with known contents and an unused drive letter or empty mountpoint. Start read-only, verify files and rejected writes, unmount, then confirm backing bytes are unchanged. Test -w only on a copy with a writable filesystem and check persisted results after unmount. Exercise unsupported write fallback, invalid options, volume indices, WIM access, temporary and discard filesystems, and mount failure/cleanup. For raw-device paths use isolated virtual devices; check actual sector size/length and alignment. Never use production disks. On Unix use foreground operation and the appropriate fusermount3 or umount command; on Windows request close with Ctrl+C as in README. Report platform, framework, package/native versions, commands and unverified paths.
