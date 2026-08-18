# Contributing to haven-clients-experimental

Want to build a new Haven app? This is the place.

## Add an app

1. Copy `clients/_template/` → `clients/<your-name>/` (kebab-case)
2. Fill `README.md` (what it opens + how to run + demo `CID`) and `HAVEN_SPEC.md` (which fields you read)
3. Keep it self-contained — any stack (Next.js, Python, Kotlin, WASM)
4. Open PR to `main` — merged PRs count for SLOP `haven`

One app per folder.

## Rules

* Read `CID` from Arkiv, fetch from Filecoin — no private database
* Decrypt with `haven-aol` if `is_encrypted=1`
* Include a working demo `CID`/`gate_token`

## Graduating

When your app works with real `CIDs` and has users, open an issue to spin it out to `Haven-hvn/<your-app>` and add it to `awesome-haven` as Built.
