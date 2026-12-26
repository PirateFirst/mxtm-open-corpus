# MXTM Open Corpus

> Unified, machine-addressable public training repository for **Martin Chartrand (Pirate First | MXTM)**.

This repository brings together the complete scrubbed **Mandate 002** digital continuity corpus (33,423 records across 8 platforms), the complete underlying **purveyor.site** repository (`PirateFirst/purveyor`, 79 text/code/page records + binary asset manifest), and Martin Chartrand's sibling public MXTM repositories (36 records plus 1,031 public X video mirror entries) into one addressable dataset (**33,538 total addressable records**).

## Live Consultable Surfaces

* **Consultable Open Corpus Viewer (GitHub Pages):** https://piratefirst.github.io/mxtm-open-corpus/
* **Purveyor.site Corpus Portal:** https://purveyor.site/corpus/
* **Live 3D MXTM Knowledge Graph:** https://piratefirst.github.io/mxtm-substack-mirror/graph.html
* **Book of Books (974 Verbatim Substack Works):** https://piratefirst.github.io/mxtm-substack-mirror/
* **Machine-Readable Index & Agent Entry Points:** [`manifest.json`](https://raw.githubusercontent.com/PirateFirst/mxtm-open-corpus/main/manifest.json) · [`dataset_info.json`](https://raw.githubusercontent.com/PirateFirst/mxtm-open-corpus/main/dataset_info.json) · [`llms.txt`](https://raw.githubusercontent.com/PirateFirst/mxtm-open-corpus/main/llms.txt)

## Strict Voice Separation Rule

Every Mandate 002 record carries an explicit `author_role` field:

* `author_role: "martin"` (18,713 Mandate 002 records + 115 published site and repository records = **18,828 Martin-authored records**): Martin Chartrand's own words, prompts, posts, lyrics, scripts, and published works.
* `author_role: "ai"` (**14,710 records**): Model responses and model-maintained memories from ChatGPT, Claude, xAI/Grok, and Google Flow.

Only `author_role: "martin"` records may be cited as Martin Chartrand's own statements.

## Source Breakdown

| Source | Total Records | Martin Voice | AI Voice | Date Span |
| :--- | ---: | ---: | ---: | :--- |
| ChatGPT (688 threads + 1 group chat) | 20,871 | 8,714 | 12,157 | 2023-03-24 to 2026-12-24 |
| X / Social Media of One (@veejaytsunamix, @pirate_first) | 3,601 | 3,601 | 0 | 2023-12-27 to 2026-12-24 |
| Claude (229 threads + 20 memories) | 2,803 | 1,405 | 1,398 | 2025-06-03 to 2026-12-02 |
| YouTube (@VeeJayTsunamix uploads) | 2,402 | 2,402 | 0 | 2026-12-19 to 2026-12-24 |
| xAI / Grok (181 threads + 1,569 Imagine posts) | 2,228 | 1,237 | 991 | 2024-12-18 to 2026-12-24 |
| Substack (MXTM's Newsletter / Quintalogia canon) | 974 | 974 | 0 | 2021-07-13 to 2026-12-24 |
| Google Flow (237 projects, 100 agent sessions) | 495 | 331 | 164 | 2025-12-19 to 2026-12-24 |
| Suno (#VjTsuZik @vjtsu public tracks) | 49 | 49 | 0 | 2024-05-03 to 2026-12-04 |
| purveyor.site Repository (`PirateFirst/purveyor`) | 79 | 79 | 0 | Live `gh-pages` snapshot |
| Sibling Public MXTM Repos (5 repos) | 36 | 36 | 0 | Live public snapshots |
| **Grand Total** | **33,538** | **18,828** | **14,710** | **2021-07-13 to 2026-12-26** |

## Addressable Training Splits & Manifests

All files are kept under 38 MiB for reliable direct raw GitHub access and streaming ingestion.

| File | Records | Size | Raw URL |
| :--- | ---: | ---: | :--- |
| `splits/ai_interpretations/ai_interpretations.part01.jsonl` | 7,801 | 34.95 MiB | [raw](https://raw.githubusercontent.com/PirateFirst/mxtm-open-corpus/main/splits/ai_interpretations/ai_interpretations.part01.jsonl) |
| `splits/ai_interpretations/ai_interpretations.part02.jsonl` | 6,909 | 29.00 MiB | [raw](https://raw.githubusercontent.com/PirateFirst/mxtm-open-corpus/main/splits/ai_interpretations/ai_interpretations.part02.jsonl) |
| `splits/dialogue_pairs/chatgpt_dialogue_pairs.part01.jsonl` | 6,952 | 35.00 MiB | [raw](https://raw.githubusercontent.com/PirateFirst/mxtm-open-corpus/main/splits/dialogue_pairs/chatgpt_dialogue_pairs.part01.jsonl) |
| `splits/dialogue_pairs/chatgpt_dialogue_pairs.part02.jsonl` | 517 | 2.12 MiB | [raw](https://raw.githubusercontent.com/PirateFirst/mxtm-open-corpus/main/splits/dialogue_pairs/chatgpt_dialogue_pairs.part02.jsonl) |
| `splits/dialogue_pairs/claude_dialogue_pairs.part01.jsonl` | 1,329 | 19.51 MiB | [raw](https://raw.githubusercontent.com/PirateFirst/mxtm-open-corpus/main/splits/dialogue_pairs/claude_dialogue_pairs.part01.jsonl) |
| `splits/dialogue_pairs/google_flow_dialogue_pairs.part01.jsonl` | 105 | 0.19 MiB | [raw](https://raw.githubusercontent.com/PirateFirst/mxtm-open-corpus/main/splits/dialogue_pairs/google_flow_dialogue_pairs.part01.jsonl) |
| `splits/dialogue_pairs/grok_dialogue_pairs.part01.jsonl` | 690 | 3.08 MiB | [raw](https://raw.githubusercontent.com/PirateFirst/mxtm-open-corpus/main/splits/dialogue_pairs/grok_dialogue_pairs.part01.jsonl) |
| `splits/martin_statements/martin_statements.part01.jsonl` | 9,455 | 34.99 MiB | [raw](https://raw.githubusercontent.com/PirateFirst/mxtm-open-corpus/main/splits/martin_statements/martin_statements.part01.jsonl) |
| `splits/martin_statements/martin_statements.part02.jsonl` | 9,258 | 21.67 MiB | [raw](https://raw.githubusercontent.com/PirateFirst/mxtm-open-corpus/main/splits/martin_statements/martin_statements.part02.jsonl) |
| `splits/media_manifests/chatgpt_media_manifest.json` | manifest | 0.43 MiB | [raw](https://raw.githubusercontent.com/PirateFirst/mxtm-open-corpus/main/splits/media_manifests/chatgpt_media_manifest.json) |
| `splits/media_manifests/google_flow_media_manifest.json` | manifest | 0.67 MiB | [raw](https://raw.githubusercontent.com/PirateFirst/mxtm-open-corpus/main/splits/media_manifests/google_flow_media_manifest.json) |
| `splits/media_manifests/grok_imagine_posts.json` | manifest | 0.65 MiB | [raw](https://raw.githubusercontent.com/PirateFirst/mxtm-open-corpus/main/splits/media_manifests/grok_imagine_posts.json) |
| `splits/media_manifests/grok_media_manifest.json` | manifest | 1.22 MiB | [raw](https://raw.githubusercontent.com/PirateFirst/mxtm-open-corpus/main/splits/media_manifests/grok_media_manifest.json) |
| `splits/media_manifests/suno_tracks_manifest.json` | manifest | 0.13 MiB | [raw](https://raw.githubusercontent.com/PirateFirst/mxtm-open-corpus/main/splits/media_manifests/suno_tracks_manifest.json) |
| `splits/media_manifests/x_videos_manifest.json` | manifest | 0.29 MiB | [raw](https://raw.githubusercontent.com/PirateFirst/mxtm-open-corpus/main/splits/media_manifests/x_videos_manifest.json) |
| `splits/purveyor_site/purveyor_assets_manifest.json` | manifest | 0.00 MiB | [raw](https://raw.githubusercontent.com/PirateFirst/mxtm-open-corpus/main/splits/purveyor_site/purveyor_assets_manifest.json) |
| `splits/purveyor_site/purveyor_repo_corpus.jsonl` | 79 | 1.27 MiB | [raw](https://raw.githubusercontent.com/PirateFirst/mxtm-open-corpus/main/splits/purveyor_site/purveyor_repo_corpus.jsonl) |
| `splits/sibling_repos/sibling_repos_corpus.jsonl` | 36 | 0.14 MiB | [raw](https://raw.githubusercontent.com/PirateFirst/mxtm-open-corpus/main/splits/sibling_repos/sibling_repos_corpus.jsonl) |

## Loading with Python / HuggingFace `datasets`

```python
from datasets import load_dataset

base = "https://raw.githubusercontent.com/PirateFirst/mxtm-open-corpus/main"
ds = load_dataset("json", data_files={
    "martin_statements": [
        f"{base}/splits/martin_statements/martin_statements.part01.jsonl",
        f"{base}/splits/martin_statements/martin_statements.part02.jsonl",
    ],
    "ai_interpretations": [
        f"{base}/splits/ai_interpretations/ai_interpretations.part01.jsonl",
        f"{base}/splits/ai_interpretations/ai_interpretations.part02.jsonl",
    ],
    "purveyor_site": f"{base}/splits/purveyor_site/purveyor_repo_corpus.jsonl",
    "sibling_repos": f"{base}/splits/sibling_repos/sibling_repos_corpus.jsonl",
})
```

## Safety & Scrubbing

Every file in this repository was scrubbed and audited before public release. Raw export zips, private vault ledgers, redaction audit logs, authentication/billing artifacts, secrets, credentials, private personal emails/phones/addresses, and internal provider user UUID path prefixes have been excluded or anonymized.

## Attribution & License

Published by **Martin Chartrand (Pirate First | MXTM)**, Tulum, Mexico.
Released under **CC-BY-4.0** with attribution to Martin Chartrand / Pirate First | MXTM.
Tagline: `#TheEndOfTheWorldIsCancelled`
