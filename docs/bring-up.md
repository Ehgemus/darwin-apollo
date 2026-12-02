# Apollo bring-up

## Before delivery

- [x] Reproduce the pinned iOS 27.0.1 (24A446) baseline in the [OS profile notes](../os-profiles/ios-27/README.md).
- [x] Pin the UniXNU, SM8250 common, UEFI, XNU, and toolchain revisions. Record the build command and input hashes.
- [x] Resolve and compile the board description with the pinned `sm8250.dtsi`. Review any difference between the described RAM and the handset's actual memory map before testing a device image.
- [x] Build a standalone kernel and identify the first observable kernel-entry and console markers.

## When the phone arrives

1. Record the exact model, RAM capacity, current Android build, and bootloader state. On stock Android, use the output of `adb shell getprop ro.product.device`, `adb shell getprop ro.build.fingerprint`, and `adb shell cat /proc/meminfo` to establish the baseline. Keep raw captures local.
2. Compare variant, available memory and, where readable, the device-tree memory banks with the [reference DTS](../dts/apollo.dts). Our handset is a 6 GiB M2007J3SY. Its measured memory banks and updated description are recorded in the [first session](session-2026-12-01.md).
3. Back up data and identify the original firmware and recovery path for the exact model. When the device's supported bootloader state permits it, test the matching Apollo firmware from RAM and record whether it reaches the menu and returns to Android after reboot.
4. Test the kernel handoff and early console next. Add storage and userspace only after those milestones can be repeated and logged.

## Hardware status

| Area | First acceptance test | Apollo iOS 27 |
| --- | --- | --- |
| Firmware and USB | Menu appears and a reboot returns to Android | Verified 2026-12-01 |
| CPU, interrupts, memory | Early console, timer, and expected cores and RAM | Early VM and scheduler reached; full CPU/RAM checks pending |
| Storage | Enumerate UFS and verify a read-only mount | Pending |
| Userspace | Reach launchd, then SpringBoard on repeat boots | Pending |
| Display and touch | Framebuffer output, brightness, touches at all edges and multitouch | Pending |
| GPU | Hardware-rendered UI and a repeatable frame test | Pending |
| Network | Wi-Fi joins and transfers data, Bluetooth pairs and reconnects, cellular services tested separately | Pending |
| Audio and controls | Speaker, earpiece, microphone, volume keys and vibration | Pending |
| Power | Charging, battery reporting, thermals, suspend and resume | Pending |
| Cameras and sensors | Capture from each camera and verify orientation and proximity | Pending |
| Other peripherals | Check flashlight, fingerprint and NFC where present | Pending |

For each run, record the date, hardware variant, stock firmware version, repository revisions, OS build, image SHA-256, test steps, observed result, and a path to the local log or a redacted excerpt. Keep host builds, RAM-boot results, and persistent-storage tests distinguishable.
