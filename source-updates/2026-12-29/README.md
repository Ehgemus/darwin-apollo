# Apollo source update for December 29, 2026

Since the [December 25 update](../2026-12-25/README.md), iOS 27.0.1 (24A446) on the 6 GiB Xiaomi Mi 10T plays sound through the phone's own speakers, records with its microphones, vibrates, and plays video in Safari. The SDX55 modem now runs its first program, but **there is no cellular service yet**. All runs were temporary RAM boots, and the port is still experimental.

## Changes and results

- **Speakers.** The audio DSP starts from the firmware on Android's own partition, which the kernel only reads. iOS reaches the CS35L41 amplifiers through an audio plug-in, behind a limiter that protects the speakers. The user reports that ringtones sound clear.
- **Volume keys** set the level of the speakers and of Bluetooth earphones.
- **Haptics.** The AW8697 motor plays iOS's haptics with Android's waveforms, limited to 1 s of driving in any 2 s.
- **Microphones.** Voice Memos records through both microphones.
- **Video in Safari.** Two causes were fixed: CoreAudio's real-time request was refused on this SoC's 19.2 MHz clock, and two services that audio routing needs were switched off. YouTube and a trailer play with the picture and voices in sync.
- **Early video freeze.** The graphics plug-in searched the whole system for shader libraries at every start, and in one run the picture stood still for 30 s. The kernel now parks that thread. In one run, a trailer started at 161 s played without a standstill.
- **Saved Data.** The app-list fix from the last update works: a boot from saved Data shows all apps. `apollo-save=SECONDS` now chooses when the copy is taken. With a copy taken later, most widgets no longer redraw during the first minutes.
- **Radios.** Wi-Fi joins and Bluetooth starts about 15 s earlier, at about 24 s. AirPods Pro 3 reconnect from their case and after turning Bluetooth off and on.
- **SDX55 modem (`apollo-modem=N`, off by default).** `1` brings up its PCIe link (gen 3, two lanes) and reads its ID. `2` also hands `sbl1.mbn` to its boot ROM. In the one run with the current code, the boot ROM took the file after 47 ms, and the program was running after 284 ms. The modem can read only that file and write one empty page of memory. The test then lets it go.

## Open issues

- **Cellular does not work.** The rest of the modem's software, its file system and the connection to iOS are missing. An earlier try failed with boot ROM error `0xef0e0003`. Three things changed before it worked (interrupts set up, Android's controller setting, a second SMMU entry), and it is not known which one mattered.
- **iOS sometimes crashes minutes after start.** Apple's APFS driver calls a kernel function that this kernel does not have, and the kernel panics. It has been seen in three runs: `dec24-gpu1` at 231 s, `dec28-modem2` at 813 s and `dec29-modem5` at 624 s. The first is older than the modem code. It is not fixed.
- The phone is busy for about the first four minutes after start, so some lag remains there.
- SpringBoard quit by itself twice in one run (`dec25-sound6`), and it has not been seen since. The cause is unknown.
- The brief black bar while switching apps is still open.
- Bluetooth calls and the AirPods' microphone are untested.
- Wi-Fi: joining from Settings, reconnecting after a loss and a real hardware address are untested or missing.
- The boot firmware sometimes crashes before iOS starts; retrying works.
- Data lives in RAM and is lost at every restart. Runs that do not crash end after 15 minutes by design.

## Bluetooth source is held back

`package/bluetooth/` and `scripts/build-bluetooth-userland.py` combine GPL-2.0-only and APSL-2.0 code in one kernel, and that has to be settled first. Other files refer to them, so **this tree does not build as published**. It is meant for reading and review.

## Privacy

A kernel or boot image built with a saved Wi-Fi network contains that network's key. A saved Data image contains accounts, pairings and keys. Do not share either.

## Apply

These patches go on top of the [December 13 source backup](../../docs/apollo-source-backup.md) with the [December 15](../2026-12-15/README.md), [December 23](../2026-12-23/README.md) and [December 25](../2026-12-25/README.md) updates applied. From the extracted workspace root, set `update` to the absolute path of this directory, then run:

```sh
for repo in UniXNU-apollo-ios27 UniXNU UniXNU-sm8250-common; do
    git -C "$repo" apply --check "$update/$repo.patch" || exit
done
for repo in UniXNU-apollo-ios27 UniXNU UniXNU-sm8250-common; do
    git -C "$repo" apply "$update/$repo.patch" || exit
done
```

The patches passed apply checks on that base and reproduce the working source exactly, apart from the Bluetooth files. Host tests passed for the firmware partition reader, the packed radio firmware, the Data mount helper (21 cases), the UFS protocol and the no-PAC tools (47 tests). `porting-record.py check` stops at a December 2 log that is not in this workspace. The GPU host tests were not rerun.

## Sources and licenses

The sound, haptics and microphone code derives from [hakios-apollo](https://github.com/enesuzun2002/hakios-apollo) at `c3728d4`. Its license texts are in `package/audio/hakios/`. The modem's register addresses come from the phone's device tree, checked against Linux's `gcc-sm8250.c` and `pinctrl-sm8250.c`. Its controller settings and start-up order were compared with LineageOS's `pci-msm.c` and `mhi_boot.c`. No code was copied from those.
