# Apollo reference review

Updated 2026-11-17. The target is iOS 27.0.1 (`24A446`), using Pistachio-Project/UniXNU-apollo's `ios27` branch at `9a3b8b7b53b0fa8d859e40ccd92297f3fadc5b76`.

## Primary device baseline

The branch supplies a UniXNU board configuration, an iOS 27 profile, an SM8250 feed pin, kernel patches, PAC rewriting tools adapted from darwin-lisa, Linux build helpers, and boot-log capture scripts. Its profile selects iPhone13,1 (iPhone 12 mini) userspace and an iPad17,3 kernelcache from the same 24A446 train. The source kernel is XNU 12377.121.6 with compatibility patches. See the [board](https://github.com/Pistachio-Project/UniXNU-apollo/blob/9a3b8b7b53b0fa8d859e40ccd92297f3fadc5b76/board.toml), [profile](https://github.com/Pistachio-Project/UniXNU-apollo/blob/9a3b8b7b53b0fa8d859e40ccd92297f3fadc5b76/os-profiles/ios-27.0.1-24A446/profile.toml), and [README](https://github.com/Pistachio-Project/UniXNU-apollo/blob/9a3b8b7b53b0fa8d859e40ccd92297f3fadc5b76/README.md).

The SM8250 Cortex-A77/A55 cores lack pointer authentication. The upstream approach builds an arm64e kernel collection and rewrites authenticated instructions for these CPUs. Its source documents remaining runtime work for shared-cache code ranges and instruction emulation. See the [porting record](https://github.com/Pistachio-Project/UniXNU-apollo/blob/9a3b8b7b53b0fa8d859e40ccd92297f3fadc5b76/porting.toml), especially `arm64e-nopac`.

## Reported progress and open work

| Area | Upstream report at the pinned revision |
| --- | --- |
| Host build | Kernel collection builds and is rewritten for CPUs without PAC |
| Hardware boot | Reaches `machine_lockdown`, then stops and resets |
| Prelink | Experimental candidate has 5 missing and 53 stubbed kext-to-kernel references |
| Storage | SM8250 UFS support and userdata preparation remain open |
| Userspace | Shared-cache mappings await pager integration, user-text pager and emulator await device execution |
| Diagnostics | Kernel console recovered through Android ramoops after a RAM boot and reset |

These are the upstream authors' recorded results. Our 2026-12-01 host build first reproduced the machine_lockdown checkpoint. Tracing and disabling contiguous-page hints then let two RAM boots complete lockdown and reach BSD setconf. See our [session record](session-2026-12-01.md) for revisions, image hashes, and observations. The detailed record contains older iOS 16.5 entries alongside newer findings. Cross-check its next-action fields against the current profile and source before using them. See the [full record](https://github.com/Pistachio-Project/UniXNU-apollo/blob/9a3b8b7b53b0fa8d859e40ccd92297f3fadc5b76/porting.toml).

## Supporting references

- [Ehgemus/UniXNU-apollo at a7efc0c](https://github.com/Ehgemus/UniXNU-apollo/tree/a7efc0c292d341772ee8d30072ce11b3fe2dafb4) supplies the earlier iOS 16.5 board and HakiOS migration reference.
- [Ehgemus/darwin-lisa at fc11782](https://github.com/Ehgemus/darwin-lisa/tree/fc11782c4da15a6d14efdac87b261d0138487adf) remains useful for PAC rewriting and userspace research. Its SM7325 hardware differs from Apollo.
- [UniXNU-sm8250-common](https://github.com/Pistachio-Project/UniXNU-sm8250-common) is pinned by the new device feed to `1f4c73454d989c113cb4c964b9091884299b8125`.
- [uefi-apollo ios27](https://github.com/Pistachio-Project/uefi-apollo/tree/ios27) provides the matching firmware branch.

## Next preparation work

1. Resolve the exact UniXNU, UEFI, and toolchain revisions used with this device snapshot.
2. Reproduce the upstream host build and record inputs, hashes, and prelink diagnostics.
3. Verify the arriving handset's RAM variant and memory map against the selected device source.
4. Preserve the verified firmware/kernel milestones and investigate BSD `setconf` and root-device discovery.
