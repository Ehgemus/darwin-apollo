# Apollo source backup for collaborators

This snapshot contains the working source as of December 13, 2026, including local commits' file contents and in-progress edits. Start with the [bring-up report](https://github.com/Ehgemus/darwin-apollo/blob/main/docs/apollo-progress-2026-12-13.md) for the last hardware results, open issues and histories of the driver changes.

Download [the source archive](https://github.com/Ehgemus/darwin-apollo/blob/main/docs/apollo-source-2026-12-13.tar.gz) and [its SHA-256 file](https://github.com/Ehgemus/darwin-apollo/blob/main/docs/apollo-source-2026-12-13.tar.gz.sha256) from the private repository. Repository access is required. From a Git checkout, the two files are in `docs/`.

```sh
sha256sum -c apollo-source-2026-12-13.tar.gz.sha256
tar -xzf apollo-source-2026-12-13.tar.gz
cd apollo-source-2026-12-13
```

Keep the extracted repositories as siblings. `UniXNU-apollo-ios27` contains the board profile, A650 service, display integration, touch code and the test/build entry points. `UniXNU` contains the core, Metal frontend, vendored source for its checked-out driver and kit submodules, and host tools. The remaining directories hold the local SM8250, GPU, display, CPU and storage workspaces. In `source-manifest.json`, each repository has its original HEAD, locally added source files and file hashes. The archive retains files and executable modes. Use the recorded revisions and the source patches on GitHub when you need Git history or want to reapply a specific change.

The unchanged UEFI checkout is referenced at `f072eb80b425299fa3ae306b1b706413a30dcc9c`. Its nested pins are in the manifest. Firmware, build outputs, private logs, partition dumps, credentials and local signing inputs are outside this source snapshot. A full handset build needs the separate inputs described by the upstream build documentation and the local board profile. The archive is suitable for source review and host tests. It has not been qualified as a clean-room handset build.

Two checks you can run from the extracted directory with Python 3 and Clang installed:

```sh
ASAN_OPTIONS=detect_leaks=0 python3 GopFramebuffer-apollo/Test/check-gpu-fallback.py
python3 UniXNU/scripts/check-render-server-recovery-host.py
```
