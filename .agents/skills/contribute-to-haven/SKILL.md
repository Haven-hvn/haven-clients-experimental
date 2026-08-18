---
name: contribute-to-haven
description: Contribute experimental Haven curations — collections of files gated by one token, many ways to view them.
---

# Contribute to Haven

Build a curation in `Haven-hvn/haven-clients-experimental`. One folder per curation: `clients/<name>/` — a view over **many** `CIDs` (library, gallery, shelf, table, timeline), not a single-file player.

## When to use

Adding a frontend that curates a DataDAO collection. Stable `video/*` → reference repos. Everything else (`audio`, `psarc`, `images`, `documents`, `datasets`, `models`, `3D`) → here.

## How to contribute

1. Copy `clients/_template/` → `clients/<your-client>/`
2. Fill `README.md` (what collection you curate, how to browse, demo `gate_token` + 3-5 `CIDs`) and `HAVEN_SPEC.md` (how you query many entities)
3. Keep it self-contained — any stack
4. Follow Haven rules: query many `CIDs` from Arkiv (`0x44…0044` `arkiv_query(eq("gate_token",…))`), fetch from Filecoin (SP `/piece`, FilBeam CDN, IPFS), decrypt with `haven-aol` if gated, no private database. Spec: `Haven-hvn/docs` `entities/ENTITY_SHAPE.md` + `MEDIA_CONTENT_SPEC.md` (code `parse-arkiv-video.ts` wins).
5. Open PR to `main` — merged = counts for SLOP

## Promotion

Proven apps graduate to `Haven-hvn/<client>` and move to `awesome-haven` as Built.
