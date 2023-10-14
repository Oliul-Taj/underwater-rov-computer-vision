# Underwater ROV with Computer Vision

My undergraduate thesis at RUET (ETE 4200): "Implementation of Computer Vision within a Low-Fidelity Underwater Robot: Analysis, Challenges, and Design Implications". Underwater robots are useful for inspection and surveillance but usually expensive. We built a small ROV from PVC pipe, 3D-printed parts and off-the-shelf electronics, added a camera with object detection, and looked at what works and what breaks when you put computer vision on a cheap platform.

Built in 2023, thesis defended in October 2023.

![ROV parts](images/rov-parts.jpg)

## Design
- Frame from PVC pipe with sealed tubes for buoyancy and electronics
- Brushless thrusters with ESCs, 3D-printed propeller guards and clamps
- ESP32-CAM for video, YOLOv8 object detection running on the topside computer
- Buoyancy worked out in CAD and tested in a tank before outdoor runs

| Prototype | CAD |
|---|---|
| ![](images/rov-prototype.jpg) | ![](images/cad-side.jpg) |

![ROV render](images/rov-cad.png)

## What we found
Keeping the build cheap limits processing power, water sealing and camera quality, so the detection model has to be small and the vision pipeline runs off the robot. The thesis covers these trade-offs and design suggestions for similar low-fidelity robots.

Datasets used for training came from Roboflow Universe and are not included here.
