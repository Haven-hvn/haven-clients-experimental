---
name: contribute-to-haven
description: Contribute experimental Haven L7 clients — ship a UI around any File CID in haven-clients-experimental.
---

# Contribute to Haven

Build a new Haven app in `Haven-hvn/haven-clients-experimental`. One folder per app: `clients/<name>/`.

## When to use

Adding a frontend or tool that opens Haven files. Stable `video/*` → reference repos. Everything else (`audio/psarc`, `images`, `documents`, `datasets`, `models`, `3D`) → here.

## How to contribute

1. Copy `clients/_template/` → `clients/<your-client>/`
2. Fill `README.md` (what it opens, how to run, demo `CID` + `gate_token`) and `HAVEN_SPEC.md`
3. Keep it self-contained — any stack
4. Follow Haven rules: read `CID` from Arkiv (`0x44…0044`), fetch from Filecoin (any of SP `/piece`, FilBeam CDN, IPFS), decrypt with `haven-aol` if gated, no private database. Spec: `Haven-hvn/docs` `entities/ENTITY_SHAPE.md` + `MEDIA_CONTENT_SPEC.md` (code `parse-arkiv-video.ts` wins).
5. Open PR to `main` — merged = counts for SLOP

## Promotion

Proven apps graduate to `Haven-hvn/<client>` and move to `awesome-haven` as Built.
