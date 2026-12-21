# Using the Catalog

Open the [Holmes Collection catalog](https://billlange1968.github.io/pd-atari-catalog/). No account or installation is needed to browse the public site.

## Search

The search field matches disk names, archive paths, internal filenames, detected filesystems, DOS evidence and file-type metadata. Start with a broad term, then narrow the result using filters. For example, search for a favorite game title, a utility filename such as DOS.SYS, or a programming language such as ACTION!.

| Filter | Purpose |
| --- | --- |
| Collection | Narrow the results to an archive collection or folder grouping. |
| Filesystem | Find disks with a particular recognized filesystem or unknown/custom layout. |
| File type | Find disks containing a selected classified file type. |
| Scan status | Distinguish indexed, partial, probable boot, unrecognized, unsupported, and other results. |
| Format | Narrow to a disk container such as ATR or XFD. |

Filters can be combined. The sort menu offers analyzed-first, alphabetical, and most-files ordering. A matching disk may contain many files; a search result is a disk record, not necessarily a single matching file.

## Open a disk record

Select a disk image from the results to see its recorded details. These may include:

- Archive path and original disk-image link.
- Container, size, sector geometry, and SHA-256 digest.
- Analysis status, filesystem, DOS clues, and warnings.
- Directory entries with paths, file types, sizes, and confidence or evidence where available.

Not every disk will have a readable directory. A probable boot disk may contain a game or custom loader without a standard DOS directory. See [Understanding Results](https://github.com/billlange1968/pd-atari-catalog/wiki/Understanding-Results).

## CSV exports

- **Export CSV** exports the current filtered disk results.
- **Unrecognized CSV** exports the live unrecognized list, including original image links, disk geometry and SHA-256 where known, and columns intended for manual review.

Open the [unrecognized-only view](https://billlange1968.github.io/pd-atari-catalog/?status=unrecognized) to investigate remaining cases. Downloading a CSV does not modify the catalog.

## Manual sampling

For a preservation-oriented review, select samples from different archive folders, geometries, and hashes. Record whether an image boots in a suitable Atari emulator, whether a directory can be read, the emulator configuration and any observed DOS or loader. A failed boot with one configuration does not prove a disk is corrupt. Keep notes separate from the automatically inferred classification. Report reproducible findings through [Issues](https://github.com/billlange1968/pd-atari-catalog/issues).

[Return to Home](https://github.com/billlange1968/pd-atari-catalog/wiki)