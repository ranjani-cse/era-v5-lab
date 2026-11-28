# S18 — Indic Prompts with Checkable Answers (v1)

Owner: Ranjani (G10 post-training)
Status: real values from local repo; two findings flagged
Last updated: 28 Nov 2026

## Table

| Source | Language(s) | Size | Answer type | Checker | Licence | Gap |
|---|---|---|---|---|---|---|
| `sft/tests/indic_v1.jsonl` | hi, mr, ta, te, kn, bn, gu, ml, or, pa | 44 prompts | `answer` (exact accept), `script` (native script share), `copy` (exact, ZWJ/ZWNJ kept) | `scorers.py`: `_value_matches`, `script_share`, `_holds` | original, in-repo; written by Claude (AI assistant) for Ravi Naik, 2026-11-15; evaluation-only | ta, bn, gu, ml, or, pa not native-reviewed — numbers must not be quoted until reviewed |
| `sft-indic-indic-align-dolly-t` | Indic | 15,011 rows | SFT | admission / mask checks | `cc-by-4.0` Hub tag; source `databricks-dolly-15k` is `cc-by-sa-3.0` (share-alike, attribution); tag is not legal clearance | licence needs legal clearance |
| `sft-indic-indic-align-oasst-t` | Indic | 19,909 rows (19,900 after decontam) | SFT | admission / mask checks | **CONFLICT**: line 617 says `cc-by-4.0`; line 2113 says OpenRAIL-M (Llama-2-70B) | flag to Team 11 / TSAI |
| ai4bharat/sangraha, IndicCorpV2 | Indic | — | pretrain corpus | — | CC-BY-4.0 (attribution required in release model card) | not prompt data; may not belong in S18 |

## What's missing

- Native-speaker review for ta, bn, gu, ml, or, pa (per `gen_indic_v1.py`: "must be before their numbers are quoted")
- Legal clearance on `sft-indic-indic-align-dolly-t` (`cc-by-4.0` tag vs `cc-by-sa-3.0` source)
- Resolution of the `indic-align` licence conflict in our own docs (cc-by-4.0 vs OpenRAIL-M)

## Licence rows

| Source | Licence | NC/ND/unstated | Generator model + terms | Recorded by |
|---|---|---|---|---|
| `indic_v1.jsonl` | original, in-repo | No | Claude (AI assistant) for Ravi Naik, 2026-11-15; evaluation-only (TSAI data rule, 3 Nov) | Ranjani |
| `sft-indic-indic-align-dolly-t` | `cc-by-4.0` (Hub tag) + `cc-by-sa-3.0` (databricks-dolly-15k, share-alike, attribution) — tag is not legal clearance | No | ai4bharat/indic-align, Dolly_T subset | Ranjani |
| `sft-indic-indic-align-oasst-t` | **CONFLICT**: `cc-by-4.0` (line 617) vs OpenRAIL-M / Llama-2-70B (line 2113) | TBD until resolved | ai4bharat/indic-align, OASST_T subset | Ranjani |
| ai4bharat/sangraha, IndicCorpV2 | CC-BY-4.0 | No | — | Ranjani |

Rule: NC, ND and unstated are allowed — record them, do not exclude.
For post-training data, record the generator model and its licence terms (Team 11 needs both).

## Findings

1. **`indic-align` licence conflict in our own docs** — `licences/licence_table.md` line 617 records `cc-by-4.0`, line 2113 records OpenRAIL-M (Llama-2-70B). Needs a ruling from TSAI/Team 11 before release.
2. **Six of ten languages are not native-reviewed** — `gen_indic_v1.py` states the other six scripts "must be before their numbers are quoted." Only hi, mr, te, kn are reviewed.

## Open questions to Sai Teja

1. Team 3 confirmed special-token file (`special_tokens.md` + tokenizer hash)
2. Path/format where Teams 1 & 2 parquet + `pack_table` rows land
3. Whether #861 is the Indic anchor, or `indic_v1.jsonl` is the anchor (this file suggests the latter)
4. Whether the 8-missing-Indic-languages gap is mine to track — `indic_v1.jsonl` already covers all 8
