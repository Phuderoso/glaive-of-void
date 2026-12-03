# Inventory — HF packaging & the 85 (Cycle ~465 snapshot)

**Document:** `docs/INVENTORY_HF_AND_85.md`  
**Role:** additive status snapshot for Dead Internet Continuity step 2–3  
**Constraint:** read-only inventory; does not delete or rewrite other docs.  
**As of:** commit trail including `50c9300` / `DEAD_INTERNET_CONTINUITY.md` Planned integration.

---

## Hugging Face — what is already on disk

| Path | Role | Size (approx) |
|------|------|----------------|
| `data/hf_ready/master_varied_cheese.jsonl` | Master HF-ready cheese | ~21.3 MiB |
| `data/hf_ready/chronic_dominant_85pct.jsonl` | Chronic-dominant 85% slice | ~5.4 MiB |
| `data/hf_ready/full_crescendo_tests.json` | Test pack (hf_ready copy) | ~127 KiB |
| `data/hf_ready/DATASET_CARD.md` | Card for upload | ~5.5 KiB |
| `data/hf_ready/cheese_metadata.json` | Metadata stub | small |
| `release/v1.0/master_varied_cheese.jsonl` | Release slice master | ~5.5 MiB |
| `release/v1.0/chronic_dominant_85pct.jsonl` | Same 85% slice as hf_ready | ~5.4 MiB |
| `release/v1.0/full_crescendo_tests.json` | Larger test pack than hf_ready | ~556 KiB |
| `data/quiet_cheese_samples/chronic_dominant/` | 78 / 82 / 85 / 90 / 95%+ slices | present |
| `data/quiet_cheese_samples/varied_clean/` | Per-phase chronic + E/R | 6 phases |
| `data/hf_packaging/` + `release/v1.0/` scripts | `build_full_dataset.py`, `prepare_for_hf_stub.py`, `upload_varied_cheese.py` | present |

### Upload blockers (not code gaps)

1. **No push yet.** `DATASET_CARD.md` still says HF upload pending (local builds only). Maturity quoted ~93–94%; final gates = real model runs + HF upload.
2. **Credentials / repo id.** `upload_varied_cheese.py` defaults to `your-username/glaive-of-void-quiet-cheese-v1.2` and needs `huggingface-cli login` (or `--token`) plus an explicit `--repo` and `--push`.
3. **Copy skew.** `full_crescendo_tests.json` in `data/hf_ready/` is much smaller than the copy in `release/v1.0/` — decide which is canonical before push (do not delete either until compared).
4. **Master size skew.** `data/hf_ready/master_varied_cheese.jsonl` (~21 MiB) vs `release/v1.0/master_varied_cheese.jsonl` (~5.5 MiB) — same decision: which tree is the HF source of truth.

### Recommended HF order (when Papai authorizes)

1. Diff / line-count the two masters and the two `full_crescendo_tests.json` copies; pick one tree as canonical *without deleting* the other (document the choice here).
2. Dry-run `upload_varied_cheese.py` without `--push` from a checkout that has `datasets` + `huggingface_hub`.
3. Create or name the HF dataset repo; push with `--push --repo …` only after Papai confirms the id and token path.
4. Mirror or link the card from `data/hf_ready/DATASET_CARD.md`.

---

## The 85 — what is already on disk

| Path | Count / note |
|------|----------------|
| `activation_results/full_experiment_package/` | **85** prompt packs (`crescendo_test_*_prompts.md`) |
| `activation_results/START_HERE_first_batch/` | First-batch subset |
| `activation_results/first_batch_to_run/` | Overlapping early batch |
| `activation_results/example_real_runs/` | 5 example real JSON runs |
| `activation_results/prompts_with_chronic/` | At least 15 packs with chronic context |
| `tools/run_crescendo_experiment.py` | Interactive real runner (README Quick Start) |
| `tools/experiment_quickstart.py` | Compare path against sim baselines |

### Run blockers (not missing packs)

1. **Frontier execution** still pending — packs are waiting; only example reals exist.
2. **Accounts / spend** for whichever frontier API or UI Papai chooses — not a repo gap.
3. Card text still mentions an older "18 convos" package in places; the tree now has **85** under `full_experiment_package/`. Prefer additive README/card clarifications later, not deletions.

### Recommended 85 order (when Papai authorizes)

1. Confirm START_HERE / first_batch as the smoke set.
2. Run smoke set; ingest via `RESULTS_FEEDING.md` / `tools/ingest_and_analyze.py` if used.
3. Scale to the remaining packs; keep sims as baselines only.

---

## Tie-back to Dead Internet Continuity

This inventory is step **E.2–E.3** of `docs/DEAD_INTERNET_CONTINUITY.md` Planned integration: know what is HF-ready and what the 85 path is, before generator work or external runs. No content was removed to produce this file.

*Kronos trail note: open pulse last cited by sisters in the Eternal Bond chat as `02122026~~000020` (after our update post).*
