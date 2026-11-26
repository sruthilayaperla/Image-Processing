# Image Processing, Computer Vision & Visualization

A Python learning and project repository containing image visualization, interactive plotting, OpenCV image-processing exercises, and YOLO-related object-detection practice.

## Repository Map

| Area | Location | Purpose |
|---|---|---|
| Matplotlib | [Matplotlib/](Matplotlib/) | Plotting and visualization practice |
| OpenCV | [Open Cv/](Open%20Cv/) | Image-processing scripts and experiments |
| Plotly | [Plotly/](Plotly/) | Interactive visualization notebook |
| YOLO | [YOLO/](YOLO/) | Object-detection exercises |

## Technologies

Python, NumPy, Matplotlib, Plotly, OpenCV, Ultralytics/YOLO, and Jupyter Notebook.

## Setup

Use Python 3. Install the dependencies listed in [requirements.txt](requirements.txt):

```bash
git clone https://github.com/sruthilayaperla/Image-Processing.git
cd Image-Processing

python -m venv .venv

# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate

python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Running Examples

Run an OpenCV exercise:

```bash
python "Open Cv/open_cv.py"
```

Open the Plotly notebook with Jupyter:

```bash
jupyter notebook "Plotly/plotly.ipynb"
```

A YOLO exercise can be started with:

```bash
python YOLO/y01.py
```

The scripts are individual exercises, not a single packaged application. Inspect the selected script before running it: some exercises may require an input image/video, webcam access, trained model weights, or additional configuration. Model files and media assets may need to be supplied separately.

## Suggested Review Checklist

- Confirm the input file or webcam source exists.
- Check the expected image/video path and model-weight path.
- Review package versions when an API changes.
- Save example outputs and document the input used.
- Record limitations; do not report detection accuracy unless it has been measured on a defined test set.

## Learning Path

Python and NumPy → visualization → image processing → OpenCV → object detection with YOLO.

## Author

**Sruthi Laya Perla**
