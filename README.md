# Rithish K

**Computer vision and robotics engineering student.** I build perception systems that run on real cameras, robots and small devices, and I measure how they behave on that hardware.

B.E. Computer Science, KIT Coimbatore · R&D intern at GOAT Robotics (Jun – Dec 2026) · Open to computer vision, applied ML and robotics internships and entry-level roles

[Portfolio](https://quantlite.github.io) · [Résumé](https://quantlite.github.io/Myself_Rithish.pdf) · [LinkedIn](https://linkedin.com/in/quantlite) · [Email](mailto:rithish21102006@gmail.com)

## What I work on

- **Robot perception:** RGB-D and stereo depth on ROS 2 Humble with Intel RealSense cameras, visual SLAM (RTAB-Map, ORB-SLAM3), point clouds
- **Computer vision and ML:** object detection (YOLO), image classification, self-supervised and audio models
- **Models on small hardware:** INT8 quantisation for microcontrollers, CPU inference, Raspberry Pi
- **Robot software and safety:** control loops, watchdogs, telemetry and the tests around them

## Featured projects

| Project | What I built | Evidence |
|---|---|---|
| [ROV Telemetry Ground Station](https://github.com/Quantlite/Underwater_Rover_Simulation) | Python desktop ground station for a simulated underwater ROV: 4-axis dynamics with thruster delay and drag, depth and heading hold, arm/disarm, E-stop, 1 s input watchdog, live depth plot, OpenStreetMap view, CSV logging | [Source](https://github.com/Quantlite/Underwater_Rover_Simulation/tree/main/coratia_rov_ground_station) · [Unit tests](https://github.com/Quantlite/Underwater_Rover_Simulation/tree/main/coratia_rov_ground_station/tests) (9 passing) · [Validation notes](https://github.com/Quantlite/Underwater_Rover_Simulation/blob/main/coratia_rov_ground_station/VALIDATION.md) |
| [RealSense D455 vs S²M² stereo](https://github.com/Quantlite/S2M2-vs-Realsense-D455) | ROS 2 node that runs the S²M² neural stereo model live on the D455's infrared pair and compares it with the camera's own depth. The model is by its original authors; the integration and evaluation are mine | [ROS 2 node](https://github.com/Quantlite/S2M2-vs-Realsense-D455/blob/main/demo/live_d455_s2m2.py) · [Preliminary timings and status](https://github.com/Quantlite/S2M2-vs-Realsense-D455#preliminary-runtime-observations) |
| [CAGE-KWS](https://github.com/Quantlite/CAGE-KWS) | Wake-word detection ("Hey Astra") for an ESP32-S3: dataset preparation, DS-CNN training, INT8 TFLite quantisation and evaluation scripts. Team project for Smart India Hackathon 2026 | [Pipeline scripts](https://github.com/Quantlite/CAGE-KWS#repository-layout) · [Demo video](https://github.com/Quantlite/CAGE-KWS/blob/main/SIH.mp4) · [Status table](https://github.com/Quantlite/CAGE-KWS#status) |
| [Microplastic detection (OptiSense v1)](https://github.com/Quantlite/microplastic_detect) | First software prototype of OptiSense: a YOLOv8 detector for suspected microplastic particles behind a FastAPI service, with a browser dashboard for image upload and live camera detection | [Backend](https://github.com/Quantlite/microplastic_detect/tree/main/BACKEND) · [Scope and limits](https://github.com/Quantlite/microplastic_detect#scope-and-honest-limits) |
| [Rice variety classification](https://github.com/Quantlite/Rice-Classification) | Weighted ensemble of three pretrained CNNs with test-time augmentation for 20 rice varieties, trained on a 6 GB laptop GPU. First place, IIT Madras PALS Turbotech | [Training pipeline](https://github.com/Quantlite/Rice-Classification/blob/main/three.py) · [Approach](https://github.com/Quantlite/Rice-Classification#approach) |
| [EchoFind](https://github.com/Quantlite/EchoFind-Impulse2026) | Self-supervised audio encoder (contrastive NT-Xent loss on mel spectrograms) for song retrieval from noisy clips, for IEEE Impulse 2026 | [Model and loss](https://github.com/Quantlite/EchoFind-Impulse2026/tree/main/src) · [Retrieval entry point](https://github.com/Quantlite/EchoFind-Impulse2026/blob/main/submission.py) |

## Experience

**R&D Intern, GOAT Robotics** · Coimbatore · Jun – Dec 2026
Perception, visual SLAM evaluation, navigation and embedded tooling for warehouse robots, mostly in C++ and Python on ROS 2. The code belongs to the company; I'm happy to walk through the work in an interview.

**OpenCV Engineer (intern), Greenbotz Platform Solutions**

## Recognition

- Winner, SCIMIT 2026 (MVIT): AI microplastic analysis
- Grand Finalist, India Innovates 2026: microplastic detection
- First place, IIT Madras PALS Turbotech: rice variety classification
- Seed grant of ₹5 lakh from NASSCOM Foundation and Cisco for a semi-autonomous underwater rover
- e-Yantra (IIT Bombay) robotics programme

## Tools

Python, C++, C · PyTorch, TensorFlow, OpenCV, Ultralytics YOLO, ONNX Runtime, OpenVINO · ROS 2 Humble, RTAB-Map, ORB-SLAM3, Intel RealSense, Gazebo · FastAPI · ESP32-S3, Raspberry Pi · Linux, Git, CMake
