# ClutterTrack

ClutterTrack is a local command-line tool for tracking what appears in a room over time. It uses YOLO11 object detection on room photos, stores scan history in SQLite, and turns frequency and recency patterns into practical decluttering suggestions.

## What It Does

- Scans room photos with YOLO11n object detection.
- Records each scan as a timestamped session.
- Stores detected object labels, confidence, and normalized positions in SQLite.
- Summarizes how often each object appears and when it was last seen.
- Suggests items to keep, donate/remove, or manually review.

## Requirements

- Python 3.12 or newer
- A local Python virtual environment
- Internet access the first time YOLO11 downloads `yolo11n.pt`

## Install

Install [uv](https://docs.astral.sh/uv/getting-started/installation/) first.

```bash
uv sync --locked --extra test
source .venv/bin/activate
```

## Usage

Run commands from the repository root.

### Scan a Room

```bash
python main.py scan path/to/photo.jpg --room office
```

This detects objects in the image and records a scan in the default database at `~/.clutter_track.db`.

Optional flags:

```bash
python main.py scan path/to/photo.jpg --room office --conf 0.35
python main.py scan path/to/photo.jpg --room office --db ./clutter.db
```

### Analyze a Room

```bash
python main.py analyze --room office
```

The analysis prints an object frequency table and recommendation groups:

- `Keep`: objects seen frequently or recently.
- `Donate / Remove`: objects seen rarely and not seen recently.
- `Review`: objects with mixed signals.

### View Scan History

```bash
python main.py history
python main.py history --room office --limit 10
```

### Reset Tracking Data

```bash
python main.py reset
python main.py reset --room office
```

`reset` asks for confirmation before deleting tracking data.

## Data Model

ClutterTrack creates two SQLite tables:

- `sessions`: one row per scan, including room, image path, timestamp, and object count.
- `detections`: one row per detected object, including label, confidence, normalized center point, and normalized bounding box.

The default database path is `~/.clutter_track.db`. Pass `--db` to any command to use a project-local or test database.

## Project Layout

- `main.py`: Click CLI commands for scanning, analysis, history, and reset.
- `detector.py`: YOLO11 object detection wrapper.
- `tracker.py`: SQLite persistence and aggregate queries.
- `analyzer.py`: frequency, recency, and recommendation logic.
- `uv.lock`: resolved Python dependencies used by CI and Dependabot.

## Development Notes

The first scan may take longer because `ultralytics` downloads the YOLO11n model. The model file is ignored by git so local downloads do not get committed.

Generated files such as `__pycache__/`, `.DS_Store`, local databases, virtual environments, and downloaded model weights are intentionally ignored.

## Maintenance

Requires Python 3.12+. Install `uv sync --locked --extra test`. Run `uv run --locked --extra test pytest`. To use pip, first export the same graph with `uv export --locked --extra test --no-emit-project -o requirements.txt`, then run `pip install --require-hashes -r requirements.txt` and `pip install --no-deps -e .`. The `scan --model yolo11n.pt` default uses YOLO11 nano; choose another trusted weights file with `--model`. Existing `--room` and photo paths are retained. `cluttertrack report --room office --output office.html` exports scan counts and presence trends. Empty detections now count as scans.


## Dependency audit scope

CI reports CVE-2026-137940 as a warning while Pillow 13.1.0 is awaiting release.
The finding requires ImageMath integer division or modulo on signed mode-I pixels.
The detector and report code do not call ImageMath. Other audit findings still fail
CI. Remove this exception when the patched Pillow release is available or before
adding ImageMath expressions. [Upstream advisory](https://github.com/python-pillow/Pillow/security/advisories/GHSA-rr9w-vmjp-9cg9)
