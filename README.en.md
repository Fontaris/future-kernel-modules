# future-kernel-modules

[简体中文](README.md) | **English**

This repository contains precompiled GT V2.1 Linux kernel modules (`.ko` files), organized by kernel version.

## File inventory

| Kernel version label | Module file |
| --- | --- |
| 4.9.186 | [4.9.186.ko](GT-V2.1/4.9.186/4.9.186.ko) |
| 4.14.186 | [4.14.186.ko](GT-V2.1/4.14.186/4.14.186.ko) |
| 4.19.157 | [4.19.157.ko](GT-V2.1/4.19.157/4.19.157.ko) |
| 5.4 | [5.4.ko](GT-V2.1/5.4/5.4.ko) |
| 5.10 | [5.10.ko](GT-V2.1/5.10/5.10.ko) |
| 5.15 | [5.15.ko](GT-V2.1/5.15/5.15.ko) |
| 6.1 | [6.1.ko](GT-V2.1/6.1/6.1.ko) |
| 6.6 | [6.6.ko](GT-V2.1/6.6/6.6.ko) |

## Compatibility and safety

The directory names are existing version labels, not compatibility guarantees for every kernel or device with the same version. The repository does not currently include module source code, build configurations, target architecture information, or reproducible build instructions. The module functionality, security, and compatibility cannot be established solely from the filenames. Unknown kernel modules may destabilize a system; do not load unverified binaries on production systems.

## License and provenance

The repository does not currently contain a separate license file, source code, or upstream provenance information. Public visibility alone does not grant permission to freely use, modify, or redistribute these files. This documentation does not constitute a license or grant of permission.
