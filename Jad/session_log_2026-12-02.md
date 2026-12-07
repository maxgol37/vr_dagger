# Session log — 2 Dec 2026

The study compares two ways to improve the UR3 pick-and-place diffusion policy: adding VR demonstrations or adding VR corrections (DAgger). Today:

1. The DAgger round-2 corrections were re-recorded and **dagger_v4** was retrained.
2. Disk space was freed on the Main disk.
3. **SmolVLA** was trained for the first time, on v5, and compared offline with diffusion.

All commands run from `~/Kosenkov/vr-dagger` unless noted. Abbreviations: **d** = demonstration episodes, **c** = correction episodes. Previous log: `session_log_2026-11-28.md`; the 1 Dec log is `../Max/learning_log_2026-12-01.md`.

## 1. Current models and datasets

All datasets use the same 5 validation demos: **47, 56, 64, 74, 85**. They are the last 5 episodes of every merged dataset and are never trained on.

| Dataset (`data/lerobot/…`) | Content | Episodes | Frames | Added vs. previous |
|---|---|---|---|---|
| `ur3_clean_table_v3` | 31d (baseline) | 36 | 19,615 | — |
| `ur3_clean_table_v4` | 31d + 13d | 49 | 26,690 | +7,075 |
| `ur3_clean_table_v5` | 31d + 13d + 13d | 62 | 34,797 | **+8,107** |
| `ur3_clean_table_dagger_v3` | 31d + 12c | 114 | 26,181 | +6,566 vs v3 |
| `ur3_clean_table_dagger_v4` | 31d + 12c + **12c** | 152 | 28,489 | **+2,308** |

A DAgger "episode" is one correction window, so the episode counts are higher than the number of recordings.

Diffusion models, each with 10,000 steps, batch 16 and seed 42, checkpoint `checkpoints/010000/pretrained_model`:

| Model (`outputs/train/…`) | Trained on |
|---|---|
| `diffusion_ur3_clean_table_v3_run1` | v3 |
| `diffusion_ur3_clean_table_v4_run1` | v4 |
| `diffusion_ur3_clean_table_v5_run1` | v5 |
| `diffusion_ur3_clean_table_dagger_v3_run1` | dagger_v3 |
| `diffusion_ur3_clean_table_dagger_v4_run1` | dagger_v4, **retrained today at 12:48** |
| `OLD_diffusion_ur3_clean_table_dagger_v4_run1` | old dagger_v4 built on the deleted corrections; **do not evaluate**, can be deleted |

⚠️ **The two branches are no longer balanced.** Round 2 adds +8,107 frames on the demonstration branch but only +2,308 on the DAgger branch, because today's corrections were short. Report both numbers in the article.

## 2. DAgger round 2, re-recorded

- **Old round 2 deleted.** The previous round-2 corrections (bags demo44–56) were deleted, together with their export and the merged dataset.
- **New recording:** demo44–63, made with `diffusion_ur3_clean_table_dagger_v3_run1` at checkpoint 010000.
- **Excluded by the operator:** 48, 51, 52, 57, 59, 60, 62.
- **Failed conversion:** demo47. It contains no correction: the whole episode is POLICY mode, and VR was never selected. Lesson: **press v at least once in every correction episode.**
- **Used (12):** 44 45 46 49 50 53 54 55 56 58 61 63.

The notes in `Max/notes_2_12_26` say "31d + 12c + 13c". The actual count is **12c + 12c**.

Commands used:

```bash
# convert
EPS="44 45 46 49 50 53 54 55 56 58 61 63"
for n in $EPS; do
  bash scripts/workflow.sh convert convert data/bags_dagger/demo$n \
    --root data/lerobot_dagger_v4/demo$n --selection corrections --pause-policy include || echo "FAILED demo$n"
done 2>&1 | tee outputs/train/logs/convert_dagger_v4.log

# merge: v3 base + 12 round-1 exports + 12 round-2 exports (24 exports)
R1=$(for n in 22 23 24 25 26 27 29 30 32 33 35 36; do printf 'data/lerobot_dagger_v3/demo%s ' $n; done)
R2=$(for n in $EPS; do printf 'data/lerobot_dagger_v4/demo%s ' $n; done)
bash scripts/workflow.sh merge corrections --demonstrations data/lerobot/ur3_clean_table_v3 \
  --corrections $R1 $R2 --root data/lerobot/ur3_clean_table_dagger_v4

# train
ACTUAL_DATASET_ROOT="$PWD/data/lerobot/ur3_clean_table_dagger_v4" \
ACTUAL_TRAIN_OUTPUT="$PWD/outputs/train/diffusion_ur3_clean_table_dagger_v4_run1" \
ACTUAL_TRAIN_STEPS=10000 \
bash scripts/workflow.sh train --save_freq=1000 --job_name=diffusion_ur3_clean_table_dagger_v4_run1 \
  2>&1 | tee outputs/train/logs/diffusion_ur3_clean_table_dagger_v4_run1.log
```

## 3. Disk cleanup

The Main disk holds the bags and was at 4.1 GB free. Bags that are in no dataset were deleted:
- bad demos: 110, 114, 115
- unused corrections: 47, 48, 51, 52, 57, 59, 60, 62

Main now has about **20 GB free**. A correction bag is about 3 GB, so that's room for about 6 more recordings.

The LeRobot datasets (mp4 videos) are on `/`, which has about 150 GB free, and total only about 17 GB. Deleting them would not free the Main disk. Never delete only the `.mp4` files: that breaks the dataset.

## 4. SmolVLA (first experiment)

### Setup

The setup is on a separate branch, `smolvla`, in vr-dagger; `master` is unchanged. The only change is adding the `smolvla` extra to the lerobot dependency:

```bash
git checkout -b smolvla
sed -i 's/"lerobot\[core_scripts,training,diffusion\]"/"lerobot[core_scripts,training,diffusion,smolvla]"/' pyproject.toml
uv lock && uv sync
```

To go back to diffusion: `git checkout master && uv sync`. The `.venv` is shared by both branches.

### Training command (v5)

`workflow.sh train` is diffusion-only, so `lerobot-train` is called directly. The settings:
- **Base model:** starts from the pretrained `lerobot/smolvla_base`.
- **Cameras:** SmolVLA expects `camera1/2/3`. The external camera is mapped to camera1 and the wrist camera to camera2; the third camera slot is left empty.
- **Validation:** the same 5 validation demos as diffusion.

```bash
ROOT="$PWD/data/lerobot/ur3_clean_table_v5"
SPLIT=$(python3 -c "import json;p=json.load(open('$ROOT/merge_provenance.json'));print((len(p['validation_demos'])-0.5)/p['total_episodes'])")
uv run --frozen lerobot-train \
  --policy.path=lerobot/smolvla_base --policy.device=cuda --policy.push_to_hub=false \
  --policy.empty_cameras=1 \
  '--rename_map={"observation.images.external":"observation.images.camera1","observation.images.wrist":"observation.images.camera2"}' \
  --dataset.repo_id=local/ur3-clean-table-v5 --dataset.root="$ROOT" \
  --dataset.video_backend=pyav --dataset.eval_split="$SPLIT" \
  --batch_size=32 --num_workers=4 --log_freq=50 --env_eval_freq=0 \
  --seed=42 --steps=20000 --save_freq=5000 --eval_steps=1000 --max_eval_samples=128 \
  --output_dir="$PWD/outputs/train/smolvla_ur3_clean_table_v5_run1" --job_name=smolvla_ur3_clean_table_v5_run1 \
  2>&1 | tee outputs/train/logs/smolvla_ur3_clean_table_v5_run1.log
```

- **Split:** 57 training and 5 validation episodes.
- **Parameters:** 450M in total, of which 100M are trained (the vision-language backbone is frozen).
- **Speed and memory:** 2.34 steps/s and 14 GB of VRAM on the RTX 4090; 20,000 steps took **2 h 22 min**.
- **Checkpoints:** `005000`, `010000`, `015000`, `020000`.
- **Final training loss:** 0.010.

### Validation loss is misleading

The validation `eval_loss` was lowest at step 1,000 (0.159) and rose to 0.292 by step 20,000. That looks like overfitting. However, SmolVLA's flow-matching loss is a noisy proxy for action quality, and the direct action test below shows the opposite trend. Choose SmolVLA checkpoints with the offline test or robot trials, not with `eval_loss`. The diffusion `eval_loss` is a different loss and cannot be compared with SmolVLA's.

### Offline comparison on the 5 validation episodes

Script: `~/Kosenkov/ur3-vr-teleoperation/tmp/compare_policies_offline.py`. It feeds the recorded images and state of the validation episodes into each model and compares the first 8 predicted actions with the recorded actions. It evaluates every 15th frame, 182 contexts per model. Diffusion uses DDIM with 30 steps, as on the robot.

```bash
D=outputs/train/diffusion_ur3_clean_table_v5_run1/checkpoints/010000/pretrained_model
S=outputs/train/smolvla_ur3_clean_table_v5_run1/checkpoints
uv run --frozen python ~/Kosenkov/ur3-vr-teleoperation/tmp/compare_policies_offline.py \
  --root data/lerobot/ur3_clean_table_v5 \
  --policy $D $S/005000/pretrained_model $S/010000/pretrained_model $S/020000/pretrained_model
```

| Model | First-step error (cm) | 8-step error (cm) | Angle error (deg) | Gripper MAE | Gripper state accuracy | Time per prediction (ms) |
|---|---|---|---|---|---|---|
| Diffusion v5 @ 10,000 | **0.44** | **0.53** | **1.0** | 0.093 | 92.0% | **55** |
| SmolVLA v5 @ 5,000 | 0.79 | 0.87 | 1.3 | 0.097 | 91.8% | 89 |
| SmolVLA v5 @ 10,000 | 0.54 | 0.65 | 1.2 | 0.085 | 92.7% | 90 |
| SmolVLA v5 @ 20,000 | 0.49 | 0.61 | 1.1 | **0.079** | **93.0%** | 91 |

The "hold" baseline, a model that never moves, scores 0.36 cm.

**Conclusions:**
- **SmolVLA @ 20,000 is close to diffusion:** 0.08 cm worse in position and slightly better on the gripper. Longer training helps, so keep 20,000 steps and use checkpoint **020000**.
- **90 ms per prediction is fast enough for the robot**, because one prediction covers several moves.
- **This test cannot predict task success.** All models, including diffusion, which works on the robot, are above the hold baseline, because over 8 steps (0.27 s) the arm moves only a few millimetres. The test is useful for comparing models with each other. Success rates must come from robot trials.

### Running SmolVLA on the robot (prepared, NOT yet applied)

`scripts/dagger_rollout.py` (used by `workflow.sh policy`) only loads diffusion. The plan is a separate copy, `scripts/smolvla_rollout.py`, on the `smolvla` branch, with 4 changes:

1. **Load the model:** `SmolVLAPolicy` instead of `DiffusionPolicy`, without the DDIM settings.
2. **State size:** take it from the saved normalizer stats. SmolVLA's `config.json` keeps the 6-D state label of the base model, but the model was trained on our 16-D state.
3. **Task text:** send `"pick blue ball and place on the tube"` with every observation.
4. **`--action-steps`:** the number of the 50 predicted moves to execute before predicting again. The default is 10 (about 0.33 s), comparable to diffusion's 8.

The keys, the bridge and the safety logic are unchanged. The patch commands and the preview and execute commands were given in the chat on 2 Dec; run the preview (without `--execute`) first.

```bash
export POLICY_PATH="$PWD/outputs/train/smolvla_ur3_clean_table_v5_run1/checkpoints/020000/pretrained_model"
uv run --frozen python scripts/smolvla_rollout.py --policy "$POLICY_PATH" \
  --gripper-mode hysteresis --gripper-open-threshold 0.3 --gripper-close-threshold 0.5 --action-steps 10   # add --execute for the real run
```

### Planned SmolVLA models

| Dataset | Diffusion | SmolVLA |
|---|---|---|
| v3 | ✅ | ⏳ `smolvla_ur3_clean_table_v3_run1` |
| v4 | ✅ | ⏳ `smolvla_ur3_clean_table_v4_run1` |
| v5 | ✅ | ✅ `smolvla_ur3_clean_table_v5_run1` (use 020000) |
| dagger_v3 | ✅ | ⏳ `smolvla_ur3_clean_table_dagger_v3_run1` |
| dagger_v4 | ✅ | ⏳ `smolvla_ur3_clean_table_dagger_v4_run1` |

Each takes about 2.5 h at 20,000 steps. Train them one after another, never in parallel (14 GB each on a 24 GB GPU), and not while running a policy on the robot.

## 5. Next steps

1. **Robot evaluation of diffusion v5 vs dagger_v4:** at least 20 trials each, the same start positions alternated, phases scored in order (if pick = 0, then bring and place = 0).
2. **Optional DAgger round 3:** 5 corrections of `dagger_v4`, which become demo64–68, giving **dagger_v5** = 31d + 12c + 12c + 5c. This also narrows the frame gap to v5. Record with the GPU free: no training running.
3. **SmolVLA on the robot:** apply `smolvla_rollout.py`, preview, then execute.
4. **Train the remaining 4 SmolVLA models** overnight.
5. **Housekeeping:** delete `OLD_diffusion_ur3_clean_table_dagger_v4_run1` (11 GB) and the intermediate diffusion checkpoints `001000`–`009000` if space is needed on `/`.
