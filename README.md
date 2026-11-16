# Darwin on Xiaomi Mi 10T (Apollo)

This repository tracks the iOS 26 port for the Xiaomi Mi 10T (`apollo`, Qualcomm Snapdragon 865 / SM8250). It starts with the Apollo board description and the work plan for bringing up the kernel, userspace, and peripherals. An Apollo iOS 26 build and hardware boot are pending.

| Path | Contents |
| --- | --- |
| [`dts/apollo.dts`](dts/apollo.dts) | Apollo board reference from the iOS 16.5 fork, with a memory map for the measured 8 GiB variant |
| [`os-profiles/ios-26/`](os-profiles/ios-26/README.md) | Candidate OS and XNU baseline and the revisions a build will need to pin |
| [`docs/reference-review.md`](docs/reference-review.md) | Findings from the two forks and the first integration tasks |
| [`docs/bring-up.md`](docs/bring-up.md) | Arrival checklist, test milestones, and hardware evidence template |
| [`NOTICE.md`](NOTICE.md) | Provenance and license for the imported board file |

## Workspace

Keep `darwin-apollo`, `UniXNU`, `UniXNU-sm8250-common`, and `uefi-apollo` as sibling checkouts. Keep the two research forks available as reference checkouts if you need to compare their source. See the [reference review](docs/reference-review.md) for the pinned snapshots and their roles.

Future UniXNU device integration belongs at the root (`board.toml`, `feeds.toml`, and `configs/`). Apollo board descriptions live in `dts/`. OS-specific configuration and patches live under `os-profiles/`. Put Apollo driver changes under `patches/xnu/` once their XNU base and dependencies are pinned. Keep firmware, IPSWs, disk images, and raw device logs in ignored local directories. Record revisions, hashes, and shareable test summaries in `docs/`.

Start with the [arrival checklist](docs/bring-up.md#when-the-phone-arrives).
