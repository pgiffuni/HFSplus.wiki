# HFS Plus Volume Format — Reference and Implementation Notes

This page summarizes the most important information from Apple's **Technical Note TN1150, "HFS Plus Volume Format"**, for the implementation of HFS+ and HFSX support in HFSplus.

**Primary reference:** Apple, [Technical Note TN1150: HFS Plus Volume Format](https://developer.apple.com/library/archive/technotes/tn/tn1150.html)

TN1150 is an on-disk format specification, not a filesystem API specification. It was specifically intended for developers implementing HFS+ support on other platforms and for disk-recovery utilities.

For HFSplus, TN1150 should be used together with the current Apple HFS source tree:

- `apple-oss-distributions/hfs`
- HFSplus's Rust implementation and its `docs/source-map.md`
- the existing HFSplus test corpus
- independent validation with `fsck.hfsplus` where appropriate

The Apple source is particularly important for behavior that TN1150 describes only incompletely, especially attributes, journaling, hard links, timestamps, Unicode handling, and filesystem mutation.

---

# 1. What HFS+ Is

HFS+ ("Mac OS Extended") was introduced with Mac OS 8.1 as an evolution of HFS.

The major format changes include:

| Feature | HFS | HFS+ |
|---|---|---|
| Allocation block number | 16-bit | 32-bit |
| Maximum filename | 31 characters | 255 Unicode characters |
| Filename representation | MacRoman-oriented | Unicode |
| Catalog node size | 512 bytes | typically 4 KiB or larger |
| Maximum file size | 2 GiB | up to 2^63 bytes |
| Metadata | fixed HFS structures | extended metadata/Attributes File |
| Startup support | System Folder | dedicated startup file |

HFS+ uses allocation blocks as its fundamental allocation unit. Allocation blocks are powers of two and are at least 512 bytes. The allocation-block number is a 32-bit value.

The filesystem should therefore be thought of as a collection of interdependent on-disk structures rather than simply as a directory tree plus file data.

---

# 2. High-Level Volume Layout

An HFS+ volume contains:

1. Volume header
2. Allocation file
3. Catalog file
4. Extents Overflow File
5. Attributes File
6. Startup File
7. User file forks
8. Unused space

The five special files are:

- Allocation File
- Extents Overflow File
- Catalog File
- Attributes File
- Startup File

These special files are themselves represented by forks and their initial extents are described directly by the volume header.

Conceptually:

```text
HFS+ volume
│
├── reserved area / boot blocks
│
├── Volume Header
│
├── special files
│   ├── Allocation File
│   ├── Extents Overflow File
│   ├── Catalog File
│   ├── Attributes File
│   └── Startup File
│
├── user file data/resource forks
│
├── free space
│
├── Alternate Volume Header
│
└── reserved trailing area