# Rithish K

I train computer vision models and get them running on real hardware: cameras, robots and small boards. I also write down where they fail.

Third-year Computer Science student at KIT Coimbatore. Looking for computer vision and ML roles.

[Portfolio](https://quantlite.github.io) · [Résumé](https://quantlite.github.io/Rithish_K.pdf) · [LinkedIn](https://linkedin.com/in/quantlite) · [Email](mailto:rithish21102006@gmail.com)

## Building now

**[OptiSense](https://www.quantlite.in)** is a portable device that screens water samples for suspected microplastics. It stains the sample with Nile Red, photographs the filter under blue light, and counts particles with a YOLO model on a Raspberry Pi. It is a working prototype, still being calibrated. The [first software version](https://github.com/Quantlite/microplastic_detect) is public.

## Projects

| Project | What it does | Result |
|---|---|---|
| [Helmet detection](https://github.com/Quantlite/Helmet_detection) | Spots people entering a site without a helmet and alerts once per person | 0.94 mAP50 on test, 0.85 on construction-site images. 13 FPS on 4 CPU threads. [Report, including failures](https://github.com/Quantlite/Helmet_detection/blob/main/REPORT.md) |
| [CAGE-KWS](https://github.com/Quantlite/CAGE-KWS) | Wake-word model for the ESP32-S3 (team project, Smart India Hackathon 2026) | 98.33% validation accuracy at about 37 KB. On-device testing is pending |
| [Rice classification](https://github.com/Quantlite/Rice-Classification) | Tells 20 rice varieties apart with three small CNNs, trained on a 6 GB laptop GPU | First place, IIT Madras PALS Turbotech |
| [D455 vs S²M² stereo depth](https://github.com/Quantlite/S2M2-vs-Realsense-D455) | ROS 2 node that compares a neural stereo model with the RealSense camera's own depth. The model is by its original authors; the integration is mine | In progress |
| [ROV ground station](https://github.com/Quantlite/Underwater_Rover_Simulation) | Desktop control and telemetry for a simulated underwater vehicle | 9 unit tests, [validation notes](https://github.com/Quantlite/Underwater_Rover_Simulation/blob/main/coratia_rov_ground_station/VALIDATION.md) |

## Experience

**R&D Intern, GOAT Robotics** (Jun – Dec 2026). Visual SLAM and computer vision for warehouse robots, in C++ and Python on ROS 2. The code is the company's.

## Awards

- Winner, SCIMIT 2026, and Grand Finalist, India Innovates 2026, both for microplastic detection
- Runner-up, 36-hour national hackathon (₹25,000 prize)
- ₹5 lakh seed grant from NASSCOM Foundation and Cisco, as part of a seven-person underwater rover team

## Tools

Python, C++ · PyTorch, TensorFlow, OpenCV, YOLO · ONNX, TensorRT, TFLite · ROS 2, RealSense, RTAB-Map, ORB-SLAM3 · FastAPI · Raspberry Pi, ESP32 · Linux, Git
