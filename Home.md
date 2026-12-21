# Holmes Collection: Atari 8-bit Disk Catalog

A software preservation and discovery project that makes the Holmes Atari 8-bit disk-image collection searchable without changing the original archive. It helps users discover programs, source code, utilities, games, and documentation stored on decades-old disk images.

**[Browse the searchable catalog](https://billlange1968.github.io/pd-atari-catalog/)** · [Original Holmes archive](https://langesite.com/Holmes/index.html) · [Project source](https://github.com/billlange1968/pd-atari-catalog)

## What the project does

- Inventories links to Atari 8-bit disk images in the existing public archive.
- Reads supported disk containers and recognizes supported filesystem structures.
- Identifies DOS evidence and enumerates readable directory entries, including file paths, sizes, file types, and classification confidence where available.
- Searches and filters the catalog by disk or file name, collection, filesystem, file type, format, and analysis status.
- Recognizes probable boot disks separately from disks whose layout is still unknown.
- Provides direct links to the original disk images and CSV exports for research and manual review.

## Wiki guide

| Page | What it covers |
| --- | --- |
| [Using the Catalog](https://github.com/billlange1968/pd-atari-catalog/wiki/Using-the-Catalog) | Searching, filters, disk details, CSV reports, and manual sampling. |
| [How Analysis Works](https://github.com/billlange1968/pd-atari-catalog/wiki/How-Analysis-Works) | Inventory, disk readers, filesystem recognition, file classification, and publishing. |
| [Understanding Results](https://github.com/billlange1968/pd-atari-catalog/wiki/Understanding-Results) | Supported formats, status definitions, confidence, and limitations. |
| [Maintenance and Roadmap](https://github.com/billlange1968/pd-atari-catalog/wiki/Maintenance-and-Roadmap) | Owner-operated scans, checkpoints, testing, and planned improvements. |

## Project progress

The initial full pass inventoried 13,724 disk-image links. A later second-pass snapshot showed 6,868 indexed directories, 99,369 discovered file entries, 4,927 probable boot disks, 911 unrecognized disks, and 967 unsupported images. These are historical figures, not a live counter; see the dashboard for the latest numbers.

## Preservation principles

The catalog is a metadata index, not a replacement for the original archive. Scanning is read-only: original disk images remain at their source. The project does not execute disk contents during static analysis, upload original program binaries into this repository, or claim all material is public domain. File type and DOS identification are evidence-based and may be uncertain. Rights remain with their respective holders.

Feedback about misidentified disks and file types is welcome through the repository's [Issues](https://github.com/billlange1968/pd-atari-catalog/issues).