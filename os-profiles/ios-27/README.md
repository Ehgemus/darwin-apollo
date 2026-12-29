# iOS 27 target

The upstream baseline is the `ios-27.0.1-24A446` profile at device commit `9a3b8b7b53b0fa8d859e40ccd92297f3fadc5b76`. Use its source profile in the `UniXNU-apollo` checkout when building. [Upstream profile](https://github.com/Pistachio-Project/UniXNU-apollo/blob/9a3b8b7b53b0fa8d859e40ccd92297f3fadc5b76/os-profiles/ios-27.0.1-24A446/profile.toml)

| Input | Selection |
| --- | --- |
| OS | iOS 27.0.1, build 24A446 |
| Userspace | iPhone13,1 (iPhone 12 mini), device class D52gAP |
| Kernel collection input | iPad17,3, build 24A446 |
| Source kernel | xnu-12377.121.6 |
| XNU revision | `ac9718fb1af618d5ce8678d0dc6e8a58f252216f` |
| SM8250 common baseline | `1f4c73454d989c113cb4c964b9091884299b8125` |
| CPU compatibility | arm64e build with upstream compatibility patches |
| Apollo display | LCD, sRGB |
| Handset result | Experimental temporary RAM boots on the 6 GiB Mi 10T reach the Home Screen with all built-in apps (including from saved Data, `dec25-load2`), Wi-Fi, Bluetooth earphones (reconnect), battery level, speakers, both microphones, haptics, volume keys, and video in Safari; SDX55 modem runs `sbl1.mbn` (no cellular yet); intermittent APFS missing-function crash remains open |

The [tested board adaptation](../../docs/apollo-6gb.patch) adjusts the original memory window to this handset. The [bring-up report](../../docs/apollo-progress-2026-12-13.md) records the 4 GiB owned window, graphics tests, source revisions and remaining issues. [Upstream board](https://github.com/Pistachio-Project/UniXNU-apollo/blob/9a3b8b7b53b0fa8d859e40ccd92297f3fadc5b76/board.toml) · [Upstream porting record](https://github.com/Pistachio-Project/UniXNU-apollo/blob/9a3b8b7b53b0fa8d859e40ccd92297f3fadc5b76/porting.toml)

Record the compiler and linker versions, repository commits, input SHA-256 values, output hashes, and results for each build.
