# Apollo source update for December 25, 2026

Since the [December 23 update](../2026-12-23/README.md), iOS 27.0.1 (24A446) on the 6 GiB Xiaomi Mi 10T joins Wi-Fi, connects Bluetooth earphones, shows the battery level and the built-in apps, and is much smoother. All runs were temporary RAM boots. Several ran for their full 15 minutes, but the port is still experimental.

## Changes and results

- **Wi-Fi.** The QCA6390 comes up over PCIe with Linux's ath11k, on the kernel side of HakiOS adapted to iOS 27. The phone joined a WPA2 network, got an address and loaded a web page in Safari. The Wi-Fi row appears in Settings.
- **Bluetooth.** AirPods Pro 3 connected and played ringtones. Its source is **not in this update**, see below.
- **Battery.** iOS shows the battery level. The driver only reads the gauge. The last value iOS logged was 20 %, and Android showed 21 % after the restart.
- **Apps.** Safari, Messages, Photos and the other apps that iOS keeps in `staged_system_apps` appear on the Home Screen.
- **Smoothness.** Signals between processor cores never arrived on this phone, so some cores slept with work waiting. They now use software-pended shared interrupts. Old pointer-authentication instructions in Apple's libraries that trapped into the kernel are rewritten. The GPU reports finished work by interrupt, and A650 cache coherency is used where a start-up test passes. The user reports that paging between Home Screen pages is very responsive.
- **Start-up.** Files on the two system volumes, whose blocks are already verified as they are read, are no longer read and hashed a second time.
- **Saved Data (experimental).** `apollo-save=1` sends the RAM Data volume over USB, and `scripts/saved-data.py` packs it so that a later boot can start from it.
- **Setup** is skipped by default. `apollo-setup=1` shows it.

| Seconds after kernel start | Before | Current | From saved Data |
| --- | --- | --- | --- |
| SpringBoard starts | 35.5 | 5.5 | 9.1 |
| First frame | 47.0 | 16.5 | 14.0 |
| Wallpaper and icons drawn | about 110 | about 80 | 20 to 30 |

One boot each (`dec25-ipi1`, `dec25-boot1`, `dec25-load1`), read from the log.

## Open issues

- **The saved Data boot showed only Settings and Phone.** LaunchServices drops apps on volumes it does not know at the first start after a boot. A fix is in this update. It compiles and has **not run on the phone**.
- Fast swiping still uses most of one core. A black bar appeared briefly while switching apps, and there was lag after leaving the phone alone; neither has been rechecked.
- Some widgets are blank or crash.
- Wi-Fi: joining from Settings, reconnecting after a loss and a real hardware address are untested or missing.
- Bluetooth: calls, microphone, reconnecting and long playback are untested.
- iOS says it is charging on a 500 mA USB port while the battery drains.
- One kernel stack overflow (`dec25-late1`) has not recurred and is unexplained. The boot firmware sometimes crashes before iOS starts; retrying works.
- The phone's speakers, microphones and cellular do not work yet. Data lives in RAM and is lost at every restart.

## Bluetooth source is held back

`package/bluetooth/` and `scripts/build-bluetooth-userland.py` combine GPL-2.0-only and APSL-2.0 code in one kernel, and that has to be settled first. Other files refer to them, so **this tree does not build as published**. It is meant for reading and review.

## Privacy

A kernel or boot image built with a saved Wi-Fi network contains that network's key. A saved Data image contains accounts, pairings and keys. Do not share either.

## Apply

These patches go on top of the [December 13 source backup](../../docs/apollo-source-backup.md) with the [December 15](../2026-12-15/README.md) and [December 23](../2026-12-23/README.md) updates applied. From the extracted workspace root, set `update` to the absolute path of this directory, then run:

```sh
for repo in UniXNU-apollo-ios27 Adreno740-apollo-shared UniXNU UniXNU-sm8250-common ArmCpu-apollo-irq; do
    git -C "$repo" apply --check "$update/$repo.patch" || exit
done
for repo in UniXNU-apollo-ios27 Adreno740-apollo-shared UniXNU UniXNU-sm8250-common ArmCpu-apollo-irq; do
    git -C "$repo" apply "$update/$repo.patch" || exit
done
```

The patches passed apply checks on that base and reproduce the working source exactly, apart from the Bluetooth files. Host tests passed for the saved Data format, the Data mount helper (21 cases) and USB. The GPU host tests were not rerun for this update.

## Sources and licenses

The Wi-Fi and battery code derives from [hakios-apollo](https://github.com/enesuzun2002/hakios-apollo) at `c3728d4`. Its license texts are in `package/wifi/hakios/` and `package/battery/`.
