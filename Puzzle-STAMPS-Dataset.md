# Puzzle-STAMPS Dataset

Puzzle-STAMPS is a multimodal dataset recorded with the STAMPS platform. Teams solve a series of physical puzzles on a puzzle box, and the dataset includes motion, physiological, audio, and video data.

- Dataset website: [puzzle-stamps.is.mpg.de](https://puzzle-stamps.is.mpg.de/)
- The Puzzle-STAMPS paper has not been published yet. Citation details will be added once it is.

## Code in this repository

The code is in [`puzzle_stamps/`](https://github.com/arnaudat/stamps/tree/main/puzzle_stamps). Its [README](https://github.com/arnaudat/stamps/blob/main/puzzle_stamps/README.md) gives the commands and requirements.

| Folder | Script | Purpose |
|---|---|---|
| `experiment/` | `puzzle_box_timer.py` | Timer and hint display shown in the room during each session (Raspberry Pi, MQTT) |
| `processing/` | `remove_timestamps.py` | Covers the date and time overlays of the camera videos and renumbers the sessions as released (1 to 36) |
| `processing/` | `align_videos.py` | Synchronizes the five cameras of each team with the lapel microphones |
| `processing/` | `transcribe_audio.py` | Transcribes the lapel microphones to SRT files (Silero VAD and NVIDIA Canary-Qwen-2.5B) |
| `figures/` | `figure_dataset_overview.py` | Overview figure of the paper: demographics, time per puzzle segment, leadership scores |

The processing scripts run in their own Python environment ([`puzzle_stamps/processing/requirements.txt`](https://github.com/arnaudat/stamps/blob/main/puzzle_stamps/processing/requirements.txt)), separate from the main post-processing package.
