# filterEye

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A small OpenCV experiment that runs background subtraction (MOG2, GMG, KNN), Gaussian blur and Canny edge detection on every frame of a video and shows each result in its own window next to the original frame.

> **Status:** early learning experiment. The background-subtraction masks are not useful yet; see [Known limitations](#known-limitations).

## What it does

- **`preprocessing.py`** defines the `Filter_eye` class: one method per filter. Each method returns its result and also stores it in the instance's `processed_images` dictionary.

  | Method | OpenCV call | Result |
  | --- | --- | --- |
  | `background_subtraction_MOG2(image)` | `cv2.createBackgroundSubtractorMOG2()` | foreground mask |
  | `background_subtraction_GMG(image)` | `cv2.bgsegm.createBackgroundSubtractorGMG()` | foreground mask |
  | `background_subtraction_KNN(image)` | `cv2.createBackgroundSubtractorKNN()` | foreground mask |
  | `blur_image(image, kernel_size=(5, 5))` | `cv2.GaussianBlur` | blurred image |
  | `edge_detection(image, threshold1=100, threshold2=200)` | `cv2.Canny` | edge map |

- **`main.py`** opens a video with `cv2.VideoCapture`, reads it frame by frame, applies all five filters to each frame and shows the original plus the five results in six windows (Original, MOG2, GMG, KNN, Blur, Edge), each resized to 300x300 by `display_image_grid`. Every frame waits for a key press (`cv2.waitKey(0)`) before the next one is shown.

## Requirements

- Python 3
- OpenCV with the contrib modules (`opencv-contrib-python`). GMG comes from `cv2.bgsegm`, which only ships in the contrib build. Use the regular build, not the `-headless` one, because `main.py` opens windows.
- NumPy (installed together with OpenCV)

```bash
pip install opencv-contrib-python
```

The filters in `preprocessing.py` were last run with Python 3.13, opencv-contrib-python 5.0.0 and NumPy 2.5.4 on Windows.

## Usage

`main.py` reads its video from a path that is hard-coded at the top of `main()`. Replace the argument of `cv2.VideoCapture(...)` with the path to your own video, then run the script from the repository root:

```bash
python main.py
```

Six windows open. Press a key (with one of the windows focused) to move on to the next frame.

The filters can also be used on their own:

```python
import cv2
import preprocessing

eye = preprocessing.Filter_eye()
frame = cv2.imread("frame.png")
blurred = eye.blur_image(frame, kernel_size=(9, 9))
edges = eye.edge_detection(frame, threshold1=50, threshold2=150)
```

## Project structure

```text
.
├── main.py            # video loop and window display
├── preprocessing.py   # Filter_eye: background subtraction, blur, edge detection
├── LICENSE
├── README.md
├── .gitattributes
└── .gitignore
```

## Known limitations

This is an early experiment, not a finished tool.

- The video path in `main.py` points to a location on the author's machine (`/mnt/c/workspaces/tenisProject/...`). Unless a file exists there, `python main.py` stops with an OpenCV error until you change it.
- The return flag of `cap.read()` is not checked, so the script also stops with an OpenCV error when the video ends. The loop has no exit condition; the code for quitting, pausing and stepping through frames and for releasing the capture is commented out.
- Each `background_subtraction_*` call creates a new subtractor, so no background model is kept between frames. The MOG2, GMG and KNN windows therefore do not show a useful foreground mask (in a check with a synthetic clip, MOG2 and KNN marked every pixel as foreground and GMG none), even when one `Filter_eye` instance is reused.
- The video path and the window size are hard-coded in `main.py`, which always runs the filters with their default parameters; there is no command-line interface.
- There are no tests, no CI and no dependency manifest.
- `filterCombine`, an idea for chaining filters, exists only as a commented-out sketch in `preprocessing.py`.

## License

[MIT](LICENSE) © 2023 Uğur Özdemir
