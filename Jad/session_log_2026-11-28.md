# Session log: 28 Nov 2026

UR3 VR-DAgger setup. All data paths are relative to `~/Kosenkov/vr-dagger/` unless stated otherwise.
Previous logs: [../session_log_2026-11-23.md](../session_log_2026-11-23.md), [../session_log_2026-11-25.md](../session_log_2026-11-25.md).

## Summary

| Item | Result |
|---|---|
| Policy run stopped with `Missing/stale live sources: wrist, external` | Cameras container had crashed 2 days earlier (USB disconnect) → restarted |
| Backend robot bridge crashed (`Segmentation fault`) | Backend restarted too quickly; clean restart fixed it |
| VR arm not following | Quest was not tracking the right controller (pose not sent) |
| Unity Build and Run: app does not start on the Quest | Application Entry Point changed to GameActivity → set back to Activity |
| New demonstrations | demo90–demo107 recorded (`data/bags_clean_table/`) |
| New DAgger episodes | demo15–16 recorded with the v3 model (`data/bags_dagger/`) |
| New dataset | `data/lerobot/ur3_clean_table_v4`: 49 episodes (44 train + 5 validation) |
| New model | `outputs/train/diffusion_ur3_clean_table_v4_run1` |

## 1. Where everything is

### Pipeline
```
recording (raw)              →  converted (LeRobot)                     →  merged (training dataset)       →  model
data/bags_clean_table/demoN     data/lerobot_clean_table_v3/demoN          data/lerobot/ur3_clean_table_v4     outputs/train/diffusion_ur3_clean_table_v4_run1
```

### Raw recordings (ROS bags, ~1 GB each, kept)
| Folder | Content |
|---|---|
| `data/bags_clean_table/` | All normal VR demonstrations, demo1–demo107 (98 GB) |
| `data/bags_dagger/` | Policy + VR correction episodes: demo1–14 (old round, 16–17 Nov), demo15–16 (new, recorded with v3_run1) (49 GB) |

### Converted episodes (LeRobot format, one folder per episode, MP4 inside)
| Folder | Content |
|---|---|
| `data/lerobot_clean_table/` | Old series demo1–35 (old converter), 33 episodes |
| `data/lerobot_dagger/` | Correction windows from old DAgger demo1–12 |
| `data/lerobot_clean_table_v2/` | Test conversions only (demo36, demo41) |
| `data/lerobot_clean_table_v3/` | **Current series**: 49 episodes = demo44–89 (36) + demo93–107 (13) |

Videos: `data/lerobot_clean_table_v3/demoN/videos/observation.images.{external,wrist}/chunk-000/file-000.mp4`

### Merged training datasets (`data/lerobot/`)
| Dataset | Episodes (train + val) | Frames | Built from | Validation |
|---|---|---|---|---|
| `ur3_clean_table_v1` | 33 (28 + 5) | 16,482 | old series demo1–35 | 6 12 20 28 35 |
| `ur3_clean_table_dagger_v1` | 82 (77 + 5) | 19,582 | v1 + correction windows from 9 old DAgger episodes | 6 12 20 28 35 |
| `ur3_clean_table_v3` | 36 (31 + 5) | 19,615 | demo44–89 | 47 56 64 74 85 |
| `ur3_clean_table_v4` | 49 (44 + 5) | 26,690 | v3 + demo93–107 | 47 56 64 74 85 |

Excluded from v3/v4:
- by operator (bad attempts): 48 59 65 66 67 70 79 80
- by converter (robot data missing for ~1 s at the start): 72 83 99 105
- demo90–92 are recorded but not included in v4

Each merged dataset has `merge_provenance.json` listing exactly which episodes it contains.

### Models (`outputs/train/`), ~11 GB each, checkpoints every 1000 steps
| Model | Dataset | POLICY_PATH |
|---|---|---|
| `diffusion_ur3_clean_table_run4` | v1 | `outputs/train/diffusion_ur3_clean_table_run4/checkpoints/010000/pretrained_model` |
| `diffusion_ur3_clean_table_dagger_v1_run1` (old) | dagger_v1 | `outputs/train/diffusion_ur3_clean_table_dagger_v1_run1/checkpoints/010000/pretrained_model` |
| `diffusion_ur3_clean_table_v3_run1` (25 Nov) | v3 | `outputs/train/diffusion_ur3_clean_table_v3_run1/checkpoints/010000/pretrained_model` |
| `diffusion_ur3_clean_table_v4_run1` (today) | v4 | `outputs/train/diffusion_ur3_clean_table_v4_run1/checkpoints/010000/pretrained_model` |

Use a model:
```bash
cd ~/Kosenkov/vr-dagger
export POLICY_PATH="$PWD/outputs/train/diffusion_ur3_clean_table_v4_run1/checkpoints/010000/pretrained_model"
bash scripts/workflow.sh policy --execute
```

## 2. Problems and fixes

### Policy: `Missing/stale live sources: wrist, external`
The cameras container had exited 2 days earlier (`No such device`, `30 consecutive failed camera reads`): the cameras were disconnected from USB while it was running. It does not restart by itself.
```bash
bash scripts/workflow.sh cameras
bash scripts/workflow.sh capture logs     # "640x480, published 30.0 FPS" for both
bash scripts/workflow.sh check            # PASS before every policy session
```

### Backend: `ur_rtde_bridge: Segmentation fault`
Crashed inside `RTDEControlInterface(...)` while uploading the control script. The robot itself was fine (RUNNING, NORMAL, no program loaded). Most likely the backend was started again too soon after the previous one. Fix:
```bash
cd ~/Kosenkov/ur3-vr-teleoperation
./scripts/run.sh down; sleep 5
TELEOP_CONTROL_MODE=STOP RTDE_ENABLE_MOTION=true RTDE_ENABLE_GRIPPER=true \
  RTDE_ENABLE_GRIPPER_FEEDBACK=true ./scripts/run.sh rtde
```
If it repeats: pendant in Remote control, no program running, no other RTDE client; power-cycle the robot if needed.

Also: moving the robot with the pendant stops the backend's control script → `EXECUTION_FAULT_RESTART_REQUIRED`. Stop the backend before using the pendant and start it again afterwards.

### VR: arm does not follow, policy works
`/vr/right_hand/active` arrives (~24 Hz) but `/vr/right_hand/pose` has no messages → the Quest is not tracking the right controller (asleep, low battery, or switched to hand tracking). Wake the controller, check the battery, turn off automatic hand tracking. Test:
```bash
docker exec -it ur3-vr-teleoperation-teleop-1 bash -c 'source /opt/ros/humble/setup.bash; ros2 topic hz /vr/right_hand/pose'   # ~30 Hz
```

### Unity Build and Run: no white screen, app does not start
Unity log: `DeploymentOperationFailedException: No activity in the manifest with action MAIN and category LAUNCHER`.
`unity/ProjectSettings/ProjectSettings.asset` had `androidApplicationEntry` changed from `1` (Activity, committed and working since 26 Oct) to `2` (GameActivity).
Fix: Project Settings → Player → Android → Other Settings → Application Entry Point: **Activity** only. Decline tools that switch it to GameActivity.
Notes: the Oculus XR Plugin signature warning is not related (Android uses the OpenXR loader). `adb devices` from the shell can be empty while Unity sees the Quest, because Unity runs its own adb.

### Viewing the camera stream
ROS host tools need the system Python 3.10, not the project venv (3.12):
```bash
deactivate 2>/dev/null; conda deactivate 2>/dev/null
source /opt/ros/humble/setup.bash; export ROS_DOMAIN_ID=77 ROS_LOCALHOST_ONLY=0
/usr/bin/python3 /opt/ros/humble/lib/rqt_image_view/rqt_image_view /cameras/wrist/image_raw
```
Do not use `scripts/camera_preview.py` while the cameras container runs (one process per camera).

### Reading joint states
```bash
docker exec -it ur3-vr-teleoperation-teleop-1 bash -c 'source /opt/ros/humble/setup.bash; ros2 topic echo /joint_states --field position'
```
Radians, order: base, shoulder, elbow, wrist 1, wrist 2, wrist 3. The pendant shows TCP in the selected Feature frame; use **Feature = Base** to compare with the data.

## 3. Training start pose

Reference: demo44 (first training episode). Video: `outputs/videos/demo44_both.mp4`, start frame: `outputs/videos/demo44_start_frame.png`.

| Joint (deg) | Base | Shoulder | Elbow | Wrist 1 | Wrist 2 | Wrist 3 |
|---|---|---|---|---|---|---|
| demo44 start | −26.25 | −60.86 | 106.93 | −32.90 | 71.19 | −11.83 |
| training starts min | −59.59 | −83.47 | 93.79 | −59.84 | 24.56 | −37.83 |
| training starts max | 14.32 | −59.32 | 141.47 | −20.36 | 91.00 | −5.84 |

demo44 TCP (Base frame): x −496.3, y 37.1, z 77.6 mm; RX/RY/RZ 1.414, −1.399, −1.265 rad. Gripper open (measured 0.012). Ball between the open fingers.
Training TCP start range: x −0.496…−0.387, y −0.275…0.064, z 0.049…0.127 m.
A pose checked today was outside this range (shoulder and wrist 3 out of range, z 1.7 cm below any training start); test from training-like starts.

## 4. Data collected today

- **Demonstrations** demo90–107 in `data/bags_clean_table/`. All finished cleanly. 93–107 converted (99 and 105 rejected).
- **DAgger** demo15–16 in `data/bags_dagger/`, recorded with `v3_run1`. Corrections for v4 should be recorded with v4 running (from demo17).
- Raw folders are shared across rounds; separation happens at conversion (new converted folder) and merge (new dataset name).
- Recording tip: after B, wait for `RECORDING demoN` plus 1–2 s before moving (avoids the start gap seen in 72 83 99 105). Check each episode:
  ```bash
  bash scripts/workflow.sh convert inspect data/bags_clean_table/demoN --selection demonstration | grep -E "conversion_ready|valid_grid_frames|invalid_after_start"
  ```

## 5. Dataset v4 and training

```bash
cd ~/Kosenkov/vr-dagger
for n in $(seq 93 107); do
  bash scripts/workflow.sh convert convert data/bags_clean_table/demo$n \
    --root data/lerobot_clean_table_v3/demo$n --selection demonstration || echo "FAILED demo$n"
done 2>&1 | tee outputs/train/logs/convert_clean_table_v4_new.log

bash scripts/workflow.sh merge demonstration --source data/lerobot_clean_table_v3 \
  --root data/lerobot/ur3_clean_table_v4 --validation-demos 47 56 64 74 85

ACTUAL_DATASET_ROOT="$PWD/data/lerobot/ur3_clean_table_v4" \
ACTUAL_TRAIN_OUTPUT="$PWD/outputs/train/diffusion_ur3_clean_table_v4_run1" \
ACTUAL_TRAIN_STEPS=10000 \
bash scripts/workflow.sh train --save_freq=1000 --job_name=diffusion_ur3_clean_table_v4_run1 \
  2>&1 | tee outputs/train/logs/diffusion_ur3_clean_table_v4_run1.log
```
Trained from scratch (new dataset → new normalization statistics). 10,000 steps, 12 min on RTX 4090, final train loss ≈ 0.006.

Validation loss, same 5 holdout episodes:

| Step | 2000 | 4000 | 6000 | 8000 | 10000 |
|---|---|---|---|---|---|
| v4 (49 episodes) | 0.0430 | 0.0320 | 0.0152 | 0.0143 | **0.0134** |
| v3 (36 episodes) | 0.0419 | 0.0370 | **0.0149** | 0.0209 | 0.0155 |

v4 reaches a slightly lower validation loss and keeps improving to the end. Robot tests decide.

## 6. Robot evaluation (fill in)

Same start positions and number of trials for every model.

| Date | Model · checkpoint | Starts | Successes / trials | Interventions | Notes |
|---|---|---|---|---|---|
| 2026-11-28 | v3_run1 · 010000 | | | | |
| | v4_run1 · 010000 | | | | |
| | dagger_v1_run1 · 010000 | | | | |

## Next steps

1. Test v4_run1 from the same starts as v3; fill in the table.
2. DAgger round on the better model (`dagger --execute` + `record corrections start`), ~10–15 episodes.
3. Convert corrections into a new folder (e.g. `data/lerobot_dagger_v4/`), merge on top of the base dataset, train a new run.
