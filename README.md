# Intel RealSense D435i RGB-D Perception (Ubuntu 24.04)

## Overview
This project demonstrates real-time RGB-D perception using the Intel RealSense D435i camera.

It performs:
- RGB and Depth stream capture
- Depth-to-color alignment
- Real-time spatial distance extraction at image center

## System Environment
- Ubuntu 24.04
- Python 3.12
- Intel RealSense SDK

## Installation

Create virtual environment:

python3 -m venv rsenv
source rsenv/bin/activate

Install dependencies:

pip install -r requirements.txt

## Run

python depth_test.py

Press ESC to exit.

## Future Work
- Depth heatmap visualization
- Person detection with depth fusion
- Safety boundary detection
- Integration with crowd analytics systems

## Author
Alna Antony
