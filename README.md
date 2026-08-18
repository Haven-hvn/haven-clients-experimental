# haven-clients-experimental

> Build a new Haven app. Get paid when it merges.

This is the **incubator** for Haven clients. Haven is sovereign media: one file `CID` on Filecoin, many apps around it. `haven-dapp`/`haven-mobile` only do `video/*` today — everything else starts **here**.

**One DataDAO = many files.** One token gates a folder of `CIDs` (music, photos, PDFs, datasets, models, 3D).
**One file = many apps.** One `CID` can be opened by many UIs — player, gallery, reader, table, viewer — same bytes, different app.

## Why this repo?

* **Fast to ship:** One folder per app (`clients/<name>/`), any stack (Next.js, Python, Kotlin, WASM).
* **Pays on merge:** This repo is in `haven` `form.json` → every merged PR to `main` counts toward the SLOP pool.
* **Graduates when proven:** Useful apps spin out to their own `Haven-hvn/<name>` repo (like `foc-local-first-android` did).

## Where your app goes

| Repo | What lives there |
|------|------------------|
| `Haven-hvn/docs` | Spec (`ENTITY_SHAPE`, `MEDIA_CONTENT_SPEC`) |
| `haven-aol` | Token gating (VetKD) |
| `haven-dapp` / `haven-cli` / `haven-mobile` / `foc-local-first-android` | Stable `video/*` reference apps |
| **`haven-clients-experimental` (here)** | **New apps for any file type — experimental** |

If it's stable `video/*`, go to the reference repos. Otherwise, build here.

## Structure

```
clients/<name>/
  README.md       # what it opens, how to run, demo CID + gate_token
  HAVEN_SPEC.md   # which fields you read (gate_token, CID, btl)
  src/ or app/    # your code
```

**Ideas to build:**
* `audio-player` — `mp3/flac/wav` player
* `psarc-viewer` — `psarc`/`gp5` guitar tabs
* `photo-gallery` — `image/*` offline-first
* `epub-reader` — `epub`/`pdf` viewer
* `dataset-table` — `csv`/`parquet` table + charts
* `model-loader` — `safetensors`/`onnx` runner
* `3d-viewer` — `gltf`/`glb` viewer

## Rules for every app

1. **Read from Arkiv, fetch from Filecoin.** Get `ipfs_cid`/`piece_cid` from Arkiv (`0x44…0044`), fetch via Filecoin (any of SP `/piece`, FilBeam CDN, IPFS). No private database.
2. **Decrypt with haven-aol if gated.** If `is_encrypted=1`, use `gate_token`/`gate_chain`/`gate_threshold` + VetKD.
3. **Write a README.** Include install steps and one working demo `CID`.

Spec: `Haven-hvn/docs` `entities/ENTITY_SHAPE.md` + `entities/MEDIA_CONTENT_SPEC.md` (code `haven-dapp/src/lib/parse-arkiv-video.ts` is the final word).

## Contributing

1. Copy `clients/_template/` → `clients/<your-app>/`
2. Fill `README.md` + `HAVEN_SPEC.md`
3. Open PR to `main` — merged = counts for SLOP (declare `provider/model/agent`).

Update `Haven-hvn/awesome-haven` when your demo works (`Proposed → Built`).

## When does an app graduate?

* Opens ≥1 file type with a real `CID` demo
* Handles gating if needed
* Has README + screenshot
* No private backend, passes spec review
* Someone will maintain the new repo

Then → new `Haven-hvn/<client>` repo, moved to `awesome-haven` as **Built**.

## Links

* [Awesome Haven — all UIs](https://github.com/Haven-hvn/awesome-haven)
* [Haven docs](https://github.com/Haven-hvn/docs) — spec + `WEB3_PARADIGM.md`
* [haven-aol](https://github.com/Haven-hvn/haven-aol) — gating
* [foc-local-first-android](https://github.com/Haven-hvn/foc-local-first-android) — 3-path Filecoin fetch
