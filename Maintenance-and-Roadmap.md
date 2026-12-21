# Maintenance and Roadmap

The public catalog is read-only for visitors. The repository owner operates the analysis workflow; public browsing never starts an archive scan. The workflow publishes metadata, not original disk images.

## Analysis modes

The maintainer can use the repository's [Analyze Holmes disks workflow](https://github.com/billlange1968/pd-atari-catalog/actions/workflows/analysis.yml). The workflow is designed for owner-only operation on the main branch.

| Mode | Purpose |
| --- | --- |
| pending | Analyze previously unattempted supported images. |
| retry-errors | Retry failed analysis records. |
| reanalyze-unrecognized | Revisit older unresolved results once per analyzer version, grouping identical prior hashes by format. |
| rescan-match | Independently reanalyze supported disks matching a literal filename or folder substring. |
| inventory-only | Refresh link inventory without fetching disk-image payloads. |
| publish-only | Deploy the committed catalog without accessing the archive. |

Begin with a small batch before larger runs. Batch limits refer to representative downloads in grouped second-pass analysis, so more records may be updated than images downloaded. The runner saves completed batches to the repository. If a run stops after saving checkpoints, a later run resumes from the committed data; publish-only can deploy completed metadata without another archive scan. Larger runs may require significant time and hosting bandwidth. Inventory-only does not automatically detect changed bytes at an existing URL.

## Testing and development

Contributors can review the public source and regression tests. Python 3.10 or later is required for local analysis; the current analyzer uses the standard library. From a local clone, the tests can be run without downloading the archive:

    python -m unittest -v test_analyzer.py test_run_analysis.py

Use synthetic or redistributable fixtures for new parsers. Test good images, malformed directory entries, broken chains, and ambiguous signatures. Do not overwrite the original archive, commit local checkpoints, or upload program binaries. Report reproducible failures and evidence with the original archive path or digest where available.

## Proposed roadmap

1. Validate probable boot disks with a representative manual emulator sample; record configuration and observed outcome, not only a binary pass/fail.
2. Group the remaining unrecognized cases by geometry, shared signatures and hashes; investigate patterns for additional filesystem or loader support.
3. Implement and test DCM, ATX and PRO readers; extend DOS 4 and DOS XE coverage and investigate OS/A+.
4. Build a verified DOS fingerprint registry and improve distinctions between DOS evidence, filesystem compatibility and actual boot behavior.
5. Improve file signatures, duplicate discovery, and language-specific identification where evidence supports it.
6. Explore reproducible emulator-based boot verification and a scalable search index if the metadata catalog grows too large for efficient browser loading.

These are planned improvements, not existing functionality. See [Understanding Results](https://github.com/billlange1968/pd-atari-catalog/wiki/Understanding-Results) for current limits.

## Technical reading

The repository [README](https://github.com/billlange1968/pd-atari-catalog#technical-references) links to Atari DOS, SpartaDOS, disk-format, BASIC and boot-header technical references used in developing the analyzer. See the public [Issues](https://github.com/billlange1968/pd-atari-catalog/issues) for feedback or proposed enhancements.

[Return to Home](https://github.com/billlange1968/pd-atari-catalog/wiki)