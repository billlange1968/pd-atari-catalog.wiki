# How Analysis Works

The project uses a static, read-only Python analyzer and a GitHub Pages search interface. No database server is required for visitors.

## Pipeline

1. **Inventory:** Read links from the public Holmes archive index; identify recognized disk-image extensions and maintain a distinct URL inventory. Inventory does not imply that every format is decodable.
2. **Fetch:** Read supported disk images from their original URLs. Gzip-wrapped supported images are expanded within the analyzer's size limits. Raw bytes are processed in memory.
3. **Validate:** Check container structure, sector size, sector count and payload alignment; calculate a SHA-256 digest of the downloaded image. Report geometry or decoding issues rather than guessing silently.
4. **Recognize:** Test supported filesystem structures. A valid directory and file-chain structure provide stronger evidence than an image's name. DOS system-file labels or configured boot-file references are recorded as clues when present.
5. **Enumerate:** Follow supported directory entries and file chains, including subdirectories where implemented. Invalid chains and other anomalies can generate partial results and warnings.
6. **Classify files:** Inspect content signatures and structural patterns first; fall back to clearly identified filename-extension heuristics. Leave uncertain types unknown rather than assuming a language from a filename.
7. **Handle non-directory disks:** If no supported filesystem is recognized, detect all-zero payloads or collect evidence for a probable Atari boot disk. Other cases remain unrecognized.
8. **Publish:** Store metadata in catalog.json. The browser loads this data and performs search, filtering, sorting, detail display and CSV export locally. The original disk bytes are not published in the repository.

## File-type recognition

Examples include validated Atari BASIC SAVE-format files, BASIC listings, ACTION! source patterns, 6502 assembly source, Atari segmented executables, ASCII or ATASCII text, archive signatures, and filename-based classifications. A compiled program generally cannot be identified as BASIC, ACTION!, assembly or another source language solely from its machine code.

## Incremental analysis

The local collector keeps a SQLite checkpoint; the hosted runner resumes from committed catalog metadata. Checkpoints preserve completed work so an interrupted run does not have to start over. On a second pass, previously unrecognized records with the same prior SHA-256 and container format can share a representative analysis result, provided the re-fetched representative still has its previous digest. Other members are presumed unchanged: a focused rescan can verify each URL independently.

## Source layout

| Component | Responsibility |
| --- | --- |
| analyzer.py | Container handling, filesystem readers, boot evidence and file classification. |
| build_catalog.py | Inventory, downloading, local checkpointing and JSON creation. |
| run_analysis.py | Batch selection, resumable hosted analysis and checkpoint publication. |
| catalog.json | Searchable inventory and analysis metadata. |
| index.html, app.js, style.css | Public browsing interface. |
| test_analyzer.py, test_run_analysis.py | Regression and batch-control tests. |
| .github/workflows/analysis.yml | Owner-operated analysis and website deployment. |

[Return to Home](https://github.com/billlange1968/pd-atari-catalog/wiki) · [Understanding Results](https://github.com/billlange1968/pd-atari-catalog/wiki/Understanding-Results)