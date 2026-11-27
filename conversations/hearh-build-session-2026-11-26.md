# Hearh Build Session — November 26, 2026

## Concept

A content accelerator / visual retrieval engine. Not a traditional web browser or search engine — a system that finds images and video by **heat-map signatures** and artifact fingerprints rather than tag words or filenames.

## Core Architecture

### Five Primitives
1. **Thumbnail-first indexing** — store cheap thumb entries with pointers to source URLs; upgrade to full-res only when a signature match crosses a confidence threshold.
2. **Tile-level vector signatures** — divide each frame into a grid, compute a signature per tile, match tile-to-tile so partial overlaps and crops still surface.
3. **Video chunk sub-vectors** — break streams into temporal chunks (scene cuts or fixed windows), run saliency per chunk, embed as sub-vectors so a search can hit a specific moment inside a longer clip.
4. **Artifact fingerprints** — compression blocks, noise patterns, upscaling artifacts leave thermal fingerprints; usable as a quality/fake filter at signature level.
5. **Permission-state gating** — open, rate-limited, auth-required, blocked. Each state routes to a different handler: full index, metadata stub, or skip-with-reason.

### Functions
- **Crawler** — pulls a thumb, respects permission state.
- **Extractor** — turns it into saliency tiles and artifact fingerprints.
- **Matcher** — ranks tile-to-tile overlap with artifact consistency.
- **API** — FastAPI layer exposing search and ingest.
- **Schema** — holds tile embeddings, permission states, signature hashes.

### Secondary Features
- Tag words as a toggleable filter (keeps pure signature path clean when metadata is missing or gamed).
- Encrypted footprint: strip EXIF, generation timestamps, client identifiers at ingest; run crawler from rotating infrastructure.
- Eviction strategy: dump cache after irrelevant searches, offload store weights — near-zero recurring storage cost. Cost is the moment of inference, not memory.

### Current State (v1)
- Tile embeddings are histogram-plus-DCT features as a stand-in backbone — swap for CNN or ViT for sharper matching.
- Video chunk path stubbed; keyframe sampling needs a temp-file step for v2.
- Server deployed via Grok Bot on port 8787; health endpoint answering with status ok and empty index.
- Two local fixes applied (package typo, missing multipart library) pending commit back to GitHub.

### Design Notes
- Same tension as WSL: the signature layer is the real identity, but it only means something inside the OS that hosts it.
- Willow integration idea: tile schema could sit inside the Willow symbolic stack as one more interpretive layer rather than a separate system.
- Continuity between sessions is external — repo, docs, and conversation archives are the memory the system leans on.

## Repo
https://github.com/highferwillis-crypto/hearh
