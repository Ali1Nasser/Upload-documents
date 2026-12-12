# PHASE-07 handoff: component library and scene compiler (G6b FAIL, P7 in progress)

Written 2026-12-12 at commit `73c301c` (branch `claude/da-camp-video-plan-qpf3tv`).

The cloud container that ran P7 was replaced. What survives is everything pushed to GitHub, up to `73c301c`. **Read "Lost with the cloud container" before you run anything.**

## 1. Where P7 stands

**Gates:** G0–G6a pass. **G6b fails.** The checker `harness/gates/g06b.py` (written 2026-10-30) runs five checks (definitions in its docstring):
1. `catalog_status`
2. `snapshot_tests`
3. `perf_budgets`
4. `arabic_type_suite`
5. `compiler_demo_anchors`

The last run passed 1 of 5: `_demo` resolved 34/34 anchors.

**Catalog: 104 components** (`studio/src/components/catalog.ts`; frozen schemas, `harness/state/freeze.json`).

| State | Count | Components |
|---|---|---|
| approved-critic (baseline `meta.json`) | 78 | everything not listed below |
| pending-critic, snap PASS det 0 | 17 | ScatterField, Distribution, ConfusionTiles, KpiPanel, ThresholdSlider, ContextTunnel, InferenceCore, ParticleField, HoloGrid, DataRibbons, TestGate, KeyBeams, TxnCapsule, WireTangle, GuardedAgentLoop, ArtifactChain, BranchPaths |
| pending-critic, snap **FAIL** | 1 | LossLandscape (determinism 1221 px, the CR-012 backdrop race) |
| no baseline yet (dom-b, round 8 in flight) | 5 | ModuleClusters, StatusStamp, KeycardDoors (det 0, not yet `--approve`d); ComplexityRace (det 1411 px), HashBuckets (det 1589 px) |
| mapped (accepted by G6b) | 3 | WhipPan, LightStreakTransition, MatchCut. These map to the compiler transitions `whip` / `streak` / `match`. See `docs/p7/catalog_status/fx-b.md`; CR-003 is pending |

**Perf reports missing** (`reports/perf/components/<Name>.json`) for: Distribution, ConfusionTiles, ThresholdSlider, ParticleField, HoloGrid, DataRibbons, LossLandscape, TestGate, TxnCapsule, BranchPaths, and the five dom-b components. Budgets (ADR-002, box s/frame at 3 slots): lite 0.201, standard 0.201, hero 1.038.

**Per-family status rows:** `docs/p7/catalog_status/*.md`.
- G6b needs one row per catalog name, inside a table that has a `Status` column.
- Some rows from round 8 may still be missing or sit outside their table. That happened in fx-a and code-media and was fixed on 2026-10-30. Check with `dc gate check G6b`.

**Critic reviews:** `reports/p7/review_<family>.md`.
- A critic approves by setting `meta.json` `approval: "approved-critic"` plus a `critic` block (score, date, notes).
- Authors never approve their own baselines.

## 2. Engine and tooling work in flight (committed, NOT verified)
- **CR-012** (the determinism race). The text-safe hole is a PNG data-URL `mask-image` that was not awaited before capture, giving ±1-level backdrop diffs of 600–1500 px.
  - **Engine fix:** in `studio/src/fx/Atmos.tsx` and `studio/src/spec/SpecPlayer.tsx`.
  - **space3d fix:** InferenceCore and ParticleField moved to in-canvas knockout (`_space3d/knockout`).
  - **Still to prove:** 5× PASS of TermChip and LowerThird against their approved baselines, `snap _selftest`, and spot checks. The CR line is still `open`.
- **CR-011:** `LayerCtx.rectOf(layerId)` was added in `studio/src/spec/types.ts` and SpecPlayer (StatusStamp uses `ctx.rectOf?.(props.to)`). It is unverified; the CR is still `open`.
- **Arabic suite:**
  - The trial run `reports/qa/arabic/g6b-dry.json` passed 239/241.
  - The two misreads are both in `studio/src/demos/struct-a.tsx`: `بناء الـImage` scored 0.643 and `ODS — بيانات خام` scored 0.833 (tesseract read `ODS` as `5`).
  - The arabic-typographer had started a measurement change in `tools/dclib/qa_arabic.py`; its last step was "add tests for the new path". Verify it or revert it.
  - **Thresholds stay at 0.9.**

## 3. Council C6: open component requests (CR-003 … CR-018), ADR-012 NOT written yet
- **Brief:** `docs/decisions/C6.brief.md`.
- **Ballots:** four blind lens ballots, recorded verbatim in `docs/decisions/C6.ballots/{motion-design,technical-accuracy,producer,educator}.md`.
- **Chair status:** the chair finished the tally ("no question returns needs_experiment; Q4 is a 2–2 tie that goes to D") and was cut off before writing `docs/decisions/ADR-012-p7-change-requests.md`.

**Next step:** run the council-chair on step 2 (synthesis from the ballots → ADR-012 → `harness/state/decisions.json` → CR resolution lines in `corpus/specs/_component_requests.jsonl`).

Ballot majorities, for orientation only. The ADR decides.

| Q | CR | Majority (4 lenses) | Gate before it lands |
|---|---|---|---|
| Q1 | CR-003 transitions | accept-modified: wire direction, colour, cross-cut streak; **remove the whole-frame blur below hero**; MatchCut geometry + hero `CameraMotionBlur` → P9 | one two-shot timing guard (shared with Q2) |
| Q2 | CR-004 camera `follow` | accept (3–1) | timing guard |
| Q3 | CR-005 DemoDef | accept-modified: second demo shot now; synthetic features deferred (3–1) | — |
| Q4 | CR-006 ThresholdSlider zone ref | 2–2 tie → tie rule (chair note: D) | — |
| Q5 | CR-007 RowFunnel | cap 9 (4–0); a nine-stage 1080p overflow check before the re-freeze; test it against the CH-11 spec shape | nine-stage still |
| Q6 | CR-008 JoinFusion | `{key, count}` multiset (4–0); `d:6.4:1` = 13 order rows + 2 null = 15 output rows | — |
| Q7 | CR-009 SampleScoop | accept: `sample` optional (4–0) | 0 px on baseline |
| Q8 | CR-010 ABSplit | accept: optional `users`/`rate`, ordinal bars (4–0); does **not** ratify `add:6.12:10..13` | 0 px |
| Q9 | CR-013 TokenStream ids | defer until a token-id fact is sourced (3–1) | — |
| Q10 | CR-014 VectorGalaxy | `{value, ref}` per score at contract precision: 0.165 / 0.227, never 0.17 / 0.23 (4–0); amends the `05_DATA_CONTRACTS` l.141 example by ADR | fact-checker on the pairing |
| Q11 | CR-015 ContextTunnel | defer until sizes are sourced (3–1) | — |
| Q12 | CR-016 snap stills | optional fifth `beat` still; existing four kept (4–0) | — |
| Q13 | CR-017 DOF | DOF at hero only + lint (warning or error) for `planes[].blur > 0` at standard (4–0); amends 04 §1.3 by ADR | — |
| Q14 | CR-018 BranchPaths | cap 6, `choose.index` ≤ 5 (4–0) | six-branch 1080p still |

Schema changes (Q5, Q6, Q7, Q8, Q10, Q14) are contract changes:
1. one ADR;
2. one re-freeze (`studio/scripts/freeze_p6.py`);
3. `dc gate check G6a`;
4. 0 px on the existing baselines when a demo omits the new prop;
5. critic on any re-baselined component.

## 4. Lost with the cloud container (not in git)
- **`data/`** (7.46 GB): extracted sources, derived audio including the G5-locked `data/derived/audio/master_vo_v1.flac`, ASR, alignment emissions and renders. `data/models` is about 6.6 GB.
  - Restore path: `docs/transfer/README.md` §3. There are 72 AES-256 parts on x0.at; `docs/transfer/data_parts.tsv` lists each part with its SHA-256. They stay online until about **2027-01-07**. x0.at answered 503 on 2026-12-12; retry.
  - You need the **passphrase**, which is not in the repo. If you don't have it, the parts cannot be decrypted. Then re-run P1 ingest from your own copies of the six source archives. Their SHA-256s are in `corpus/catalog/archives_verify.json`.
  - If the locked master VO is rebuilt, it must match its SHA-256 in `corpus/edl/lock.json`, or a Council ADR must re-lock it.
- **All snapshot baseline PNGs** (`studio/test/baselines/<Name>/*.png`, git-ignored by design). Only each `meta.json` (sha256 + approval + critic notes) and the JPG strips `reports/p7/snap/<Name>.jpg` survive. On the new machine:
  1. Render each component with `dc render snap <Name> --approve`.
  2. Compare the new stills with the committed strip and the critic notes. Pixel identity with the old sha256 is unlikely across machines (Chromium / swiftshader build).
  3. Have a critic re-confirm the approval. Record the re-baseline in the family review file.
- **The round-8 agents' uncommitted work after `73c301c`**: perf runs, approvals and the C6 chair's ADR draft.
- **The local `git stash@{0}`** "DA Camp hand-over WIP" from 2026-10-17: restore-script and setup fixes. It was never pushed and is gone. Task #12 (hand-over fixes) must be redone.
- **The tsp queue history.** `harness/state/queue.json` is committed but refers to old job ids.

## 5. Next actions, in order
1. **Machine:** follow `docs/transfer/README.md` (WSL2 Ubuntu on Windows), then run `bash harness/setup.sh all` and `python3 tools/dc.py state brief`.
2. **Data:** restore `data/` (passphrase), or rebuild it from your source archives (P1 → P5 artifacts; check the G5 lock).
3. **Paths:** fix the browser path for the new machine in `studio/scripts/p7.ts` (`BROWSER`) and `studio/remotion.config.ts`.
4. **Unit checks:** `bash studio/scripts/check_p7.sh` and `dc render snap _selftest`.
5. **CR-012 / CR-011:** verify. Then re-baseline all 104 components on the new machine (§4) with critic re-confirmation.
6. **Finish round 8:** the dom-b five, LossLandscape determinism, the missing perf reports, then critic reviews of every pending-critic baseline.
7. **Council C6:** chair synthesis → ADR-012 → implement the accepted CRs, re-freeze, G6a re-check.
8. **Arabic suite:**
   - Settle the two struct-a misreads.
   - Run `dc qa arabic --src studio/src/components --src studio/src/demos --label g6b`.
   - Run `dc render perf --aggregate`.
   - Refresh `_demo` with `dc render spec _demo --report reports/p7/_demo.resolver.json`.
9. **Gate:** `python3 tools/dc.py gate check G6b` → PASS, then P8 (semantic storyboard, gate G7).

P7.4, the plate pipeline (`dc render plate <name>`), is not built yet. It is not a G6b criterion, but P10 needs it.
