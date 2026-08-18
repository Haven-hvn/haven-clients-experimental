# HAVEN_SPEC — <your-client>

## Entity fields read (Arkiv 0x44…0044)

- `Ident32` keys used:
- `Mime128` / `content_mime_type`:
- `Attribute` filter: `arkiv_query(eq("gate_token", ...))` ?
- `btl` handling:

## Retrieval

- [ ] SP `/piece` path
- [ ] FilBeam CDN path
- [ ] IPFS path
- Hedged race? LRU/TTL?

## Gating

- `is_encrypted` ? VetKD via `haven-aol` (`dciac-…qlzuq`) ?

## No private backend

Confirm: `Datastores:0`, no custom indexer, only `eth_call` + Filecoin reads.
