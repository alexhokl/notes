- [Bcachefs](#bcachefs)
  * [Links](#links)
  * [Notes](#notes)
  * [Features](#features)
___

# Bcachefs

## Links

- [Bcachefs](https://bcachefs.org/)
- [Wikipedia](https://en.wikipedia.org/wiki/Bcachefs)

## Notes

- included in Linux 6.7 kernel in January 2024

> [!NOTE]
> Bcachefs was removed from the mainline Linux kernel in v6.18 (late 2025) and
> is now maintained out-of-tree (distributed via DKMS and distro packages).
>
> It dropped the "experimental" label in mid-2026 (v1.38.6+), though caution and
> backups are still advised due to its out-of-tree kernel status.

## Features

- copy-on-write
- caching
- full file-system encryption
  * using the ChaCha20-Poly1305 cipher
- native compression
  * via LZ4, gzip and Zstandard
- checksums
  * CRC32C and 64-bit checksums
- it can span block devices including in RAID configurations
- snapshots
  * not implemented by cloning a copy-on-write tree, but by adding a version
    number to filesystem objects
