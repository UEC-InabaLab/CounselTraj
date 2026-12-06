# Licensing Scope

This repository contains independently licensed code and source-specific data.

## Code

The original release preparation, loading, and test code in `scripts/` and `tests/`
is distributed under Apache-2.0. See `LICENSES/Apache-2.0.txt`. This code license
does not override any data license. It also does not relicense pre-existing files
that may be present in the upstream project repository.

## Data

| File | Source | Release terms |
| --- | --- | --- |
| `data/smilechat_derived.jsonl.gz` | SmileChat | CC0-1.0 for the released contributions, subject to applicable source rights and notices |
| `data/psydt_derived.jsonl.gz` | PsyDTCorpus | Apache-2.0, preserving applicable source notices |
| `data/cpsycound_derived.jsonl.gz` | CPsyCounD | CC-BY-SA-4.0 for the released adaptation, preserving applicable source notices |
| `annotation/data/kokorochat_da.jsonl.gz` | KokoroChat sessions with DA annotations | CC-BY-NC-ND-4.0; see the annotation data card and source notices |

Each CounselTrajD record in `data/` carries a `license` identifier. The KokoroChat
annotation license is recorded in `annotation/data/manifest.json`.
Full texts are in `LICENSES/`.
Attribution, source links, and modification descriptions are in
`THIRD_PARTY_NOTICES.md` and must accompany redistributed source-derived material
as required by its applicable terms. Retain any applicable upstream NOTICE or
copyright notices if supplied with the source version you use.

These notices describe the direct dataset licenses reviewed for this release;
they are not a warranty of ownership, privacy clearance, or third-party consent.
The repository does not claim to grant rights beyond those held by its authors.
The original publication of SmileChat includes research-purpose statements;
CPsyCoun's GitHub and dataset-card license labels differ. Both facts are recorded
in the source notices rather than silently removed.

Mere co-location of separable materials does not replace their individual
licenses. Do not apply a blanket code license to the data, or attach extra
restrictions that contradict rights granted by an applicable data license.
