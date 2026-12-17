# je_open_cv

[![PyPI](https://img.shields.io/pypi/v/je_open_cv)](https://pypi.org/project/je_open_cv/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A small wrapper around OpenCV template matching: give it a screenshot (or any image) and a smaller
template image, and it tells you whether the template appears and where.

It was written as the image-recognition helper for the JE automation tools. The package is small and
no longer actively developed; the latest release on PyPI is `0.0.22`.

## Installation

```bash
pip install je_open_cv
```

Dependencies: `opencv-python` and `numpy`.

## Usage

```python
from je_open_cv import template_detection

# First match only
found, box = template_detection.find_object(
    "screenshot.png",       # image: a file path, or an RGB image / numpy array
    "button.png",           # template: a file path, or an RGB image / numpy array
    detect_threshold=0.8,   # 0 to 1, see below
)
if found:
    left, top, right, bottom = box

# Every match (hits closer together than the template's shorter side are merged)
found, boxes = template_detection.find_multi_object("screenshot.png", "icon.png", detect_threshold=0.8)
for left, top, right, bottom in boxes:
    print(left, top, right, bottom)
```

### Functions

| Function | Returns |
| --- | --- |
| `find_object(image, template, detect_threshold=1, draw_image=False)` | `(found, (left, top, right, bottom))`; with `draw_image=True`, `(found, box, image)` with the match outlined in red |
| `find_multi_object(image, template, detect_threshold=1, draw_image=False)` | `(found, [boxes])`; with `draw_image=True`, `(image, (found, [boxes]))` |

Both functions turn the image and the template into grayscale before matching. A string argument is
read from disk with `cv2.imread`; anything else is treated as an RGB image (for example a PIL
screenshot).

### About `detect_threshold`

Matching uses `cv2.TM_CCOEFF_NORMED`, so scores run from 0 to 1. The default of `1` accepts only a
pixel-perfect match; values around `0.8` to `0.9` are usually more practical for screenshots.

## License

[MIT](LICENSE)
