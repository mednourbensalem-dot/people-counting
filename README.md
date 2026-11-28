# People Counting

A real-time people counter built with OpenCV. It detects people with
MobileNet-SSD, follows them with a centroid tracker, and updates IN / OUT
counters when they cross a virtual line.

People crossing the center line from left to right count as **IN**; crossing
from right to left counts as **OUT**. Use `--invert` to swap the directions.

## System architecture

```mermaid
flowchart LR
    source["Camera / Webcam / Video"]
    frames["Frame extraction<br/>Read and resize each frame"]
    model{"MobileNet-SSD<br/>model available?"}
    ssd["MobileNet-SSD<br/>Primary person detector"]
    hog["HOG fallback<br/>OpenCV built-in people detector"]
    detections["Person detections<br/>Bounding boxes and centroids"]
    tracker["Centroid tracker<br/>Matches centroids across frames<br/>and maintains object IDs"]
    crossing["Line-crossing logic<br/>Checks each tracked ID against<br/>the virtual center line"]
    counters["IN / OUT counter display<br/>Seven-segment-style totals"]

    source --> frames --> model
    model -->|Yes| ssd
    model -.->|No: model unavailable| hog
    ssd --> detections
    hog --> detections
    detections --> tracker --> crossing
    crossing -->|Left to right: IN +1| counters
    crossing -->|Right to left: OUT +1| counters

    classDef primary fill:#e8f3ff,stroke:#2463a6,color:#12304a
    classDef fallback fill:#fff1df,stroke:#bd6b16,color:#4a2d0b
    classDef tracking fill:#e8f5e9,stroke:#368047,color:#193c22
    class ssd primary
    class hog fallback
    class tracker,crossing tracking
```

## Project structure

```text
people-counting/
├── people_counting.py
├── download_models.py
├── models/
│   ├── deploy.prototxt
│   └── mobilenet_iter_73000.caffemodel
├── assets/
│   └── screenshots/
│       ├── working-frame-placeholder.svg
│       └── line-crossing-placeholder.svg
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

## Setup

Create and activate a virtual environment, then install the project
dependencies:

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS / Linux:
source .venv/bin/activate
pip install -r requirements.txt
```

The MobileNet-SSD model files are included in `models/`. If they are missing,
download them with:

```bash
python download_models.py
```

If the model cannot be loaded, the application falls back to OpenCV's HOG
people detector.

## Run it

Start the application with the computer's default webcam:

```bash
python people_counting.py --source 0
```

Here, source `0` selects the default webcam. Press `q` to quit or `r` to reset
the counters.

### Alternative: Android IP Webcam

1. Install **IP Webcam** on your Android phone and connect the phone and
   computer to the same Wi-Fi network.
2. Open the app and tap **Start server**. The app displays the phone's IP
   address and port on its server screen (for example,
   `192.168.1.20:8080`).
3. Use that address with the `/video` stream endpoint, replacing `0` in the
   webcam command with the full URL:

   ```bash
   python people_counting.py --source http://192.168.1.20:8080/video
   ```

### Other supported options

The `--source` argument also accepts a video file path. The script supports
`--invert` to swap the IN / OUT directions and `--conf` to change the
MobileNet-SSD detection confidence threshold:

```bash
python people_counting.py --source video.mp4
python people_counting.py --source 0 --invert
python people_counting.py --source 0 --conf 0.6
```

## Screenshots

No real application screenshots or demonstration video were present in the
project, so the images below are placeholders—not application output. Replace
them with genuine captures made while the application is running. Use your own
webcam or a consenting participant, and make sure no strangers' faces are
visible.

![Placeholder for a running frame showing detections, object IDs, the counting line, and both counters](assets/screenshots/working-frame-placeholder.svg)

*Running view: replace this placeholder with a real frame showing bounding
boxes, object IDs, the counting line, and the IN / OUT counters.*

![Placeholder for a frame captured while a person crosses the counting line](assets/screenshots/line-crossing-placeholder.svg)

*Crossing view: replace this placeholder with a real frame captured as a
person crosses the line and the corresponding counter updates.*

### Capture the real screenshots

1. Run the application with `--source 0` or your IP Webcam URL.
2. Arrange the scene so the full application window, including the video,
   counting line, and counters, is visible. Capture one frame with a person
   detected and another while a consenting participant crosses the line.
3. On Windows, use **Win + Shift + S** to capture the application window. Save
   the images as `assets/screenshots/working-frame.png` and
   `assets/screenshots/line-crossing.png`.
4. Replace the two placeholder image paths above with those `.png` paths.
   Keep the captures close to the application's native 640 × 732 display size
   to keep the repository and README lightweight.

A GIF is optional; no source video was available to create a genuine
demonstration.

## Troubleshooting

| Problem | Fix |
|---|---|
| `Cannot open source` | Check the IP, confirm the phone and computer are on the same Wi-Fi, and make sure the URL ends with `/video`. |
| Falls back to HOG | Check that the model files exist in `models/`; run `python download_models.py` if they are missing. |
| Lag or delay | Lower the resolution in the IP Webcam settings. |
| Double counts | Raise `--conf` or increase `max_disappeared` in `CentroidTracker`. |

## License

MIT


## Demo

![People counting demo](assets/screenshots/demo.gif)

![Working frame](assets/screenshots/working-frame.png)
![Line crossing](assets/screenshots/line-crossing.png)