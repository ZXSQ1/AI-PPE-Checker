# AI-PPE-Checker — Inspection Results Archive

Cloud repository storing PPE (goggles and gloves) inspection photos, detected face/hand crops, and inference results uploaded by the `ppe-checker` pipeline.

## Repository Structure

By default, uploads are written under `ppe-results/` (configurable via `GITHUB_REMOTE_DIR`):

```text
ppe-results/
├── images/
│   └── camera-YYYYMMDD_HHMMSS-<id>.jpg
├── crops/
│   ├── YYYYMMDD_HHMMSS_<stem>_<id>_face_0.jpeg
│   ├── YYYYMMDD_HHMMSS_<stem>_<id>_hand_0.jpeg
│   └── YYYYMMDD_HHMMSS_<stem>_<id>_hand_1.jpeg
└── results/
    └── YYYYMMDD_HHMMSS_<stem>_<id>.json
```

## Result JSON Schema

Each file in `ppe-results/results/` contains the full inspection record and references the uploaded main photo and face/hand crops:

```json
{
  "id": "20261226_160100_camera-20261226_160100-abc123_def456",
  "timestamp": "2026-12-26T16:01:00+02:00",
  "image_filename": "camera-20261226_160100-abc123.jpg",
  "faces_detected": 1,
  "hands_detected": 2,
  "face_results": [1],
  "hand_results": [1, 1],
  "faces": [
    {
      "index": 0,
      "wearing": true,
      "label": "wearing",
      "image_filename": "20261226_160100_camera-20261226_160100-abc123_def456_face_0.jpeg",
      "image_rel_path": "crops/20261226_160100_camera-20261226_160100-abc123_def456_face_0.jpeg",
      "github_remote_image": "ppe-results/crops/20261226_160100_camera-20261226_160100-abc123_def456_face_0.jpeg",
      "github_image_url": "https://github.com/owner/repo/blob/main/ppe-results/crops/..."
    }
  ],
  "hands": [
    {
      "index": 0,
      "wearing": true,
      "label": "wearing",
      "image_filename": "20261226_160100_camera-20261226_160100-abc123_def456_hand_0.jpeg",
      "image_rel_path": "crops/20261226_160100_camera-20261226_160100-abc123_def456_hand_0.jpeg",
      "github_remote_image": "ppe-results/crops/20261226_160100_camera-20261226_160100-abc123_def456_hand_0.jpeg",
      "github_image_url": "https://github.com/owner/repo/blob/main/ppe-results/crops/..."
    }
  ],
  "goggles_wearing": true,
  "gloves_wearing": true,
  "valid_capture": true,
  "compliant": true,
  "status": "COMPLIANT",
  "inference_ms": 88.5,
  "github_remote_image": "ppe-results/images/camera-20261226_160100-abc123.jpg",
  "github_image_url": "https://github.com/owner/repo/blob/main/ppe-results/images/...",
  "github_remote_result": "ppe-results/results/20261226_160100_camera-20261226_160100-abc123_def456.json"
}
```

### Status Values

- `COMPLIANT` — At least 1 face and 2 hands detected, with goggles and gloves worn (`1` for all detections).
- `NON_COMPLIANT` — Sufficient face/hand detections, but goggles or gloves missing (`0` for at least one detection).
- `RETAKE_REQUIRED` — Fewer than 1 face or fewer than 2 hands detected (`valid_capture: false`).

## Uploading from the Raspberry Pi / Device

Set these environment variables before running `scripts/detect.py` or `scripts/dashboard.py`:

```bash
export GITHUB_REPO="owner/repo"
export GITHUB_TOKEN="your_github_token"
# Optional:
export GITHUB_BRANCH="main"
export GITHUB_REMOTE_DIR="ppe-results"
export DASHBOARD_HOST="0.0.0.0"
export DASHBOARD_PORT="8080"
```

Once started on the Raspberry Pi, open the printed network URL (such as `http://<pi-ip>:8080/` or `http://<hostname>.local:8080/`) from your computer's browser on the same network.
