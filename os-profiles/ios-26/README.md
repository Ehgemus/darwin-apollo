# iOS 26 profile

This directory will hold the UniXNU OS profile once its exact build is selected. The Lisa fork's host build used the iPadOS 26.5.2 profile (`23F84`) with the XNU 12377 family. That is a candidate reference for Apollo. The target iOS product and build are open.

| Input | Status |
| --- | --- |
| iOS product type, version, and build | Pending selection |
| XNU source tag and full commit | Pending verification against the selected OS profile |
| UniXNU, SM8250 common, and toolchain revisions | Pending compatibility review |
| CPU feature support and kernel/userspace page size | Pending host review and Apollo measurement |
| Local OS input hashes | Pending selection |
| Host build and hardware test evidence | Pending |

Once the target is pinned, create the UniXNU-readable profile using the exact OS build in its ID. Record the compiler and linker version, kernel configuration, and SHA-256 of each local input and resulting image with each build.
