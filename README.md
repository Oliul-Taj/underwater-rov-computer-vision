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

## Documents
- [Thesis report (PDF, 66 pages)](docs/thesis-report.pdf)
- [Thesis defence slides (PDF)](docs/thesis-defense-slides.pdf)
- [Pre-defence slides (PDF)](docs/thesis-predefense-slides.pdf)
- [Paper: Structural Design and Analysis of Low-Fidelity Underwater Robots (PDF)](docs/paper-structural-design-low-fidelity-underwater-robots.pdf)
- [Paper: Exploration and Intervention in Underwater Environments, Leveraging Computer Vision for Low-Fidelity Robotics (PDF)](docs/paper-computer-vision-low-fidelity-underwater-robotics.pdf)
- [Battery charger PCB layout (PDF)](docs/battery-charger-pcb.pdf)

## Prototype
| Workshop | Workshop | Top view |
|---|---|---|
| ![](images/prototype-workshop-1.jpg) | ![](images/prototype-workshop-2.jpg) | ![](images/prototype-top.jpg) |

| On the bench | Electronics box | Workshop |
|---|---|---|
| ![](images/prototype-bench-1.jpg) | ![](images/electronics-box.jpg) | ![](images/prototype-workshop-3.jpg) |

| Bench | Bench | Bench |
|---|---|---|
| ![](images/prototype-bench-2.jpg) | ![](images/prototype-bench-3.jpg) | ![](images/prototype-bench-4.jpg) |

## Water tests
| | | |
|---|---|---|
| ![](images/water-test-1.jpg) | ![](images/water-test-2.jpg) | ![](images/water-test-3.jpg) |

## CAD renders and frame design
| | | | |
|---|---|---|---|
| ![](images/cad/render-1.png) | ![](images/cad/render-3.png) | ![](images/cad/render-4.png) | ![](images/cad/render-6.png) |
| ![](images/cad/render-7.png) | ![](images/cad/render-8.png) | ![](images/cad/render-9.png) | ![](images/cad/render-labelled.png) |

| Frame render | Frame side | Frame angle | Simulation views |
|---|---|---|---|
| ![](images/cad/frame-render.png) | ![](images/cad/frame-side.png) | ![](images/cad/frame-angle.png) | ![](images/simulation-views.jpg) |

| Frame concept | Frame concept | Side view | Side view with stress |
|---|---|---|---|
| ![](images/cad/frame-concept-1.jpg) | ![](images/cad/frame-concept-2.jpg) | ![](images/cad/frame-side-view.jpg) | ![](images/cad/frame-side-view-stress.jpg) |

More renders: [render 2](images/cad/render-2.png), [render 5](images/cad/render-5.png), [labelled render 2](images/cad/render-labelled-2.png), [reference ROV model](images/cad/reference-rov-model.jpg), [bench photo 5](images/prototype-bench-5.jpg).

## Components and circuits
| Propellers 1-2 | Propellers 3-5 | Thruster test |
|---|---|---|
| ![](images/propellers-1-2.png) | ![](images/propellers-3-5.png) | ![](images/thruster-test.jpg) |

| Circuit connections | Circuit connections | Component selection |
|---|---|---|
| ![](images/circuit-connections.png) | ![](images/circuit-connections-2.png) | ![](images/component-selection.png) |

The ESP32-CAM firmware used for the camera is in [firmware/esp32-cam](firmware/esp32-cam). It is based on the Espressif CameraWebServer example, adapted to save photos to the SD card. Wi-Fi credentials are left blank.

## Planning and approach
| Agile method | Project calendar | Approach |
|---|---|---|
| ![](images/agile-method.png) | ![](images/project-calendar.png) | ![](images/approach-flowchart.png) |

| Buoyancy | Component selection |
|---|---|
| ![](images/buoyancy-graphs.png) | ![](images/component-selection-2.png) |

## Detection results
![Detection results](results/detection-results.png)

| F1 curve | Precision-recall curve | Recall curve |
|---|---|---|
| ![](results/f1-confidence-curve.png) | ![](results/precision-recall-curve.png) | ![](results/recall-confidence-curve.png) |

| Precision curve | F1 curve (epoch 10) | Precision-recall curve (60) |
|---|---|---|
| ![](results/precision-confidence-curve.png) | ![](results/f1-confidence-curve-epoch10.png) | ![](results/precision-recall-curve-60.png) |

| Training console | Training console | Model summary |
|---|---|---|
| ![](results/training-console-1.jpg) | ![](results/training-console-2.jpg) | ![](results/model-summary.jpg) |
