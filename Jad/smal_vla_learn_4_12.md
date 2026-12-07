# SmolVLA training: what was trained, on which recordings (2–4 Dec 2026)

This note explains how the five **SmolVLA** models were trained:
- which recordings ("videos") went into each model
- how the training was run
- what has and has not been checked yet

The SmolVLA models mirror the five existing diffusion models, so the same demonstration-vs-DAgger comparison can be made with a second, larger policy type. Earlier context: `session_log_2026-12-02.md` in this folder.

All paths are relative to `~/Kosenkov/vr-dagger` (`/home/isr-lab-4/Kosenkov/vr-dagger`).

## 1. Status: all five SmolVLA models are trained

| SmolVLA model (`outputs/train/…`) | Dataset | Content | Train / val episodes | Time | Final train loss | Val loss (step 20k) | Status |
|---|---|---|---|---|---|---|---|
| `smolvla_ur3_clean_table_v3_run1` | `ur3_clean_table_v3` | 31d | 31 / 5 | 2 h 17 min | 0.008 | 0.294 | ✅ 3 Dec |
| `smolvla_ur3_clean_table_v4_run1` | `ur3_clean_table_v4` | 31d + 13d | 44 / 5 | 2 h 17 min | 0.010 | 0.350 | ✅ 2 Dec |
| `smolvla_ur3_clean_table_v5_run1` | `ur3_clean_table_v5` | 31d + 13d + 13d | 57 / 5 | 2 h 22 min | 0.010 | 0.292 | ✅ 2 Dec |
| `smolvla_ur3_clean_table_dagger_v3_run1` | `ur3_clean_table_dagger_v3` | 31d + 12c | 109 / 5 | 2 h 14 min | 0.009 | 0.240 | ✅ 3 Dec |
| `smolvla_ur3_clean_table_dagger_v4_run1` | `ur3_clean_table_dagger_v4` | 31d + 12c + 12c | 147 / 5 | 2 h 14 min | 0.010 | 0.220 | ✅ 3 Dec |

**d** = demonstration, **c** = correction recording. Every run finished all 20,000 steps with no errors.

The model to use for each run is **`checkpoints/020000/pretrained_model`**. Checkpoints `005000`, `010000` and `015000` are also kept.

## 2. Which recordings were used

### 2.1 Where the recordings come from

- **Recording ("bag").** Each recording is a ROS 2 bag. It holds two camera video streams, the **wrist** camera and the **external** camera, plus the robot state and the VR commands.
- **Two bag folders:**
  - **Demonstrations** (operator drives with VR from start to finish): `data/bags_clean_table/demoN`
  - **Corrections** (the policy drives, and the operator takes over with VR when it goes wrong): `data/bags_dagger/demoN`
- **Conversion.** Each bag is converted into a LeRobot episode: the videos become `.mp4` files, and state and actions become `.parquet` files. The episodes are then merged into one dataset per model under `data/lerobot/`. Training reads only these merged datasets; it never reads the bags directly.

⚠️ **The two bag folders number their recordings independently.** For example, `bags_clean_table/demo44` (a demonstration) and `bags_dagger/demo44` (a correction) are different recordings.

### 2.2 Demonstration recordings (`data/bags_clean_table/`)

| Group | Recordings | Count | In datasets |
|---|---|---|---|
| **Baseline** | demo44 45 46 49 50 51 52 53 54 55 57 58 60 61 62 63 68 69 71 73 75 76 77 78 81 82 84 86 87 88 89 | 31 | all five |
| **Validation (never trained on)** | demo47 56 64 74 85 | 5 | all five, as the last 5 episodes |
| **Round 1 demos** | demo93 94 95 96 97 98 100 101 102 103 104 106 107 | 13 | v4, v5 |
| **Round 2 demos** | demo108 109 111 112 113 116 117 118 119 120 121 122 123 | 13 | v5 |

Round 2 demos 110, 114 and 115 were bad recordings (a servoJ fault, a joint gap, and a lost Quest pose). They were not used and their bags were deleted.

### 2.3 Correction recordings (`data/bags_dagger/`)

A correction recording keeps only the parts where the operator was in control (VR). Each continuous VR window becomes **one training episode**, so one recording can give several episodes.

| Group | Recordings | Count | Policy being corrected | Training episodes | Frames | In datasets |
|---|---|---|---|---|---|---|
| **Round 1** | demo22 23 24 25 26 27 29 30 32 33 35 36 | 12 | diffusion v3 | 78 | +6,566 | dagger_v3, dagger_v4 |
| **Round 2** | demo44 45 46 49 50 53 54 55 56 58 61 63 | 12 | diffusion dagger_v3 | 38 | +2,308 | dagger_v4 |

Round 2 was recorded on 2 Dec; an earlier attempt from 1 Dec was deleted.
- **demo47:** contains no correction (the operator never switched to VR), so it could not be converted.
- **Excluded by the operator:** demo48 51 52 57 59 60 62. Their bags were deleted.

### 2.4 Resulting datasets (`data/lerobot/…`)

| Dataset | Episodes | Frames | Frames added |
|---|---|---|---|
| `ur3_clean_table_v3` | 36 | 19,615 | — |
| `ur3_clean_table_v4` | 49 | 26,690 | +7,075 demo |
| `ur3_clean_table_v5` | 62 | 34,797 | +8,107 demo |
| `ur3_clean_table_dagger_v3` | 114 | 26,181 | +6,566 correction |
| `ur3_clean_table_dagger_v4` | 152 | 28,489 | +2,308 correction |

- **Round 1 is balanced:** +7,075 vs +6,566 frames.
- **Round 2 is not:** +8,107 vs +2,308, because the round 2 corrections were short. Keep this in mind when comparing v5 with dagger_v4.

**SmolVLA and diffusion were trained on exactly the same datasets,** so each SmolVLA model can be compared directly with its diffusion twin, `outputs/train/diffusion_ur3_clean_table_<dataset>_run1`.

## 3. How SmolVLA was trained

### 3.1 Software setup (once)

SmolVLA lives on a separate git branch, **`smolvla`**, in vr-dagger. The branch adds the `smolvla` extra (transformers, num2words) to the lerobot dependency. It's committed there as `a02ea3e Add SmolVLA training dependencies`. The diffusion setup on `master` is unchanged.

```bash
git checkout smolvla          # needed for every SmolVLA command
git checkout master && uv sync # back to the diffusion-only environment
```

### 3.2 Training command

The command is the same for all five models; only the dataset name changes (`v3`, `v4`, `v5`, `dagger_v3`, `dagger_v4`). `workflow.sh train` is diffusion-only, so `lerobot-train` is called directly:

```bash
cd ~/Kosenkov/vr-dagger
DS=v5   # v3 | v4 | v5 | dagger_v3 | dagger_v4
ROOT="$PWD/data/lerobot/ur3_clean_table_$DS"
SPLIT=$(python3 -c "import json;p=json.load(open('$ROOT/merge_provenance.json'));print((len(p['validation_demos'])-0.5)/p['total_episodes'])")
uv run --frozen lerobot-train \
  --policy.path=lerobot/smolvla_base --policy.device=cuda --policy.push_to_hub=false \
  --policy.empty_cameras=1 \
  '--rename_map={"observation.images.external":"observation.images.camera1","observation.images.wrist":"observation.images.camera2"}' \
  --dataset.repo_id=local/ur3-clean-table-${DS//_/-} --dataset.root="$ROOT" \
  --dataset.video_backend=pyav --dataset.eval_split="$SPLIT" \
  --batch_size=32 --num_workers=4 --log_freq=50 --env_eval_freq=0 \
  --seed=42 --steps=20000 --save_freq=5000 --eval_steps=1000 --max_eval_samples=128 \
  --output_dir="$PWD/outputs/train/smolvla_ur3_clean_table_${DS}_run1" --job_name=smolvla_ur3_clean_table_${DS}_run1 \
  2>&1 | tee outputs/train/logs/smolvla_ur3_clean_table_${DS}_run1.log
```

What the options mean:

| Option | Meaning |
|---|---|
| `--policy.path=lerobot/smolvla_base` | Start from the pretrained SmolVLA (450M parameters; downloaded once to `~/.cache/huggingface`). Only 100M parameters (the action expert) are trained; the vision-language part is frozen. |
| `--rename_map`, `--policy.empty_cameras=1` | SmolVLA expects cameras named `camera1/2/3`. The external camera becomes camera1, the wrist camera camera2, and the third slot is left empty. |
| `--dataset.eval_split` | Holds out exactly the last 5 episodes (validation demos 47 56 64 74 85), the same as for diffusion. |
| `--steps=20000 --batch_size=32 --seed=42` | The same for all five runs. |
| Task text | Comes from the dataset: `"pick blue ball and place on the tube"`. |

### 3.3 Practical notes

- **Resources:** about 2.4 steps/s and 14 GB of GPU memory on the RTX 4090; about 2 h 15 min per model. The time depends on the number of steps, not on the dataset size.
- **One run at a time:** two runs don't fit in 24 GB. Run them in `tmux` (`tmux new -s smolvla`, detach with Ctrl+B then D).
- **Sharing the GPU:** don't run a policy on the robot or the offline comparison while training. The robot backend (`./scripts/run.sh up`) and VR teleoperation don't use the GPU and are fine during training.
- **Quiet start:** after `Loading weights: 100%` the program prints nothing for about 2 minutes before `Training: 0%` appears. This is normal.
- **Disk:** each run takes a few GB on `/`. The bags are on the Main disk, which is nearly full (about 20 GB free).

### 3.4 Comparison with diffusion

| | Diffusion | SmolVLA |
|---|---|---|
| Starts from | scratch | pretrained `lerobot/smolvla_base` |
| Steps / batch | 10,000 / 16 | 20,000 / 32 |
| Time per model | about 12 min | about 2 h 15 min |
| Checkpoint for evaluation | `checkpoints/010000/pretrained_model` | `checkpoints/020000/pretrained_model` |
| Moves per prediction | 8 | 50 predicted (the number executed is configurable) |
| Inference time | about 55 ms | about 90 ms |

## 4. What the results show so far

### 4.1 Validation loss (from the training logs)

| Model | Val loss at 20k | Lowest val loss during training |
|---|---|---|
| v3 (31d) | 0.294 | 0.161 |
| v4 (31d + 13d) | 0.350 | 0.145 |
| v5 (31d + 13d + 13d) | 0.292 | 0.159 |
| dagger_v3 (31d + 12c) | 0.240 | 0.134 |
| dagger_v4 (31d + 12c + 12c) | **0.220** | **0.105** |

- **The DAgger models have the lowest validation loss.** That's consistent with the diffusion round 1 robot results, where dagger_v3 brought the ball to the target far more often than v4.
- **This number is only an indicator.** In every run the validation loss is lowest around step 1,000–5,000 and then rises. For SmolVLA this does **not** mean the later checkpoints are worse: the direct action test below shows checkpoint 020000 is better than 005000. SmolVLA's flow-matching loss is noisy, so use robot trials, or at least the offline action test, to compare models.

### 4.2 Offline action test (v5 only so far)

Script: `~/Kosenkov/ur3-vr-teleoperation/tmp/compare_policies_offline.py`. It replays the 5 validation episodes (recorded images and state), compares each model's first 8 predicted actions with what the operator did, and needs no robot.

| Model | 8-step position error | Gripper state accuracy | Time per prediction |
|---|---|---|---|
| Diffusion v5 | **0.53 cm** | 92.0% | 55 ms |
| SmolVLA v5 @ 5,000 | 0.87 cm | 91.8% | 89 ms |
| SmolVLA v5 @ 10,000 | 0.65 cm | 92.7% | 90 ms |
| SmolVLA v5 @ 20,000 | 0.61 cm | **93.0%** | 91 ms |

SmolVLA @ 20,000 is close to diffusion: slightly worse in position and slightly better on the gripper.

This test **cannot predict task success**. Over 8 steps (0.27 s) the arm moves only a few millimetres, so even a model that never moves scores 0.36 cm. Success rates must come from the robot.

## 5. What is not done yet

1. **SmolVLA cannot run on the robot yet.** `workflow.sh policy` (`scripts/dagger_rollout.py`) only loads diffusion. The plan is a copy, `scripts/smolvla_rollout.py`, on the `smolvla` branch, with these changes:
   - load `SmolVLAPolicy`
   - take the 16-D state size from the saved normalizer stats
   - send the task text with every observation
   - add `--action-steps` (default 10 of the 50 predicted moves)

   The patch commands were given in chat on 2 Dec. **The file has not been created yet.** Test without `--execute` (preview, the arm doesn't move) before any real run.
2. **Offline test of all 10 models** (5 diffusion + 5 SmolVLA) with the script above, the same `--root data/lerobot/ur3_clean_table_v5` and checkpoint 020000 for SmolVLA. About 30–40 minutes, GPU free.
3. **Robot evaluation:** diffusion v5 vs dagger_v4 first, then SmolVLA. At least 20 trials per model, the same alternated start positions, phases scored in order.
