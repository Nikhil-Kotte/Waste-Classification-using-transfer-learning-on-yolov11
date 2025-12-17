## Waste Classification YOLOv11

Transfer learning–based waste classifier trained on 649 labeled images covering organic, recyclable, biomedical, and miscellaneous waste. The included Python script lets you run inference on images, folders, videos, or a USB camera.

### Repository layout
- `my_model/` — model weights, training config, results, and inference script.
  - `yolo_detect.py` — run detection on images, folders, videos, or webcams.
  - `my_model.pt` — packaged YOLOv11 weights.
  - `train/weights/best.pt` and `train/weights/last.pt` — training checkpoints.
  - `train/args.yaml` — training configuration.
  - `train/results.csv` — training metrics per epoch.

### How to run inference
Requires Python 3 with `ultralytics`, `opencv-python`, and `numpy` installed.

```bash
python my_model/yolo_detect.py --model my_model/my_model.pt --source path/to/image_or_video --thresh 0.5
```

Notes:
- `--source` accepts a single image, a folder of images, a video file, or `usb0` (for webcam index 0).
- Use `--resolution 640x480` to resize display/output; required when using `--record` to save a demo video.
- Press `q` to quit, `s` to pause, `p` to save the current frame.

### Training summary
- Model: YOLOv11s, transfer learning with pretrained weights.
- Dataset: 649 images across four waste categories.
- Epochs: 40; key metrics logged in `my_model/train/results.csv`.

### Weights
Weights are included (<100 MB each) for convenience:
- `my_model/my_model.pt`
- `my_model/train/weights/best.pt`
- `my_model/train/weights/last.pt`

If you prefer to keep weights out of version control, move them elsewhere and add the corresponding paths to `.gitignore`.