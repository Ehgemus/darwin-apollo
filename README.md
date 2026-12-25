# Darwin on Xiaomi Mi 10T (Apollo)

**iOS 27.0.1 (24A446) reaches the Home Screen with Wi-Fi, Bluetooth earphones, battery level, and the built-in apps on the Xiaomi Mi 10T.** On the 6 GiB Apollo handset, temporary RAM boots join a WPA2 Wi-Fi network and load web pages in Safari, connect AirPods Pro 3 and play ringtones, show the battery level, and run much more smoothly after fixing core-to-core signals. Several runs completed their full 15 minutes, though the port is still experimental. Live USB logging works. We are continuing the port on UniXNU.

The port uses the iPhone13,1 (iPhone 12 mini) userspace profile on the Snapdragon 865 / SM8250 hardware. Metal through Turnip drives the A650 GPU at 1080x2400. The current work is confirming the saved-Data fix (`load2`, untested), then Bluetooth polish, speakers and microphones, and the SDX55 modem.

- [December 25 source updates and test results](source-updates/2026-12-25/README.md)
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
