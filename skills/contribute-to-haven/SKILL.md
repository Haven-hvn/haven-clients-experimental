---
name: contribute-to-haven
description: Contribute experimental Haven L7 clients — ship a UI around any File CID in haven-clients-experimental.
---

# Contribute to Haven

Build experimental clients for the Haven L7 sovereign media protocol in `Haven-hvn/haven-clients-experimental`. Each client lives in `clients/<name>/` and competes around the same file `CID`.

## When to use

Use this skill when adding a new frontend, player, or tool that reads Haven entities and renders a file. Stable `video/*` goes to reference repos; everything else (`audio/*`, `psarc/gp5`, `image/*`, `pdf/epub`, `csv/parquet`, `safetensors`, `gltf`, `zip`) starts here.

## How to contribute

1. Copy `clients/_template/` to `clients/<your-client>/` (kebab-case).
2. Fill `README.md` (what `content_mime_type`s, run steps, demo `ipfs_cid`/`piece_cid`/`gate_token`) and `HAVEN_SPEC.md` (Ident32 keys, `arkiv_query`, `btl`, retrieval paths).
3. Keep the stack self-contained (Next.js, Python CLI, Kotlin, WASM — any). One client per folder.
4. Obey Haven rules: `CID`-only body via Arkiv precompile `0x44…0044` (`Ident32`/`Mime128`/`Attribute` `UINT/STRING/ENTITY_KEY`), Filecoin 3-path retrieval (SP `/piece`, FilBeam CDN, IPFS) with hedged race, decrypt via `haven-aol` `dciac-uaaaa-aaaad-qlzuq-cai` VetKD if `is_encrypted=1`, no private backend (`Datastores:0`). Source of truth: `Haven-hvn/docs` `entities/ENTITY_SHAPE.md` + `entities/MEDIA_CONTENT_SPEC.md` (`haven-dapp/src/lib/parse-arkiv-video.ts` wins on conflict); paradigm `architecture/WEB3_PARADIGM.md` + `00-platform-overview.md` (`Services:5 Datastores:0`).
5. Open PR to `main`. Keep PRs focused. Merged PRs count toward `haven` SLOP pool (`form.json` `integrationBranch: main`); declare `provider/model/agent` for receipt.

## Promotion

When a client is demonstrably used (real `CID`, gate, and users), open an issue to graduate it to `Haven-hvn/<client>` and update `Haven-hvn/awesome-haven` (`Proposed → Built`).
