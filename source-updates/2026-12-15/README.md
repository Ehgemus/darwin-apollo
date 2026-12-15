# Apollo source update for December 15, 2026

The Mi 10T streams XNU logs to Linux over USB and accepts physical taps on the iOS 27.0.1 Hello screen. The information panel opened and closed in testing. Swipe navigation remains unverified.

## Changes and results

- The source update adds live USB CDC ACM, attaches the Novatek touchscreen to the HID event driver, restores the reference iPhone13,1 button layout, and adds A650 diagnostics and an optional below-4-GiB GPU address range.
- Gemini ran the restored button-layout image and two diagnostic images. The second diagnostic caught a renderer submit entry with zero handle and GPU address despite a nonzero length. The kernel rejected it. The run reached its timed reset with 1,755 GPU presentation completions.
- Gemini's Turnip change clears a retired buffer object's slot before the handle can be reused. It targets a race consistent with the invalid submit entry. The rebuilt frontend and handset test are pending. GPU hangs and SpringBoard restarts remain open.

## Apply to the December 13 source backup

Extract the [collaborator source backup](../../docs/apollo-source-backup.md). Keep the component directories as siblings. From the extracted workspace root, set `update` to the absolute path of this directory in your GitHub checkout, then run:

```sh
for repo in UniXNU-apollo-ios27 Adreno740-apollo-shared GopFramebuffer-apollo UniXNU; do
    git -C "$repo" apply --check "$update/$repo.patch" || exit
done
for repo in UniXNU-apollo-ios27 Adreno740-apollo-shared GopFramebuffer-apollo UniXNU; do
    git -C "$repo" apply "$update/$repo.patch" || exit
done
```

The UniXNU overlay records the Turnip patch in the Mesa patch manifest. Rebuild the frontend with Xcode and the iPhoneOS 27.2 SDK, then stage fresh volatile RAM inputs for hardware testing.

The source patches passed apply checks against the December 13 snapshot. The Mesa patch sequence applied to the Darwin backend, and USB, touch, and A650 submission host checks passed.
