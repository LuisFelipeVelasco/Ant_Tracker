# Ant Detection and Fungus Analysis Using Machine Learning

This project uses computer vision and clustering to detect ants in images and track one ant through a video. It can also estimate when the tracked ant passes over a fungus region.

https://github.com/user-attachments/assets/190f7413-f283-4a63-b8aa-6a04f90cb52c

## Features

- Detect and separate ants in a still image.
- Measure the percentage of each ant that overlaps with a fungus region.
- Track a selected ant across a video.
- Plot the ant's trajectory and show when it is over fungus.
- Implement K-Means and DBSCAN from scratch in the image notebook.

## How It Works

The image notebook filters reddish-brown pixels, groups the pixels with K-Means or DBSCAN, and compares each ant cluster with a detected fungus mask.

The video tracker filters ant-colored pixels in the first frame, lets the user select an ant, and uses a moving region of interest to continue tracking it in later frames. If fungus detection is enabled, the tracker extracts a background image and checks whether the ant's position is inside the fungus region.

## Project Structure

```text
Media/
  ants.png
  fungus.png
  ant_video.mp4
Vision_Processing/
  Ant_Fungus_Interaction_Analysis.ipynb
  Ant_Tracker.py
```

Media/ant_video.mp4 is not included in the repository. Add your own video with that name, or download the test video linked below.

## Setup

Python 3.9 or newer is recommended.

```bash
git clone https://github.com/LuisFelipeVelasco/Ant-Detection-and-Fungus-Analysis-Using-Machine-Learning.git
cd Ant-Detection-and-Fungus-Analysis-Using-Machine-Learning

python -m venv venv
```

Activate the environment on Windows:

```powershell
venv\Scripts\activate
```

Or on macOS/Linux:

```bash
source venv/bin/activate
```

Install the dependencies:

```bash
pip install opencv-python scikit-learn numpy matplotlib
```

## Run the Video Tracker

Place a video at `Media/ant_video.mp4`, then run:

```bash
cd Vision_Processing
python Ant_Tracker.py
```

The first frame will show boxes around detected ants. Enter the label of the ant you want to follow, and choose whether to detect fungus interaction. Press `d` in the video window to stop tracking and display the trajectory plot.

The test video is available from [Google Drive](https://drive.google.com/file/d/13vYUA2h4e6-osCQqmZZM_C5nuIGg-Pg6/view?usp=sharing).

## Run the Image Notebook

Open Ant_Fungus_Interaction_Analysis.ipynb in Google Colab. The notebook downloads the test images automatically.

The notebook is designed for Colab because it uses `google.colab.patches.cv2_imshow` and shell-based downloads. For local Jupyter use, replace that display function and download commands with local image paths and a Matplotlib display.

## Limitations

- Detection depends on color thresholds and may be affected by lighting or background colors.
- A fast-moving or heavily occluded ant may be lost.
- The tracker works best when one ant is clearly separated from nearby ants.
