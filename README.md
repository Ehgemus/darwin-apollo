# Darwin on Xiaomi Mi 10T (Apollo)

**iOS 27.0.1 (24A446) completed Setup and reached the Home Screen and Settings on the Xiaomi Mi 10T.** On the 6 GiB Apollo handset, one temporary RAM boot (`dec23-dmd`) left Hello with swipe-up, completed Setup with working taps, and opened Settings > General > About (confirmed by handset photos). Live USB logging works. Repeat runs are still pending, so the port is not yet stable. We are continuing the port on UniXNU.

The port uses the iPhone13,1 (iPhone 12 mini) userspace profile on the Snapdragon 865 / SM8250 hardware. Metal through Turnip drives the A650 GPU and reached about 20 completed presentations per second (median, 23 best, at 1080x2400) in the Home Screen run log. The current work is Hello-screen lag (single GPU jobs up to 1.1 s), repeat runs, and Wi-Fi.

- [December 23 source updates and test results](source-updates/2026-12-23/README.md)
- [December 15 source updates and test results](source-updates/2026-12-15/README.md)
- [Bring-up results, source patches, tests and open issues](docs/apollo-progress-2026-12-13.md)
- [iOS 27 profile and upstream pins](os-profiles/ios-27/README.md)
- [Hardware bring-up checklist](docs/bring-up.md)
- [Source references](docs/reference-review.md)
- [Third-party notices](NOTICE.md)

## Source workspace

The upstream device baseline is the `ios27` branch of [Pistachio-Project/UniXNU-apollo](https://github.com/Pistachio-Project/UniXNU-apollo) at `9a3b8b7b53b0fa8d859e40ccd92297f3fadc5b76`. Keep `UniXNU`, `UniXNU-apollo`, `UniXNU-sm8250-common`, and `uefi-apollo` as sibling checkouts and follow the pinned device build instructions. The board file in this repository is the earlier reference. The tested 6 GiB changes are in the [board adaptation patch](docs/apollo-6gb.patch).

## Credits

Thanks to [enesuzun2002](https://github.com/enesuzun2002), creator of UniXNU-apollo, and [mateusseiboth](https://github.com/mateusseiboth), creator of darwin-lisa. This work builds on their projects and on the UniXNU and Pistachio-Project contributors. Codex, Claude Code, and Gemini in Antigravity assisted with implementation, testing, and documentation.

## Collaborator source backup

[Download the working source and read the setup notes](docs/apollo-source-backup.md).
