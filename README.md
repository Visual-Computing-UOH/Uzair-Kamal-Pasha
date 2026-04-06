# YOLOv4 Single-Image Object Detection

This project runs YOLOv4 object detection on a single image using OpenCV's DNN module. It prompts you to pick an image via a file dialog, draws bounding boxes and labels, displays the result, and saves an output image to disk.

## What's Included
- `objectdet.py` – main script
- `yolov4.cfg` – YOLOv4 config
- `yolov4.weights` – YOLOv4 weights (large file)
- `coco.names` – class labels (COCO dataset)
- sample images: `object.jpg`, `object1.jpg`, `object2.jpg`, `object3.jpg`, `object5.jpg`

## Requirements
- Python 3.8+
- Packages:
  - `opencv-python`
  - `numpy`
  - `matplotlib`

`tkinter` is used for the file picker and usually ships with Python on Windows.

## Setup
1. Keep `objectdet.py`, `yolov4.cfg`, `yolov4.weights`, and `coco.names` in the same folder.
2. Install dependencies:

```bash
pip install opencv-python numpy matplotlib
```

## Run
```bash
python objectdet.py
```

Pick an image when the dialog appears. The script will:
- display the detection results in a window
- save the annotated image as `output_image.jpg`

## Tuning (Optional)
In `objectdet.py`, you can adjust:
- `INPUT_SIZE` (default `608`) for accuracy vs. speed
- `CONF_THRESH` (default `0.25`) for detection confidence
- `NMS_THRESH` (default `0.50`) for non-max suppression

## Output
The final annotated image is written to:
- `output_image.jpg`

## Notes
- Running YOLOv4 at 608x608 can be slow on CPU. If you want faster results, reduce `INPUT_SIZE` to `416`.
- If no image is selected, the script exits cleanly.

