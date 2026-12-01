# VR DAgger learning log: 1 Dec 2026

Session goals: finish evaluating round 1 (demos vs corrections), then record the data for round 2 in both branches.
Continues `Jad/session_log_2026-11-28.md`. Results table: `../experiments.ods`.

**State at the end of the session:** all round 2 data is recorded and checked. Nothing has been converted or trained yet. The handover steps are in [section 6](#6-next-steps-handover).

## 1. Experiment design (what is being compared)

Two branches start from the same base model and receive about the same amount of new human data per round:

```
Demo branch:    31d+5val (v3) → +13 demos (v4)        → +13 demos (v5)        [round 2: this session]
DAgger branch:  31d+5val (v3) → +12 corr. (dagger_v3) → +19 corr. (dagger_v4)  [round 2: this session]
```

- `d` = full VR demonstration. `c` = an episode where the policy runs and the operator takes over with VR only when it is about to fail. Only the human VR windows go into training.
- **Don't mix demos and corrections in one branch.** If you do, you can no longer tell which kind of data caused an improvement. A mixed model can be a separate, additional experiment.
- Each DAgger round corrects the **latest model of the DAgger branch**. Round 1 corrected v3; round 2 corrected dagger_v3.
- The validation holdout is the same for every model: **demo47 56 64 74 85** from `bags_clean_table`.
- Final comparison: **v5 vs dagger_v4**, plus learning curves (success vs added human data) for v3 → round 1 → round 2.

## 2. Round 1 robot evaluation (in `experiments.ods`)

All models used checkpoint `010000`, with no VR help during the trials. Each phase (pick / bring to goal / place) was scored 0/1.

| Model | Trials | Pick | Bring to goal | Place | All 3 |
|---|---|---|---|---|---|
| v3 (31d) | 14 | 6 (43%) | 2 (14%) | 2 (14%) | 0 |
| v4 (+13d) | 13 | 5 (38%) | 6 (46%) | 4 (31%) | 1 |
| dagger_v3 (+12c) | 14 | 10 (71%) | **13 (93%)** | 3 (21%) | 2 |

Fisher exact test results:
- Bring to goal, dagger_v3 vs v4: p = 0.013. Significant.
- Bring to goal, dagger_v3 vs v3: p = 0.0001. Significant.
- Pick, dagger_v3 vs v4: p = 0.13. Not significant yet.

**Interpretation:** with the same amount of data, corrections beat extra demos at grasping and transport. **Placing is the weak point of every model**, and the round 1 corrections did not fix it.

**Open issues in the evaluation:**
1. Some rows have a later phase = 1 after an earlier phase = 0 (for example dagger trials 9, 11, 13). Decide whether phases are scored independently or cumulatively, and write the rule into the sheet.
2. Aim for 20 trials per model. Use the same marked start positions for all models, and add columns for the start position and for full success.

## 3. Operator time vs data (for the article)

Round 1, computed from the `episode.json` timestamps:

| | Episodes | Recorded operator time | Mean per episode | Human frames used for training |
|---|---|---|---|---|
| 13 demos (demo93–107) | 13 | 241 s | 18.5 s | 7,075 |
| 12 corrections (dagger demo22–36) | 12 | 695 s | 57.9 s | 6,566 |

- The data is equal, but the operator time is about **3× larger for corrections**, because the operator watches the policy the whole time. Round 1 therefore compared equal data, not equal time.
- Report operator time for both branches.
- An optional extra arm: a time-matched demo model (v3 + about 37 demos).

## 4. Round 2 recordings (this session)

### 4a. Demonstrations: `data/bags_clean_table/demo108–123`

| Episodes | Status |
|---|---|
| 108 109 111 112 113 116 117 118 119 120 121 122 123 | **good (13)**, about 276 s in total, estimated ≈ 8,200 frames |
| 110 | bad: robot `EXECUTION_FAULT_RESTART_REQUIRED: servoJ rejected` for about 7 s → converter rejects |
| 114 | bad: 7.6 s, the arm did not move (`/teleop/target_pose` = 0, no VR pose) |
| 115 | bad: `/joint_states` missing for about 1 s (29 frames) → converter rejects |

- Deleted and re-recorded: the first demo111 (8.7 GB, left recording for 168 s), and the first demo120 and demo121 (the arm did not move because the Quest pose had stopped).
- The recorder always uses the highest existing number + 1, so the numbers were reused. The current demo111, 120 and 121 are the good re-recordings.

### 4b. Corrections: `data/bags_dagger/demo38–56`

Corrected policy: `diffusion_ur3_clean_table_dagger_v3_run1/checkpoints/010000`.

**Round 2 correction set (operator's decision): demo38–56, 19 episodes, no bad records, 11,814 correction frames.**
All 19 episodes finished with exit code 0, had no missing data and no faults, and every one has correction windows.

The frames below are the correction-window frames reported by `convert inspect --selection corrections --pause-policy include`.

| Episode | Length | Windows | Frames | Notes |
|---|---|---|---|---|
| demo38 | 80 s | 6 | 730 | |
| demo39 | 71 s | 6 | 732 | |
| demo40 | 59 s | 6 | 588 | |
| demo41 | 59 s | 6 | 697 | |
| demo42 | 69 s | 6 | 668 | |
| demo43 | 74 s | 6 | 708 | |
| demo44 | 60 s | 6 | 629 | |
| demo45 | 61 s | 3 | 405 | |
| demo46 | 55 s | 3 | 374 | |
| demo47 | 28 s | 5 | 768 | policy ran only ~1 s (41 cmds) before takeover |
| demo48 | 26 s | 6 | 669 | policy ran ~3 s (87 cmds) before takeover |
| demo49 | 53 s | 6 | 565 | |
| demo50 | 55 s | 6 | 582 | |
| demo51 | 54 s | 3 | 307 | |
| demo52 | 58 s | 6 | 645 | |
| demo53 | 60 s | 6 | 624 | |
| demo54 | 56 s | 6 | 544 | |
| demo55 | 73 s | 7 | 764 | |
| demo56 | 42 s | 10 | 815 | policy ran less (368 cmds) |
| **Total 38–56** | 1,107 s | | **11,814** | |

**Data balance between the branches (round 2):**

| | Episodes | Operator time | Training frames |
|---|---|---|---|
| Demos 108–123 | 13 | ≈ 276 s | ≈ 8,200 |
| Corrections 38–56 | 19 | ≈ 1,107 s | 11,814 |

The DAgger branch gets about 44% more training frames than the demo branch in round 2. Report this in the comparison.

In demo47 and demo48 the takeover came almost immediately, so they're closer to demonstrations than to corrections of policy errors.

A frame-matched variant, if a reviewer asks: use the episodes in recording order until the frames equal the v5 new-demo frames, for example 38–50 (8,115 frames).

## 5. Problems met and fixes

| Symptom | Cause | Fix / rule |
|---|---|---|
| demo110 rejected (servoJ fault) | The robot control script stopped mid-episode | Restart the backend. Keep VR motion smooth, and don't touch the pendant while the backend runs |
| demo114 / first 120 / 121: no arm motion | The Quest stopped sending `/vr/right_hand/pose` | Wake the controller, turn hand tracking off, restart the app. Check with `ros2 topic hz /vr/right_hand/pose` (~30 Hz). Before pressing B, move the arm once with Trigger |
| demo115 rejected | About 1 s gap in `/joint_states`, after backend restarts | Exclude it. Wait 1–2 s after `RECORDING` before moving |
| `sequence size exceeds remaining buffer` (burst of ~100 lines) | One malformed DDS message, probably from the Quest reconnecting. It also appeared in the backend endpoint and in `dagger_bridge` | Harmless if it happens once outside a recording. If it repeats continuously, restart the Quest app |
| Correction recorder shows `WAITING for cameras/robot` | It also needs `/dagger/status`, which only exists while the policy runner is running | Start the policy runner; the recorder then shows `READY` |
| "Stopping discovery..." in the log | Normal: the recorder found all its topics. Recording continues | Recording ends only at `DATASET STOPPING` → `IDLE demoN` |
| demo108/109 "not visible" in the file manager | Alphabetical sorting (`demo10…`, `demo108`, `demo11…`) | Sort by date, or run `ls … \| sort -V` |
| Main disk 100% full | Bags are about 3 GB/min, and correction episodes are about 3–4 GB each | **Free space before the next recording session** (14 GB left at the end) |

**Operator notes for this session:** demos 108–123, bad 110 114 115, 13 good. Corrections 38–56, no bad records.

**Episode check commands:**
- Demonstrations (read-only):
  ```bash
  bash scripts/workflow.sh convert inspect data/bags_clean_table/demoN --selection demonstration
  ```
  This must report `"conversion_ready": true`.
- Corrections (read-only):
  ```bash
  bash scripts/workflow.sh convert inspect data/bags_dagger/demoN --selection corrections --pause-policy include
  ```
  This lists `"windows"` with `"frames"`.

`conversion_ready: true` alone does not prove the arm moved (see demo114). Also check that `/teleop/target_pose` has more than 0 messages in the recorder's "Recorded messages" summary.

## 6. Next steps (handover)

Run everything from `~/Kosenkov/vr-dagger`. None of these steps touch the robot. The outputs go to `/` (about 187 GB free).
**Don't press Ctrl+C during conversion.** It writes PNGs first and encodes the MP4s at the end. An interrupted run leaves a partial folder; delete it with `rm -rf` before rerunning.

### 6.1 Convert the round 2 demos (v5)
```bash
EXCLUDE=" 110 114 115 "
for n in $(seq 108 123); do
  [[ "$EXCLUDE" == *" $n "* ]] && continue
  bash scripts/workflow.sh convert convert data/bags_clean_table/demo$n \
    --root data/lerobot_clean_table_v3/demo$n --selection demonstration || echo "FAILED demo$n"
done 2>&1 | tee outputs/train/logs/convert_clean_table_v5_new.log
grep FAILED outputs/train/logs/convert_clean_table_v5_new.log     # must print nothing
```
`data/lerobot_clean_table_v3/` holds only demonstrations: 44–89 (36), 93–107 (13), and now 108–123 (13).

### 6.2 Merge and train v5 (31d + 13d + 13d)
```bash
bash scripts/workflow.sh merge demonstration --source data/lerobot_clean_table_v3 \
  --root data/lerobot/ur3_clean_table_v5 --validation-demos 47 56 64 74 85
# expect 62 episodes = 57 train + 5 val

ACTUAL_DATASET_ROOT="$PWD/data/lerobot/ur3_clean_table_v5" \
ACTUAL_TRAIN_OUTPUT="$PWD/outputs/train/diffusion_ur3_clean_table_v5_run1" \
ACTUAL_TRAIN_STEPS=10000 \
bash scripts/workflow.sh train --save_freq=1000 --job_name=diffusion_ur3_clean_table_v5_run1 \
  2>&1 | tee outputs/train/logs/diffusion_ur3_clean_table_v5_run1.log
```
Training takes about 12 min on the RTX 4090 and produces about 11 GB of checkpoints. Use the same settings as v3, v4 and dagger_v3: 10,000 steps, batch 16, seed 42.

New-demo frame count = total frames of v5 − total frames of v4 (26,690). Read both from `merge_provenance.json`.

### 6.3 Convert the round 2 corrections (dagger_v4)
Convert the round 2 set, demo38–56 (all 19):
```bash
for n in $(seq 38 56); do
  bash scripts/workflow.sh convert convert data/bags_dagger/demo$n \
    --root data/lerobot_dagger_v4/demo$n --selection corrections --pause-policy include \
    || echo "FAILED demo$n"
done 2>&1 | tee outputs/train/logs/convert_dagger_v4.log
grep FAILED outputs/train/logs/convert_dagger_v4.log
```

### 6.4 Merge and train dagger_v4 (31d + 12c + 19c)
The base is the **v3 demonstration dataset** (it holds the holdout). The corrections are **all round 1 exports + the selected round 2 exports**:
```bash
R1=$(for n in 22 23 24 25 26 27 29 30 32 33 35 36; do printf 'data/lerobot_dagger_v3/demo%s ' $n; done)
R2=$(for n in $(seq 38 56); do printf 'data/lerobot_dagger_v4/demo%s ' $n; done)
bash scripts/workflow.sh merge corrections \
  --demonstrations data/lerobot/ur3_clean_table_v3 \
  --corrections $R1 $R2 \
  --root data/lerobot/ur3_clean_table_dagger_v4

ACTUAL_DATASET_ROOT="$PWD/data/lerobot/ur3_clean_table_dagger_v4" \
ACTUAL_TRAIN_OUTPUT="$PWD/outputs/train/diffusion_ur3_clean_table_dagger_v4_run1" \
ACTUAL_TRAIN_STEPS=10000 \
bash scripts/workflow.sh train --save_freq=1000 --job_name=diffusion_ur3_clean_table_dagger_v4_run1 \
  2>&1 | tee outputs/train/logs/diffusion_ur3_clean_table_dagger_v4_run1.log
```
Check the merge:
- `merge_provenance.json` must list the 5 validation demos (47 56 64 74 85) and 12 round 1 + 19 round 2 correction exports.
- The added round 2 correction frames should be ≈ 11,814.

### 6.5 Evaluate on the robot
- Evaluate v5 and dagger_v4 (checkpoint `010000`) from the same marked start positions, ≥ 20 trials each, with no VR help.
- Add the results to the "+ demos" and "+ correction" columns of `experiments.ods`.

Run the policy (backend and cameras already up):
```bash
export POLICY_PATH="$PWD/outputs/train/<run>/checkpoints/010000/pretrained_model"
bash scripts/workflow.sh policy --execute      # keys: p policy, v VR, s stop, q quit
```

### 6.6 Housekeeping
- Free space on the Main disk (`/media/isr-lab-4/Main`, which holds `data/bags*`) before recording again.
- Write a session log for 29 Nov: dagger_v3 conversion and training, which is not documented anywhere.
- SmolVLA: not started. The plan is a `smolvla` branch in `~/Kosenkov/vr-dagger` with `uv add transformers num2words`, the same datasets, and outputs under `outputs/train/smolvla_*`. The runner currently supports diffusion only.

## 7. Paths

| What | Path |
|---|---|
| Raw demos | `~/Kosenkov/vr-dagger/data/bags_clean_table/` (on the Main disk) |
| Raw corrections | `~/Kosenkov/vr-dagger/data/bags_dagger/` (on the Main disk) |
| Converted demos | `~/Kosenkov/vr-dagger/data/lerobot_clean_table_v3/demoN` |
| Converted corrections | `data/lerobot_dagger_v3/` (round 1), `data/lerobot_dagger_v4/` (round 2) |
| Merged datasets | `data/lerobot/ur3_clean_table_{v3,v4,v5}`, `ur3_clean_table_dagger_{v3,v4}` |
| Models | `outputs/train/diffusion_ur3_clean_table_{v3,v4,v5,dagger_v3,dagger_v4}_run1/checkpoints/010000/pretrained_model` |
| Logs | `outputs/train/logs/` |
| Results table | `/home/isr-lab-4/Golubev/vr_dagger/experiments.ods` |
