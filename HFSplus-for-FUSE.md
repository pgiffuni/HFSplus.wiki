
# HFS Plus Volume Format — Summary

Based on Apple's [Technical Note TN1150: HFS Plus Volume Format](https://developer.apple.com/library/archive/technotes/tn/tn1150.html).

## Overview

HFS Plus (HFS+) is a hierarchical filesystem introduced by Apple to overcome the limitations of the original Macintosh HFS filesystem. HFSX is a related format that supports case-sensitive name comparison.

An HFS+ volume consists of a volume header, allocation structures, and several B-trees that store file and directory metadata. Files can occupy multiple non-contiguous extents, and each file can have both a data fork and a resource fork.

## Main On-Disk Structures

| Structure | Purpose |
|---|---|
| Volume Header | Stores volume properties, allocation information, and locations of principal metadata files. |
| Allocation File | Tracks allocated and free allocation blocks using a bitmap. |
| Extents Overflow File | Maps additional extents when the initial extent descriptors are insufficient. |
| Catalog File | Stores file and directory records, names, parent relationships, and fork descriptors. |
| Attributes File | Stores extended attributes and related metadata. |
| Startup File | Contains boot-related information where applicable. |
| Journal | Records filesystem transactions on journaled volumes. |

The primary volume header is located at byte offset 1024 from the beginning of the volume. An alternate volume header is located near the end of the volume and can help with recovery.

## Allocation and Forks

HFS+ allocates storage in allocation blocks. The Allocation File's bitmap identifies which blocks are in use.

Files and directories are represented by catalog records identified by catalog node IDs (CNIDs). File contents are stored in forks:

- **Data fork:** The primary file contents.
- **Resource fork:** An additional data stream historically used for resources and structured application data.

A fork maps logical bytes to physical storage through extent descriptors. Initial extents are stored in the catalog record; additional extents may be recorded in the Extents Overflow B-tree.

Implementations must handle fragmented files, valid allocation boundaries, and files whose extent mappings require overflow records.

## B-Trees

HFS+ uses B-trees for efficient metadata lookup. The Catalog, Extents Overflow, and Attributes files use this structure.

A B-tree consists of a header node, index nodes, leaf nodes, and map nodes. Leaf records contain indexed information, while index nodes direct searches toward the appropriate leaves.

Important implementation details include:

- Correct parsing of node descriptors and record offsets.
- Correct handling of big-endian on-disk fields.
- Validation of node sizes, record boundaries, and tree links.
- Correct key comparison and ordering.
- Handling trees that span multiple extents.

Malformed trees must be rejected safely rather than trusted to contain valid offsets or pointers.

## Catalog and Names

The Catalog B-tree represents the directory hierarchy. Each catalog key includes a parent directory CNID and a Unicode filename.

Directory records identify directories, while file records describe files and their forks. Directory and file identities are based on CNIDs, not filenames alone.

HFS+ uses a defined Unicode representation, normalization scheme, and comparison behavior. HFSX can use a case-sensitive comparison method. Implementations must follow the volume's format and comparison rules rather than relying solely on the host operating system's filename comparison.

## Attributes and Resource Forks

The Attributes B-tree stores extended attributes and related metadata associated with filesystem objects. Resource forks are separate forks represented in catalog records; they are not simply ordinary attributes.

A userspace filesystem should distinguish the native on-disk representation from the POSIX-facing interface. For example, `com.apple.ResourceFork` is commonly exposed through an extended-attribute interface even though the underlying data resides in the resource fork.

Finder information and compression metadata also require correct handling of their documented storage locations.

## Hard Links

HFS+ supports hard links through special catalog records and private metadata conventions. A filesystem implementation must resolve these records to the underlying object while preserving the correct inode identity and link count.

Hard-link handling should be based on verified format behavior and reference implementations, not assumptions that every catalog file record represents an independent regular file.

## Journaling

Journaled HFS+ volumes use a journal to record filesystem transactions. The volume header indicates whether journaling is enabled, and the journal information block identifies the journal metadata.

A writable implementation must account for journal state before modifying a volume. Journal replay and transaction handling must respect the on-disk format and ordering requirements. A volume with an active or inconsistent journal should not be treated as an ordinary clean, unjournaled volume.

## Consistency and Safe Mounting

A filesystem implementation should validate all on-disk offsets, sizes, extent descriptors, B-tree nodes, and allocation references before using them.

Writable access must preserve consistency between catalog records, extent mappings, allocation metadata, attributes, and journal state. Tools that repair or modify filesystems should only be run against disposable image copies during testing.

## Guidance for HFSplus for FUSE

For the [HFSplus for FUSE project](https://github.com/pgiffuni/HFSplus), TN1150 provides the foundational format reference. Implementation decisions should also be checked against Apple's HFS source code and relevant tests.

Recommended principles:

- Keep format parsing and filesystem logic independent of the FUSE adapter.
- Treat all disk structures as untrusted input.
- Preserve resource forks, extended attributes, hard links, and Unicode naming semantics.
- Handle fragmented forks and Extents Overflow records correctly.
- Respect journal state before allowing writes.
- Distinguish the original HFS+ format from later macOS extensions, including compression and other metadata conventions.

## Primary References

- [Apple TN1150 — HFS Plus Volume Format](https://developer.apple.com/library/archive/technotes/tn/tn1150.html)
- [Apple HFS source code](https://github.com/apple-oss-distributions/hfs)
- [HFSplus for FUSE](https://github.com/pgiffuni/HFSplus)