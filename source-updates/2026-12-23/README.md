# Apollo source update for December 23, 2026

iOS 27.0.1 (24A446) goes through Setup to the Home Screen on the 6 GiB Xiaomi Mi 10T during a temporary RAM boot. Swipe-up leaves Hello, taps work in Setup, and Settings opens. This was one successful run; repeat runs are pending.

## Changes and results

- **Setup never opened after the Hello swipe.** Apple's file system driver was not linked to the kernel's file type table (`_iftovt_tab`). `getattrlistbulk` returned a wrong type for 186 of 217 entries in `/Applications`, so LaunchServices skipped those apps, Setup among them. The table is now a reviewed data symbol in the prelink map, and Setup starts.
- **White page inside Setup.** The reduced service list disabled `com.apple.dmd`. Setup made more than 300 failed helper connections and stayed on a white page. With the service enabled there were none, and Setup continued.
- **Touch.** The last finger lift now ends the contact at once instead of after a 45 ms timeout, and strokes that begin at a screen edge carry the edge flag iOS needs.
- **GPU.** The clock level is selectable with `sm8250-gpu-speed=1..6`; the tested boot used 587 MHz. Slow jobs are logged. The A650 recovery path follows its single command processor and has a host test.
- **Kernel.** Executable shared-cache pages are rewritten for a CPU without pointer authentication as they are paged in. A late debugger acknowledgement during a stackshot no longer panics.
- **CPU.** Secondary cores start in a delayed, staggered order, and the frequency boost has temperature limits.
- **Diagnostics.** `apollo-ui-trace=1` copies messages of SpringBoard and Setup to the boot log. It is meant for debugging; those logs can contain personal data.

Measured on the Home Screen run: about 20 completed presentations per second (median, 520 to 752 s), 23 at best, at 1080x2400.

## Open issues

- The Hello screen is slow, and single GPU jobs took up to 1.1 s.
- Setup's Apple Account page was passed with "Set Up Later in Settings".
- Only Settings and Phone appear on the Home Screen. Model Name is blank, and Model Number and Serial Number read N/A.
- Wi-Fi and cellular do not work. Data lives in RAM, so every boot starts Setup again.

## Apply

These patches go on top of the [December 13 source backup](../../docs/apollo-source-backup.md) with the [December 15 update](../2026-12-15/README.md) applied. From the extracted workspace root, set `update` to the absolute path of this directory, then run:

```sh
for repo in UniXNU-apollo-ios27 Adreno740-apollo-shared UniXNU UniXNU-sm8250-common ArmCpu-apollo-irq; do
    git -C "$repo" apply --check "$update/$repo.patch" || exit
done
for repo in UniXNU-apollo-ios27 Adreno740-apollo-shared UniXNU UniXNU-sm8250-common ArmCpu-apollo-irq; do
    git -C "$repo" apply "$update/$repo.patch" || exit
done
```

The patches passed apply checks on that base and reproduce the working source exactly. Host checks passed for touch, A650 restart, GPU core start and GPU power. The changed submission test (`tests/test_submit.cpp`) was not rerun for this update.
