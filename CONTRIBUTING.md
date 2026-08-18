# Contributing to haven-clients-experimental

PRs welcome — this is the low-friction SLOP testbed for Haven L7.

## Add a client

1. Copy `clients/_template/` → `clients/<your-name>/` (kebab-case).
2. Fill `README.md` (run steps + demo CID) and `HAVEN_SPEC.md`.
3. Keep code self-contained; any stack allowed (Next.js, Python CLI, Kotlin, WASM...).
4. Open PR to `main`. Keep PRs small and focused; merged PRs count for SLOP `haven`.

## Rules

- CID-only body (`ipfs_cid`/`piece_cid` via Arkiv `0x44…0044`), Filecoin retrieval, VetKD decrypt if `is_encrypted=1`.
- No private backend (`Datastores:0`).
- One client per `clients/<name>/` folder.

## Promotion

When a client is used by a real DataDAO and meets promotion criteria in `README.md`, open an issue to graduate it to `Haven-hvn/<client>`.

Also update https://github.com/Haven-hvn/awesome-haven (move Proposed → Built).
