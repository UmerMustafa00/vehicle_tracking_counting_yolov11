# Lane-by-lane vehicle counting with YOLO11

Detect, track and count vehicles in road video, with a separate count for each lane. Built with [Ultralytics YOLO11](https://docs.ultralytics.com/models/yolo11/), the SORT tracker and OpenCV.

![Road video with detected vehicles outlined and a running count for lanes A, B and C](Yolo%20v11%20.png)

## How it works

1. YOLO11 (`yolo11n.pt`, included) detects objects in each frame.
2. Cars, trucks and buses are passed to the SORT tracker, which gives each vehicle an ID.
3. When a tracked vehicle reaches the counting line of lane A, B or C, its ID is added to that lane once.
4. The boxes, lane zones and counts are drawn on the video.

## Install

```bash
git clone https://github.com/UmerMustafa00/vehicle_tracking_counting_yolov11.git
cd vehicle_tracking_counting_yolov11
pip install -r requirements.txt
```

Create `classes.txt`, the list of class names that the script reads:

```bash
python -c "from ultralytics import YOLO; open('classes.txt', 'w').write('\n'.join(YOLO('yolo11n.pt').names.values()))"
```

## Run it on your video

1. In `counting_vehicle_lane.py`, set `video_path` to your video and change the model path to `yolo11n.pt`.
2. Set the lane zones for your camera. Set `video_path` in `Create Zones.py`, run it, click the corners of a lane, and press Esc to print the points.
3. Copy the points into `road_zoneA`, `road_zoneB` and `road_zoneC`. The first two points of each zone form its counting line.
4. Start counting:

```bash
python counting_vehicle_lane.py
```

## Files

| File | Purpose |
| --- | --- |
| `counting_vehicle_lane.py` | Detection, tracking and lane counting |
| `Create Zones.py` | Click on a frame to get lane coordinates |
| `sort.py` | SORT tracker by Alex Bewley |
| `yolo11n.pt` | YOLO11 nano weights |

## Limits

- The included lane zones fit one camera view, so other videos need new zones.
- Frames are resized to 1920 × 1080 before processing.
- The script opens a video window, so it needs a computer with a display.

## Credits

`sort.py` is [SORT](https://github.com/abewley/sort) by Alex Bewley, under the GNU General Public License v3. YOLO11 is by [Ultralytics](https://github.com/ultralytics/ultralytics).
