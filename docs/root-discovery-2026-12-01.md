# Root-device discovery investigation, 2026-12-01

The kernel now completes machine_lockdown with the saved use_contiguous_hint=0 board option. This investigation follows the next checkpoint, BSD setconf, using fastboot boot images and read-only Android storage access.

## Immediate failure

The first [root trace](../evidence/2026-12-01/root-trace.txt) enters IOFindBSDRoot and stops in its initial IOBSD matching wait. That wait runs before root-device matching. A [watchdog-disabled comparison](../evidence/2026-12-01/root-wdt-off.txt) does not change the result, so the original timing-based watchdog explanation is unsupported.

The [direct persistent panic capture](../evidence/2026-12-01/root-panic.txt) then shows a kernel data abort at 0.278 seconds. The relocated PC 0xfffffff00afade60 corresponds to native vfs_fsadd+0x368 (0xfffffff0075ede60), and LR corresponds to vfs_fsadd+0x2cc. The faulting instruction stores a filesystem callback into the operation vector using vdesc_offset as its index. The index is 0x1010144, outside the vector.

The descriptor pointer is 0xfffffff00b890900. In this emitted collection it falls inside native zone_array. In the original 24A446 collection, the corresponding unslid object at 0xfffffe000b890900 has a name-pointer fixup to the string vnop_searchfs. The merged symbol map has no entry for that descriptor, so its old address was preserved instead of redirected to native vnop_searchfs_desc. Registering the filesystem reads unrelated data as the vector index and faults.

## Mapping correction

The device merge_fileset_maps.py now verifies vnode descriptor identities through their readable-name pointer fixups and the native descriptor symbols. It checks 63 original/native identities and adds the single missing vnop_searchfs_desc mapping. Duplicate identities and existing conflicting mappings are rejected.

Host prelink succeeds with 18348 function and 799 data mappings. A deliberately conflicting searchfs target is rejected. The emitted imported pointer is checked to target the relocated native descriptor at 0xfffffff00b846be8. The native diagnostic source is commit 97d6c210153b7245eaa52f03836c63de4a7322ee; the mapping correction is commit d8e07d07e0ed05e7a785fb0059e70d69cc78a5b1 on apollo-6gb.

The [corrected RAM boot](../evidence/2026-12-01/root-vnop.txt) completes IOBSD matching at 0.279 seconds, returns from chosen/RAMDisk parsing and dictionary construction, and reaches waiting for root service. The earlier data abort is absent. The kernel performs its timed reset and Android reconnects after 72 seconds; sys.boot_completed returns 1. This verifies the immediate registration fix. There is no root mount or userspace result.

The [artifact and validation manifest](../evidence/2026-12-01/root-vnop-manifest.json) pins the tested image and kernel hashes. Apply [apollo-root-discovery.patch](../patches/device/apollo-root-discovery.patch) after the existing 6 GiB and lockdown patches. The patch includes persistent diagnosis, mapping completion, historical-layout comments and updated evidence.

## Storage inputs

The [read-only geometry record](../evidence/2026-12-01/root-storage-geometry.json) is validated against both GPT copies. Disk LUN0 has 30935040 blocks of 4096 bytes. Partition 34, userdata, occupies LBAs 2883584 through 30935034 (114898743296 bytes). There is no darwin or unixnu partition. Raw GPT backups stay in the private local baseline directory.

The inherited board userdata window, LBAs 25691904 through 30935034, is the upstream author's carved layout. On this phone those blocks are part of Android userdata. The board comments and porting record now distinguish those historical values from this handset's measurements.

The service snapshot shows ArmDTPlatform, ArmCpu, IOResources and AppleImage4. It has no storage IOMedia. The selected build has RamBlock but no SM8250 UFS provider. The chosen root-matching property requests IOMedia UUID 2F8E6EED-68D5-4261-B8A3-12571BAA2DD4; that inherited profile UUID is not verified against an actual staged iPhone system image. The host IPSW cache currently contains kernel/trust inputs, not OS or SystemOS images.

Storage work therefore needs a read-only SM8250 storage provider or a separately bounded RAM-backed root fixture, actual original OS inputs with verified volume identities, and a reviewed layout before any on-device installation. No partition changes or filesystem image writes were made during this investigation.

The evidence record is committed at ff5f07b1f82f1f492c39fd8fffdb352896906c25. The structured porting checker passes all 14 areas. All three exported device patches apply in order to the pinned upstream and reproduce the changed files byte for byte.
