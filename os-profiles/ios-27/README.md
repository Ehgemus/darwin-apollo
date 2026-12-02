# iOS 27 target

Selected baseline is the upstream `ios-27.0.1-24A446` profile at device commit `9a3b8b7b53b0fa8d859e40ccd92297f3fadc5b76`. Use its source profile in the `UniXNU-apollo` checkout when building. See the [profile](https://github.com/Pistachio-Project/UniXNU-apollo/blob/9a3b8b7b53b0fa8d859e40ccd92297f3fadc5b76/os-profiles/ios-27.0.1-24A446/profile.toml).

| Input | Upstream selection |
| --- | --- |
| OS | iOS 27.0.1, build 24A446 |
| Userspace | iPhone13,1, device class d52gap |
| Kext kernelcache | iPad17,3, 24A446 |
| Source kernel | xnu-12377.121.6 |
| XNU revision | ac9718fb1af618d5ce8678d0dc6e8a58f252216f |
| SM8250 common | 1f4c73454d989c113cb4c964b9091884299b8125 |
| CPU compatibility | arm64e build with PAC rewrite and runtime patches |
| Exact UniXNU, UEFI, and toolchain revisions | Recorded in the [2026-12-01 session](../../docs/session-2026-12-01.md) |
| Our host build and device evidence | Kernel and firmware build; 6 GiB handset completes machine_lockdown with use_contiguous_hint=0; passes IOBSD matching and waits for root media |

The profile uses XNU 12377 with compatibility patches for newer userspace. Its prelink settings include `--allow-missing` and a merged naming map. Review the missing/stubbed references when reproducing the build. Our [6 GiB device patch](../../patches/device/apollo-6gb.patch) adapts the upstream memory assumption using handset measurements. The fixed storage geometry still requires checking against our handset. See the [board](https://github.com/Pistachio-Project/UniXNU-apollo/blob/9a3b8b7b53b0fa8d859e40ccd92297f3fadc5b76/board.toml) and [porting record](https://github.com/Pistachio-Project/UniXNU-apollo/blob/9a3b8b7b53b0fa8d859e40ccd92297f3fadc5b76/porting.toml).

Record the compiler and linker versions, repository commits, input SHA-256 values, output hashes, and results for each build.

The [lockdown follow-up patch](../../patches/device/apollo-lockdown.patch) applies after the 6 GiB patch. It adds the verified board boot option and the checkpoints used to diagnose it. See the [session evidence](../../docs/session-2026-12-01.md#lockdown-diagnosis-and-workaround).

The [root-discovery follow-up](../../docs/root-discovery-2026-12-01.md) fixes the missing vnode descriptor import and records the actual handset storage layout.
