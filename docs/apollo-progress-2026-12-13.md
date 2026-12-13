# Apollo iOS 27 bring-up through December 13, 2026

The Xiaomi Mi 10T (Apollo, Snapdragon 865, 6 GiB) reached a readable iOS 27.0.1 Setup Assistant (“Hello”) screen in a temporary RAM boot. A later run showed the clock advance from 7:00 PM to 7:02 PM and cycled the Hello animation and opening prompt through several languages before returning to the spinner. A separate run reproduced a readable screen whose contents stopped updating. Touch remains pending.

The iOS 24A446 userspace selects iPhone13,1 (iPhone 12 mini), with ADT target D52g / D52gAP. Apollo describes its own panel as LCD and sRGB. The upstream profile uses an iPad17,3 kernel collection as a separate build input.

## Hardware milestones

| Stage | Result |
| --- | --- |
| Kernel, storage, userspace | Reached the XNU console, qualified read-only UFS and APFS root discovery, and reached Setup Assistant with volatile Data. The checked RAM tests returned to Android and passed the Android storage guard. |
| Command processor and native VM | Staged A650 power, firmware and SMMU bring-up, then qualified command submission, indirect buffers, fence retirement and ring wrap. |
| Memory pressure | Raised the owned memory window from 1 GiB to 4 GiB on the 6 GiB handset. The 960-second December 6 run recorded zero Jetsam kills of the previously observed classes. Setup became distinguishable, with background stripes. |
| Rendering and presentation | Metal through Turnip exercised live A650 hardware. Correcting the advertised A650 GMEM base from `0x100000` to `0` made the sampled GMEM rendering checks agree with the expected pixels. The subsequent long boot showed a clean, readable screen. Presentations can fall back to CPU copying. |
| Render-server recovery | The corrected runtime notice recorded Vulkan device recreation in 216.7 ms with one command buffer classified as `GpuHang` and three in-flight victims. The notice was captured in full and backboardd exited as requested. The run reached 4,291 retired fences and recorded 18 successful GPU presents. |
| Display retry and freeze | The latest run first presented on the GPU at 101.536 s. The clock visibly stalled. At 564.359 s the SMMU reported a translation fault and the ring and submit paths became poisoned. No render-server replacement took place in this run. The retry path passed a host regression test and still needs a replacement-process hardware run. |
| Touch | The Novatek NT36675 transport, frame decoder and portrait HID reports passed host simulation. A source-only HID class and an opt-in read-only board probe are staged. SE4 at `0x990000`, CS0, 10 MHz, GPIOs 8–11, reset 38 and IRQ 39 were cross-checked against the handset’s Android DT. GPIO 69 VDDIO ownership, target HID linking and on-screen touch still need verification. |

## Remaining work

- Trace the first GPU fault across Turnip submission and native ring programming. The fault address was `0x01634000`. Actual and expected TTBR0 matched. Among 159 live mappings, `0x101634000` shared the low 32 bits and was in a 20,738,048-byte allocation matching the display surface size. None of the 109 recent unmappings matched. This makes upper address bits on a live surface worth investigating. The failing command or register and the mapping’s identity still need confirmation.
- Verify the GPU presenter resumes after a render-server restart and count completed presents. Check that the visible clock and localized Hello keep moving and that no stale frames return.
- Record first readable Hello and first responsive input separately. One early run took about 15m 31s to show the welcome screen. The later 101.536 s measurement is the first GPU present. One recovery run also spent almost 298 s between fence updates with no outstanding fences at the beginning of the gap. We have yet to measure an improvement in time to usable Setup.
- Qualify touch on hardware. Confirm SE4 clock and pin ownership, build the HID class against the target headers, and verify contact down, motion and release on screen.

## Source and tests

The patches below retain checkout-relative paths. The base revisions identify the source trees used during development. Some are local working revisions. This collection records the relevant driver and diagnostics changes and does not package a complete bootable build.

| Patch | Checkout and base revision |
| --- | --- |
| [6 GiB board adaptation](apollo-6gb.patch) | UniXNU-apollo baseline `9a3b8b7b53b0fa8d859e40ccd92297f3fadc5b76` |
| [SM8250 command-processor milestone](apollo-sm8250-core-cp.patch) | UniXNU-sm8250-common `c4d30851558ee025d7327b5502faf27618151b9c` |
| [Apollo command-processor wiring](apollo-device-core-cp.patch) | UniXNU-apollo, `ae7d15676a9ecc13d8b24a6f2b0fa2a885f752ca` |
| [A650 ring and VM](apollo-a650-ring-and-vm.patch) | Adreno740 `54b41b8f59e90a167f6f75160739c5f825945fbc` |
| [First-fault tracing](apollo-a650-fault-tracing.patch) | Apollo shared Adreno740 `caf0fecb644e4c0729b0adbf178c745e3cd1bf51` |
| [Display fallback and retry](apollo-display-recovery.patch) | GopFramebuffer `b0d812d578efa2acb005b66f73168891719af09a` |
| [Metal render-server recovery](apollo-metal-render-server-recovery.patch) | AdrenoMetal `73d582fd4d5772b1f5fa83581a25077a16f2b6cd`, with metal2vulkan `555b13d57e09bff70996a88cff64f1275256d5cf` and Mesa `85fda3b36405bcaea8bffc64aa4f2651dc90770d` |
| [Metal build integration and host runner](apollo-metal-build-integration.patch) | UniXNU `7d85ede80092050f4d87f72ac7229bb605ce07fb` |
| [Apollo GPU service, display integration, boot analysis and touch](apollo-device-graphics-and-touch.patch) | UniXNU-apollo `0d2b5e18007c6d02d3e209f66c50e8f1aa927269` |

The display and render-server recovery host regressions passed again for this export. Prior checks include the native 379-slot display ABI build, A650 VM/fault diagnostics under ASan and UBSan, and simulated touchscreen transport and reports. No new phone test was run for this export.

Source license texts are included for [Apollo](apollo-device-license.txt), [UniXNU](apollo-unixnu-license.txt), [SM8250 common](apollo-sm8250-license.txt), [Adreno740](apollo-adreno-license.txt), [GopFramebuffer](apollo-display-license.txt), and [AdrenoMetal](apollo-metal-license.txt). The open [first boot pull request](https://github.com/Ehgemus/darwin-apollo/pull/1) records the earlier board bring-up.
