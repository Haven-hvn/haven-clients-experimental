# haven-clients-experimental

> Build a new Haven app. Get paid when it merges.

This is the **incubator** for Haven clients. Haven is sovereign media: **collections of files** (`CIDs` on Filecoin) gated by one token, many ways to curate them. `haven-dapp`/`haven-mobile` only do `video/*` today — everything else starts **here**.

**One DataDAO = many files.** One token gates a collection — music library, photo set, ebook shelf, dataset series, model pack. People don't care about one file; they care about the collection and how you curate it.
**One collection = many curations.** Same `CIDs`, different views — gallery vs timeline vs library vs table vs map — each app is a curation of many files, not a player for one file.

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
clients/<name>/              # one curation of a DataDAO collection
  README.md       # what collection it curates, how to browse, demo gate_token + 3-5 CIDs
  HAVEN_SPEC.md   # which fields you read, how you query many entities (gate_token, btl)
  src/ or app/    # your code
```

**Curations to build (each over many files):**
* `music-library` — library + playlists over many `audio/*` CIDs
* `guitar-collection` — tab grid over many `psarc`/`gp5`
* `photo-gallery` — grid + lightbox over many `image/*`
* `ebook-shelf` — shelf + search over many `pdf`/`epub`
* `dataset-catalog` — table + filters over many `csv`/`parquet`
* `model-registry` — cards over many `safetensors`/`onnx`
* `3d-collection` — browser over many `gltf`/`glb`

## Rules for every app

1. **Read many from Arkiv, fetch from Filecoin.** Query `arkiv_query(eq("gate_token",…))` over many entities, get `ipfs_cid`/`piece_cid` per file, fetch via Filecoin (any of SP `/piece`, FilBeam CDN, IPFS). No private database.
2. **Decrypt with haven-aol if gated.** If `is_encrypted=1`, use `gate_token`/`gate_chain`/`gate_threshold` + VetKD per file.
3. **Write a README.** Include install steps and a demo collection — `gate_token` + 3-5 `CIDs` that show curation (library, gallery, timeline, table).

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
