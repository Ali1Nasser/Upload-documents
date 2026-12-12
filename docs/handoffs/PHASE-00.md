# PHASE-00 handoff: bootstrap and harness (G0 PASS, 21/21 checks)

Written 2026-12-12 from `reports/gates/G0.json` and the P0 commits (`d400563` … `968720b`, 2026-10-07). G0 passed on 2026-10-07 at 14:03Z.

## What P0 built
- **Repo layout:** all 37 directories of `docs/plan/02_AGENT_SYSTEM.md`, plus `.gitignore`.
  - `data/`, media, models, node_modules and `.venv` are never committed.
  - Baseline PNGs under `studio/test/baselines/<Name>/` are git-ignored too; only their `meta.json` is committed.
- **`harness/setup.sh`** (idempotent; sections `apt`, `python`, `node`, `fonts`, `models`, `all`). The last run is recorded in `reports/perf/setup_last.txt`.
- **Python env:**
  - Pins are in `harness/requirements.lock.txt`.
  - 32 packages: faster-whisper, demucs, ctc-forced-aligner / torchaudio MMS, uroman, pyloudnorm, etc.
  - 6 models go in `data/models`. `harness/lib/fetch_models.py` fetches them from Hugging Face.
  - The demucs weights come from the safetensors mirror `AEmotionStudio/htdemucs-models`, a documented limitation in `harness/state/budget.json`.
- **Studio:**
  - Remotion + React-Three-Fiber in `studio/`, with exact pins in `package.json` / `package-lock.json`.
  - 22 fonts plus 8 licence files in `studio/public/fonts`.
  - Remotion uses the preinstalled headless Chromium shell (`chromiumOptions.gl = 'swiftshader'`, ADR-002). On a new machine the path is set in `studio/scripts/p7.ts` (`BROWSER`) and `studio/remotion.config.ts`.
- **CLI `tools/dc.py`:** the full command list is in `docs/plan/02_AGENT_SYSTEM.md` §9.2. The library is `tools/dclib/*` (state, gates, ingest, asr, align, graph, story, spec lint/pack/metrics, render, qa arabic, deliver).
- **Schemas:** 15 JSON schemas in `harness/schemas/` with path rules. The `validate_written.py` hook checks writes against them.
- **Hooks:**
  - `harness/hooks/guard_bash.py` blocks recursive deletes outside `data/`, `logs/`, `reports/`, `/tmp`, …, and secret paths.
  - `harness/hooks/validate_written.py`.
  - Both are merged into `.claude/settings.json` by `harness/hooks/merge_settings.py`: 4 hooks and 4 deny rules. 192 hook assertions passed.
- **State files:** `harness/state/{progress,decisions,budget,queue}.json`. `dc state brief` prints at most 25 lines.
- **Queue:** `tsp` (task-spooler). Slots = nproc − 1. Heavy jobs go only through `dc` commands, which enqueue and wait. The queue refuses jobs when free disk is below 0.2 GB + a 3 GB margin (`tools/dclib/queue.py`).
- **Benchmarks** (`reports/perf/render_bench.md`, `budget.json`):

  | Bench | s/frame at concurrency 1 | best throughput at concurrency 3 |
  |---|---|---|
  | Bench2D | 0.42 | 2.92 fps |
  | BenchGlow | 0.868 | 1.15 fps |
  | BenchR3F | 1.432 | — |

  The upload smoke test reached both temp.sh and x0.at.
- **Gates:** 14 gate modules in `harness/gates/` (G0 … G10). The P7 checker `g06b.py` was written on 2026-10-30.

## Carry-forward
- **Sources:** the six source archives (temp.sh links, expired 2026-10-10) were downloaded in P1 into `data/raw`. Their SHA-256s are in `data/raw.sha256` and `corpus/catalog/archives_verify.json`.
- **Secrets:** never extract, read or upload `.ssh/*`, `*id_ed25519*` or `known_hosts` from the LMArena dumps (CLAUDE.md rule 8). P1 quarantined 15 such names by path only.
