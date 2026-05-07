# Red-Light Violation + ALPR (police-camera shaped MVP)

Detects vehicles that cross a virtual stop line while a traffic light is red,
crops the violator, runs OCR on the plate, logs the result. Built to run on
a fixed police camera with low latency.

---

## Files in the working folder

| File | Purpose |
| --- | --- |
| `main.py` | The pipeline |
| `bytetrack.yaml` | ByteTrack tracker config (keep as-is) |
| `requirements.txt` | Python deps |
| `yolov8n.pt` | Auto-downloads on first run |
| `license-detector.pt` | **Optional** dedicated plate detector |
| `calibration.json` | Auto-created on first calibration |
| `violations/` | Auto-created — crops + CSV log |

## Install

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS / Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

EasyOCR's `en` + `ru` weights (~100 MB) download on first run.
With a CUDA GPU + GPU torch, set `OCR_GPU = True` at the top of `main.py`.

---

## How to run

There are **two modes**: a one-time calibration done by an operator, and the
normal headless run that happens on every reboot afterwards.

### 1. First-time calibration (one human, one time)

Pass `--calibrate` and a representative video clip from the camera:

```bash
python main.py --source path/to/sample_clip.mp4 --calibrate
```

A window opens on the first frame:

1. Press **L**, then click 2 points → the virtual stop line.
2. Press **R**, then click 2 points → a rectangle around the traffic light.
   Repeat **R** to add multiple lights.
3. **U** undoes the last action, **C** clears all ROIs.
4. Press **Space** to save and start.
5. **Q / Esc** cancels.

This writes `calibration.json` to disk. You only do this once per camera.

### 2. Normal run (no clicks)

After calibration exists, just point at the source — file or live stream:

```bash
# Test on a recorded video
python main.py --source path/to/clip.mp4

# Live RTSP from the police camera
python main.py --source "rtsp://user:pw@10.0.0.7:554/Streaming/Channels/101"

# Production (no preview window — lower CPU)
python main.py --source rtsp://... --no-display

# Same, plus save annotated MP4 for review
python main.py --source rtsp://... --no-display --save-video
```

If you ever need to re-pick the line/ROIs (camera moved, etc.), just run with
`--calibrate` again — it overwrites `calibration.json`.

---

## How the latency story works

Naive pipeline:
```
read frame -> YOLO -> track -> red? + crossed? -> EasyOCR (200–800 ms on CPU) -> next frame
```
That OCR call would block the loop and you'd drop every other frame on a
live stream.

What this script does instead:

| Concern | Mitigation |
| --- | --- |
| OCR slow on CPU | Runs in a **background thread** (`OCRWorker`) with a bounded queue. The detection loop never waits. If the queue fills, oldest jobs are dropped. |
| Live RTSP buffers stale frames | `FrameSource` runs a **grabber thread** that constantly drains the camera so we always work on the newest frame. `cv2.CAP_PROP_BUFFERSIZE = 1` and Ultralytics `stream_buffer=False` reinforce that. |
| OCR on every car | OCR fires **only after** `red AND crossed` triggers. No wasted compute on non-violators. |
| Plate may be unreadable on first crossing | While a violator is still on screen and confidence is below `OCR_MIN_CONF`, we re-queue an OCR job every `OCR_RECHECK_EVERY` frames. The plate gets clearer as the car approaches; best read wins. |
| YOLO is the bottleneck on CPU | `IMG_SIZE = 640` by default; drop to `480` for faster inference on weaker hardware. `yolov8n.pt` is the nano model, ~30 FPS on a modern laptop CPU. |
| Camera reconnects | Grabber thread auto-reconnects on RTSP drop. |

### What to expect on real hardware

- **Modern laptop CPU**: ~25–35 FPS at 720p with `yolov8n.pt`, OCR runs async.
- **Jetson Orin Nano / Xavier NX**: real-time at 1080p with `OCR_GPU = True`.
- **Plain server CPU, no GPU**: switch to `IMG_SIZE = 480` and you'll comfortably hold 1080p at camera frame rate.

---

## Things to tune at the top of `main.py`

| Variable | What it does |
| --- | --- |
| `DEFAULT_SOURCE` | Used only when `--source` isn't passed |
| `VEHICLE_MODEL_WEIGHTS` | `yolov8n.pt` (fast) vs. `yolo12l.pt` (accurate) |
| `PLATE_MODEL_WEIGHTS` | Optional plate detector. Set to `None` to disable |
| `IMG_SIZE` | YOLO inference size — drop to 480 for more FPS |
| `CONF_VEHICLE` / `IOU_VEHICLE` | Vehicle thresholds |
| `OCR_LANGS` | `['en','ru']` covers Armenian Latin + EU + Russian Cyrillic |
| `OCR_MIN_CONF` | Below this, result is flagged `LOW` (still saved) |
| `OCR_RECHECK_EVERY` | Re-OCR low-conf violators every N frames |
| `OCR_QUEUE_MAX` | Max backlog for the OCR worker |
| `TRAFFIC_LIGHT_REFRESH` | HSV light check every N frames |
| HSV `*_LO` / `*_HI` | Color bands per channel — tune if your light looks unusual |

The line and ROI coordinates **don't** live here anymore — they're in
`calibration.json` so the deployed system can boot headless.

---

## Outputs

- `violations/car_id<TID>_<TS>.jpg` — full vehicle crop per violator
- `violations/plate_id<TID>_<TS>.jpg` — plate crop (only if plate detector was used)
- `violations/violations.csv` — `timestamp, track_id, plate_text, ocr_conf, flag, car_image, plate_image`
- `output_violations.mp4` — annotated video (only if `--save-video` is passed)

The CSV gets one row per *update*, so you can see OCR confidence improve
across re-tries on the same car.

---

## Notes on Armenian / Russian / EU plates

- Armenian plates are Latin + digits, so the `en` OCR model handles them.
- Russian plates use Cyrillic chars that *look* Latin (А, В, Е, К, М, Н, О,
  Р, С, Т, У, Х). With both `en` and `ru` loaded, EasyOCR returns whichever
  scores higher. We keep the raw text — no transliteration.
- No strict format regex is enforced; sanity check is just "5–10 alphanum,
  has at least one letter and one digit". This is intentional — Armenian
  formats vary (`99 LL 999`, `AM 12345`, special series, etc.) and over-
  strict regexes were dropping legitimate reads in the original `util.py`.
- For badly tilted / glared plates the OCR confidence will be `LOW`; the
  cropped image is still saved to disk so an officer can review manually.

---

## Where to get a sample video for testing

If you don't have a clip yet, anything filmed from a fixed angle showing an
intersection with a visible traffic light works. Some quick options:

- Search YouTube for "intersection traffic camera 1080p" and use `yt-dlp` to
  download a short segment.
- Roxy Image / Pexels / Pixabay have free stock intersection footage.
- Any short phone clip filmed from a high vantage point at a real intersection.

Drop the file next to `main.py` and run:

```bash
python main.py --source my_clip.mp4 --calibrate
```
