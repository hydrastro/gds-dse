# Protocol v2 (December 2026)

Changes agreed with the supervisor after the first PRINCE/SHA-256 results. All earlier
campaigns (protocol v1) are superseded; their records (configurations, aggregate metrics,
analyses) and the complete inputs of their crashed runs are kept outside the repository.

## What changed and why

| Item | v1 | v2 | Reason |
|---|---|---|---|
| I/O delay (`IO_DELAY_CONSTRAINT`, per PDK) | 20% of the period per side | **5%** | In v1 the worst path was an I/O path with a budget of 60% of the period, so the clock calibration and every slack measured the I/O constraint, not the logic. A 10% tighter clock left the layout unchanged. |
| Clock screen | absolute grid, ~1.5x steps | **5% steps**, 1.10 to 0.25 x the v1 reference of each pair (`experiments/suite/clock-screen-io5.json`) | A coarse grid can leave the reference up to 50% loose. |
| Reference rule | fastest screened period with setup slack >= 10% of the period, holding at every slower period, then 3 validation seeds (201-203) | unchanged | Same rule, finer grid. |
| Slack | worst setup slack | worst setup slack **and reg-to-reg setup slack** (`setup_r2r_ws_ns`) | Shows whether the constraint is still I/O. |
| Runtime metric | wall time | **CPU time** (`cpu_time_s`) | Wall time is not reliable on a shared server. |
| Power | total | total **and internal / switching / leakage** | Vectorless estimate (OpenSTA, default activity), not workload power: the parts are reported separately. |
| Noise reference | 10 global-routing seeds | the same **plus** minimal input perturbations: clock x0.99/1.00/1.01 x core utilisation 39.5/40/40.5% (`experiments/dse/grid-noise.json`) | The seed acts on one step only; the perturbations give a more realistic flow-noise reference. |
| Flow timeout | 12 h | 8 h | Slowest v1 flow: 4.6 h CPU; a hang under PRoot no longer blocks a CPU for 12 h. |
| Tool crashes | reported, never rerun | rerun with the same seed (`retry_env_failures.py --tool-crashes`) **only** for a crash shown by the replay test to be non-reproducible from the same inputs; still counted | See "Crashes" below. |
| Kept per flow after pruning | configuration, records | configuration, metrics, reports, **final ODB, netlists, SDC and GDS (gzipped)**; complete inputs of crashed runs | Supervisor's policy; enough for re-analysis. |

## Tool version and seed verification

* LibreLane 3.0.16, commit `01ddb25e4424f6f5aaf6b951b14a2b6fdcf737c0` (submodule
  `tools/librelane`), Classic flow; tools from its Nix environment, hashed per campaign.
* The study seed reaches the flow through one step, `Study.SeededGlobalRouting`
  (`scripts/flow_entry.py`): it inserts `set_global_routing_random -seed <seed>` into
  LibreLane's `grt.tcl` only if that script has the reviewed SHA-256 (otherwise the run
  stops), writes `seed_intent.json`, and the tool prints `STUDY_SEED_APPLIED=<seed>`.
  `collect` rejects a run without that marker in the OpenROAD log.
* Evidence that the seed acts and nothing else varies: different seeds give different
  layouts; the same configuration and seed rerun in different campaigns gave identical
  metrics (30/30 C0 runs, stage 1 vs stage 2 and stage 1 vs stage 3).

## Randomness audit (LibreLane 3.0.16)

* Varied by the study: initial global routing (`set_global_routing_random -seed`).
* Fixed: detailed routing (`drt.tcl`: `-or_seed 42`).
* Removed upstream: the random placement options of OpenLane issue #1517
  (`PL_RANDOM_INITIAL_PLACEMENT`, `PL_RANDOM_GLB_PLACEMENT`; `config/removals.py`).
* Not active: unseeded Python `random` in custom pin placement (`Odb.CustomIOPlacement`,
  skipped without `IO_PIN_ORDER_CFG`, which no design sets) and in heuristic diode insertion
  (`RUN_HEURISTIC_DIODE_INSERTION` = false); post-global-routing repair steps, which would
  rerun global routing, are off in C0.
* Threads: `DRT_THREADS` = `STA_THREADS` = 1 in every job config, `OMP_NUM_THREADS` = 1,
  LibreLane `--jobs 1`; CPU time is about equal to wall time.

## Crashes (v1 evidence)

All 9 tool crashes of v1 (1440 flows) are the same event: glibc's `double free or
corruption` abort inside OpenROAD detailed routing (`OpenROAD.DetailedRouting`), on sky130A
only (8 PRINCE, 1 SHA-256). The same input (PRINCE, sky130A, C0, seed 1009) crashed in
several campaigns and finished in another, with outputs identical to the other runs. So
the input reaches a latent memory-safety bug in the detailed router, and whether glibc
detects it depends on the process's memory layout, not on the flow's inputs.

Replay test (`~/repro_crashes.py`, outside the repository): the crashed step is rerun from
its saved inputs, N times with normal address-space randomisation and N times with it
disabled (`setarch -R`), in the same tool environment and under load. Readings:

| replays | meaning | policy |
|---|---|---|
| never crash | environment/timing dependent | rerun with the same seed |
| crash only with ASLR, all finished replays identical | memory bug depending on address layout | rerun with the same seed; report upstream |
| always crash | deterministic tool bug for that input | keep as tool failure; report upstream |
| finished replays differ | the bug also corrupts results silently | stop: affected flows are not trustworthy |

## Procedure

1. Clock screen: `experiments/suite/clock-screen-io5.json` (360 runs to post-route STA), then
   `scripts/calibrate_clock.py --label <screen> --fraction 1 --min-setup-margin 0.10 --write`.
   A pair whose fastest qualifying period is the fastest screened one is grid-bounded: extend
   the screen downwards before accepting it.
2. Validation: `experiments/suite/reference-validation.json` (3 seeds per pair, full flow). A
   pair that misses the 10% margin on any seed moves to the next slower screened period and is
   validated again.
3. Per core (PRINCE, SHA-256, then AES, ChaCha): `grid-noise.json`, `grid-stage1.json`,
   `grid-stage2.json`, `grid-stage3.json` (stage 3 analysed per clock level).
4. Every campaign: environment failures (and, after the replay test, detailed-routing heap
   crashes) rerun with the same seed (max 3 rounds), analysis, then pruning
   (`prune_records.py --keep-final`).

Note: LibreLane writes a reg-to-reg slack of 1e30 when a corner has no reg-to-reg path; all
four cores have such paths.
