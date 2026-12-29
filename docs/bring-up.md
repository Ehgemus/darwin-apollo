# Apollo bring-up

## Before delivery

- [ ] Reproduce the pinned iOS 27.0.1 (24A446) baseline in the [OS profile notes](../os-profiles/ios-27/README.md).
- [ ] Pin the UniXNU, SM8250 common, UEFI, XNU, and toolchain revisions. Record the build command and input hashes.
- [ ] Resolve and compile the board description with the pinned `sm8250.dtsi`. Review any difference between the described RAM and the handset's actual memory map before testing a device image.
- [ ] Build a standalone kernel and identify the first observable kernel-entry and console markers.

## When the phone arrives

1. Record the exact model, RAM capacity, current Android build, and bootloader state. On stock Android, use the output of `adb shell getprop ro.product.device`, `adb shell getprop ro.build.fingerprint`, and `adb shell cat /proc/meminfo` to establish the baseline. Keep raw captures local.
2. Compare variant, available memory and, where readable, the device-tree memory banks with the [reference DTS](../dts/apollo.dts). The imported memory description is for an 8 GiB M2007J3SY. A 6 GiB unit needs its own measured values.
3. Back up data and identify the original firmware and recovery path for the exact model. When the device's supported bootloader state permits it, test the matching Apollo firmware from RAM and record whether it reaches the menu and returns to Android after reboot.
4. Test the kernel handoff and early console next. Add storage and userspace only after those milestones can be repeated and logged.

## Hardware status

| Area | First acceptance test | Apollo iOS 27 |
| --- | --- | --- |
| Firmware and USB | Menu appears and a reboot returns to Android | Pending |
| CPU, interrupts, memory | Early console, timer, and expected cores and RAM | Pending |
| Storage | Enumerate UFS and verify a read-only mount | Pending |
| Userspace | Reach launchd, then SpringBoard on repeat boots | Repeat temporary RAM boots reach the Home Screen with the built-in apps, including from saved Data (`dec25-load2` confirmed the app-list fix); Setup is skipped by default (`apollo-setup=1` shows it). Data still lives in RAM and resets on restart. Open: intermittent APFS crash calling a missing kernel function (`dec24-gpu1` 231 s, `dec28-modem2` 813 s, `dec29-modem5` 624 s), two SpringBoard exits seen once (`dec25-sound6`), some blank/crashing widgets, and Model Name blank / Model and Serial N/A |
| Display and touch | Framebuffer output, brightness, touches at all edges and multitouch | 1080x2400 output, taps, swipe-up, and Home Screen paging reported much smoother after core-to-core signal fix (`dec25-ipi1`; no panel measurement). Fast swiping still uses most of one core; a brief black bar when switching apps and idle lag need rechecking; brightness control and full edge/multitouch qualification remain open |
| GPU | Hardware-rendered UI and a repeatable frame test | Metal through Turnip on A650 renders at 1080x2400 with interrupt completion and conditional A650 cache coherency; user reports smoother UI and video in Safari plays with picture and voices in sync (`dec28-modem1`; no panel measurement). Open: brief black bar on app switch and idle lag to recheck, one unexplained kernel stack overflow (`dec25-late1`), and GPU host tests not rerun for this update |
| Network | Wi-Fi joins and transfers data, Bluetooth pairs and reconnects, cellular services tested separately | Wi-Fi (QCA6390 / ath11k) joins WPA2 at ~24 s (`dec25-radio1`), gets an address, loads pages in Safari, and shows in Settings; joining from Settings, reconnecting after loss, and a real hardware address remain open. Bluetooth connects AirPods Pro 3, reconnects from the case and after off/on, and plays for minutes (`dec25-radio1`); calls, microphone, and licensing (source held back) remain open. SDX55 modem: PCIe link gen 3 x2 up and first program (`sbl1.mbn`) runs (`dec29-modem5`, one run); remaining software, modem file system, and cellular service remain open |
| Audio and controls | Speaker, earpiece, microphone, volume keys and vibration | User reports ringtones sound clear through the speakers (`dec25-sound9`), haptics work (`dec25-haptic1`, limited to 1 s in any 2 s), Voice Memos records through both microphones (`dec25-mic2`), and volume keys set the level for speakers and AirPods. Phone calls and the earpiece during a call remain open |
| Power | Charging, battery reporting, thermals, suspend and resume | Battery level is read-only and reported within a point of Android (iOS 20%, Android 21% in `dec25-load1`). Charging status is inaccurate on a 500 mA USB port (shows charging while draining); charging control, suspend, and resume remain open |
| Cameras and sensors | Capture from each camera and verify orientation and proximity | Pending |
| Other peripherals | Check flashlight, fingerprint and NFC where present | Pending |

For each run, record the date, hardware variant, stock firmware version, repository revisions, OS build, image SHA-256, test steps, observed result, and a path to the local log or a redacted excerpt. Keep host builds, RAM-boot results, and persistent-storage tests distinguishable.
