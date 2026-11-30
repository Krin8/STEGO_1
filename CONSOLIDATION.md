# STEGO repository consolidation

## Canonical home

The canonical repository is [`Krin8/STEGO_1`](https://github.com/Krin8/STEGO_1),
branch `main`. It keeps the current project routes together and links the
reader to the AMOS reports in `reports/amos/`.

## User-owned repositories considered

- `Krin8/Stego-Chaos` — current working snapshot `7e3ad25d`.
- `Krin8/stego` — local main snapshot `339a91ee`; its shared source files are
  duplicates and are kept once.
- `Krin8/STEGO_1` — canonical main before consolidation `e8f5e284`.

The older repositories were not deleted or rewritten. Their histories remain
available as backups; this consolidation combines the usable project tree, not
the full Git histories.

## Added or retained

- The latest `STEGO_1` README and AMOS guide/reports were retained.
- Added the six `src/tests/` source files and the two `segment_ct.py` support
  scripts that were missing from the canonical tree.
- Retained the canonical `src2/` clean-teacher changes and the user-specific
  `src_eagle/` experiment already present in `STEGO_1`.
- Kept the canonical `.gitignore` and its allow-list for required small
  metadata unchanged.
- Where legacy `src/` files differed in platform-specific multiprocessing
  setup, the existing `STEGO_1` versions were kept rather than changing runtime
  behavior during consolidation.

## Kept separate or left local

The following upstream or collaborator-owned repositories were not modified or
copied: `mhamilton723/STEGO`, `MICV-yonsei/EAGLE`, and
`samvk12/Stego_work`. The standalone local clones were left untouched.

Raw medical images, labels, prediction masks, feature caches, model checkpoints,
training logs, and large machine-local audit outputs are not part of this
consolidated GitHub tree. They remain in their existing local locations. The
selected AMOS outcome summaries are in `reports/amos/`; those reports explain
the successful test result, the development-only head comparison, and the
limitations of each result.

## Reading order

1. [`README.md`](README.md) for project setup and route navigation.
2. [`reports/amos/README.md`](reports/amos/README.md) for the concise successes,
   failures, and scope differences.
3. The Round 33 and Round 36 reports linked from that guide for detailed
   metrics and caveats.
