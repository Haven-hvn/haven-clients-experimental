# Contributing to haven-clients-experimental

Want to build a new Haven app? This is the place.

## Add an app (a curation)

1. Copy `clients/_template/` → `clients/<your-name>/` (kebab-case)
2. Fill `README.md` (what collection you curate + how to browse + demo `gate_token` + 3-5 `CIDs`) and `HAVEN_SPEC.md` (how you query many entities)
3. Keep it self-contained — any stack
4. Open PR to `main` — merged PRs count for SLOP `haven`

One curation per folder — a view over many files, not a single-file player.

## Rules

* Query many `CIDs` from Arkiv (`gate_token`), fetch from Filecoin — no private database
* Decrypt with `haven-aol` if `is_encrypted=1`
* Include a demo collection (`gate_token` + 3-5 `CIDs` that show the curation)

## Graduating

When your app works with real `CIDs` and has users, open an issue to spin it out to `Haven-hvn/<your-app>` and add it to `awesome-haven` as Built.
