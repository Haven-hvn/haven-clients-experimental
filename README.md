# haven-clients-experimental

> **SLOP testbed for Haven L7 clients** — incubate experimental UIs around the same file `CID` before they graduate to standalone repos/projects.

Like `haven-dapp`/`haven-mobile` are `video/*`-only today, this repo is where `audio/*`, `images`, `documents`, `datasets`, `models`, `3D`, `archives` clients get built fast — many UIs competing around the same `ipfs_cid`/`piece_cid` via Filecoin + `haven-aol` VetKD.

## Why an incubator?

* **Haven is L7 (application layer)** — same file `CID`, many clients (`Datastores:0`, no private backend). Headers live ephemeral in Arkiv L3 `0x44…0044` (`btl`/`EXPIRE`), bodies durable on Filecoin.
* **SLOP rule:** only merged PRs to `integrationBranch: main` in `form.json:repositories[]` count. This repo **is** listed under `haven` project → every merged PR here counts toward `haven` rewards while you iterate.
* **Promotion path:** when a client proves useful (real users, stable `content_mime_type` coverage, passes review), it **graduates** to its own `Haven-hvn/<client>` repo and optionally its own SLOP project with dedicated pool — same pattern as `foc-local-first-android` splitting from `haven-mobile`.

## What belongs here vs. core repos

| Repo | Scope |
|------|-------|
| `Haven-hvn/docs` | Protocol source of truth (`ENTITY_SHAPE`, `MEDIA_CONTENT_SPEC`) |
| `haven-aol` | VetKD gating (`dciac-…qlzuq`) |
| `haven-dapp` / `haven-cli` / `haven-mobile` / `foc-local-first-android` | Reference **stable** `video/*` clients |
| **`haven-clients-experimental` (this repo)** | **Experimental** clients for any `content_mime_type` — breakable, fast-moving |

If your client is `video/*` and stable, contribute to the reference clients. Everything else starts here.

## Structure

```
/clients/<name>/       # one folder per experimental client
  README.md            # what CID types it handles, how to run, demo CID
  src/ or app/         # your code (any stack: Next.js, CLI, Android, WASM...)
  HAVEN_SPEC.md        # which ENTITY_SHAPE fields you read (gate_token, cid, btl)
```

Examples (not yet built — add yours):

* `clients/audio-player/` — `audio/*` (`mp3/flac/wav`) via `arkiv_query` + VetKD decrypt
* `clients/psarc-viewer/` — `psarc`/`gp5` tab renderer
* `clients/photo-gallery/` — `image/*` offline-first with `foc-cache`
* `clients/epub-reader/` — `application/epub+zip` + `pdf.js`
* `clients/dataset-table/` — `csv/parquet` viewer + chart builder
* `clients/model-loader/` — `safetensors/onnx` inference card
* `clients/3d-viewer/` — `gltf/glb` scene composer

## Rules (same for every client)

1. **CID-only body** — read `ipfs_cid`/`piece_cid`/`encrypted_cid` from Arkiv entity (`0x44…0044`), fetch via Filecoin (SP `/piece`, FilBeam CDN, or IPFS). No private DB.
2. **Decrypt via `haven-aol`** if `is_encrypted=1` — `gate_token`/`gate_chain`/`gate_threshold` + VetKD per `cid/epoch`.
3. **No shared backend** — `Datastores:0`. Filecoin + `eth_call` + `ecrecover` only.
4. Each client keeps its own `README.md` with run instructions and at least one demo `CID`/`gate_token`.

## Contributing

PRs welcome — docs-only PRs count! To add a client:

1. Create `clients/<your-client>/` with `README.md` + `HAVEN_SPEC.md`.
2. Keep `awesome-haven` in sync: add a link under `Proposed → Built` once demo works.
3. Open PR to `main` — merged PRs count for SLOP `haven` (declared model + aggregate usage via `slop.cash` skill when live).

## Promotion criteria

A client graduates when it has:

* working retrieval for ≥1 `content_mime_type` (with real `CID` demo),
* VetKD decrypt path if gated DataDAO,
* README with install/run + screenshot/demo,
* no private backend, passes `haven-aol`/`docs` spec review,
* maintainer willing to own new repo.

Graduation = new repo `Haven-hvn/<client>` (add to `form.json:repositories` or new SLOP `form.json`), migrated history, entry in `awesome-haven` as **Built**.

## Links

* [Awesome Haven — directory of all UIs](https://github.com/Haven-hvn/awesome-haven)
* [Haven docs — ENTITY_SHAPE / MEDIA_CONTENT_SPEC](https://github.com/Haven-hvn/docs)
* [haven-aol — VetKD gating](https://github.com/Haven-hvn/haven-aol)
* [Filecoin Onchain Cloud — 3 retrieval paths](https://github.com/Haven-hvn/foc-local-first-android)
