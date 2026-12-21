# Understanding Results

Analysis results describe what the current software can infer from disk bytes. They are not declarations that a disk is damaged or that a particular DOS version is installed.

## Status definitions

| Status | Meaning |
| --- | --- |
| Indexed | A supported filesystem was identified and its directory was read without reported parsing warnings. |
| Partial | A supported filesystem was recognized but some metadata or file chains may have warnings or limitations. |
| Probable boot | Plausible Atari boot-header/loader evidence was detected, but no supported directory was validated. Bootability has not been verified in an emulator. |
| Blank | The decoded disk payload is entirely zero-filled. This is not a general disk-damage test. |
| Unrecognized | No supported filesystem, blank payload or sufficiently plausible boot evidence was identified. The image may be valid, custom-formatted, protected, or damaged. |
| Unsupported | The container is inventoried but its decoder is not implemented. |
| Error | Downloading or decoding failed, for example due to invalid geometry or a transient read problem. |
| Pending | The supported image is awaiting analysis. |

## Supported containers and filesystems

| Format or filesystem | Current capability |
| --- | --- |
| ATR, common XFD geometries; gzip-wrapped ATR/XFD | Decoded and checked for supported geometry. |
| DOS 1 | Legacy 720-sector layout. |
| DOS 2.x and DOS 2.5 | Standard directory and file-chain structures, including enhanced density. |
| MyDOS-compatible | Supported file links and subdirectories. |
| SpartaDOS-compatible | Supported sector maps and directory structures, including subdirectories. |
| DOS 3 | Supported 720/1040-sector directory and block chains. |
| DOS 4 | Limited tested 720-sector mode 0x52; other modes need work. |
| DOS XE | Supported volume and root-directory/file-label recognition; other geometries and subdirectories need further testing. |
| DCM, ATX, PRO | Inventoried, not currently decoded. |
| OSS OS/A+ 4 and other custom filesystems | Not currently decoded. |

Standalone program files and arbitrary ZIP/ARC archives are outside this version's disk-image inventory. Deleted-file recovery and exhaustive copy-protection analysis are not implemented.

## Confidence and evidence

A compatible filesystem does not necessarily identify the exact DOS used to create or boot a disk. A data disk may have no operating system. System-file version strings can be inherited or modified. Treat reported DOS labels as evidence, not absolute identities.

File classification can range from structurally validated content to recognizable text patterns or filename-based hints. Labels with low confidence or marked unverified should be checked manually. Unknown is preferable to an unsupported claim.

## Probable boot is not verified boot

The second pass reduced the unrecognized count substantially by recognizing plausible boot metadata. The status is intentionally provisional: a plausible header is not proof that execution succeeds. Emulator testing with appropriate machine configuration, disk format and settings is a future validation step. Some disks will have a custom loading scheme, and others may require a specific OS or emulator configuration.

[Return to Home](https://github.com/billlange1968/pd-atari-catalog/wiki) · [Using the Catalog](https://github.com/billlange1968/pd-atari-catalog/wiki/Using-the-Catalog)