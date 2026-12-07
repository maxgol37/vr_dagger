# Dataset recording locations

Verified on 2026-12-01. The recording software runs from
`/home/isr-lab-4/Kosenkov/vr-dagger`.

## Current host folders

| Recording mode | Episode folder on this PC |
| --- | --- |
| Normal demonstrations (B button or manual recording) | `/home/isr-lab-4/Kosenkov/vr-dagger/data/bags_clean_table/demoN/` |
| DAgger recordings | `/home/isr-lab-4/Kosenkov/vr-dagger/data/bags_dagger/demoN/` |

B-button recording automatically reserves the next available `demoN` number
within the corresponding folder. Manual recording uses the supplied `--name`.
Each episode contains `episode.json` and `bag/`, including `metadata.yaml` and
SQLite ROS bag files (`*.db3`).

The `data/bags/demoN` examples in the teleoperation project's `how_to_use.md`
are outdated; the current normal recorder defaults to `bags_clean_table`.
These paths refer to raw recordings, before conversion to LeRobot.

## Docker mapping and configuration

`/home/isr-lab-4/Kosenkov/vr-dagger/compose.capture.yaml` maps `./data:/data`.
Therefore the container paths are `/data/bags_clean_table` and `/data/bags_dagger`.
Recorder defaults are defined in `scripts/record_episode.py` and
`scripts/record_toggle.py`; the DAgger button service explicitly selects
`/data/bags_dagger`.

`config/recording.json` currently specifies the task description, not the output folder.

## Disk space at the time of checking

The recording folders are on `/dev/nvme1n1p2`. On 2026-12-01 it had approximately
164 GiB (176 GB) available and was 91% used. This is a snapshot; check current space with:

```bash
df -h /home/isr-lab-4/Kosenkov/vr-dagger/data
```

No recording destination has been changed or moved to another PC.
