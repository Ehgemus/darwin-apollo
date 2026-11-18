# Darwin on Xiaomi Mi 10T (Apollo)

The target is **iOS 27**, starting from the upstream **iOS 27.0.1 (24A446)** profile for the Xiaomi Mi 10T (`apollo`, Snapdragon 865 / SM8250).

Our device baseline is Pistachio-Project/UniXNU-apollo's `ios27` branch at `9a3b8b7b53b0fa8d859e40ccd92297f3fadc5b76`. Its authors report a kernel boot reaching `machine_lockdown`. Storage and userspace bring-up remain open. Our own handset tests are pending. See the [upstream README](https://github.com/Pistachio-Project/UniXNU-apollo/blob/9a3b8b7b53b0fa8d859e40ccd92297f3fadc5b76/README.md) and [porting record](https://github.com/Pistachio-Project/UniXNU-apollo/blob/9a3b8b7b53b0fa8d859e40ccd92297f3fadc5b76/porting.toml).

| Path | Contents |
| --- | --- |
| [`os-profiles/ios-27/`](os-profiles/ios-27/README.md) | Selected upstream profile, source revisions, and unresolved inputs |
| [`docs/reference-review.md`](docs/reference-review.md) | iOS 27 branch review and supporting research references |
| [`docs/bring-up.md`](docs/bring-up.md) | Arrival checklist and hardware test milestones |
| [`dts/apollo.dts`](dts/apollo.dts) | Earlier Apollo board reference measured on an 8 GiB unit |
| [`NOTICE.md`](NOTICE.md) | Imported board file attribution and license |

## Source workspace

Use the upstream device repository as the source for the build configuration, patches, and scripts. These preparation notes track our work and hardware evidence.

```sh
git clone --branch ios27 https://github.com/Pistachio-Project/UniXNU-apollo.git UniXNU-apollo
git -C UniXNU-apollo checkout --detach 9a3b8b7b53b0fa8d859e40ccd92297f3fadc5b76
```

Keep `UniXNU`, `UniXNU-apollo`, `UniXNU-sm8250-common`, and `uefi-apollo` as sibling checkouts. The upstream instructions use the `ios27` branches of SM8250 common and UEFI. Pin their exact revisions and the compatible UniXNU/toolchain revisions before building. Follow the pinned upstream README for build commands and read its AGENTS.md before editing its source.

Keep firmware, IPSWs, disk images, and raw logs in ignored local directories. Record input hashes, revisions, and test summaries with each run. Start with the [arrival checklist](docs/bring-up.md#when-the-phone-arrives).
