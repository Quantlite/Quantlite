<div align="center">

# Rithish K

### AI/ML engineer who ships models onto real robots and edge hardware

**Computer Vision · Edge AI · ROS 2 · SLAM · Embedded**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Quantlite-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/quantlite)
[![Email](https://img.shields.io/badge/Email-rithish21102006%40gmail.com-18181B?style=flat-square&logo=gmail&logoColor=white)](mailto:rithish21102006@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-quantlite.github.io-18181B?style=flat-square&logo=githubpages&logoColor=white)](https://quantlite.github.io)
![Location](https://img.shields.io/badge/Coimbatore%2C%20India-18181B?style=flat-square&logo=googlemaps&logoColor=white)

</div>

<br/>

Hi, I'm Rithish. Most ML models never leave a notebook. **I build the ones that do.**

I'm an AI/ML engineering student who takes models out of Jupyter and puts them on **real robots, cameras and microcontrollers**. Over six months at GOAT Robotics I shipped a person-detection safety system for warehouse robots, a millimetre-accurate pallet registration pipeline for an autonomous forklift, a visual-SLAM benchmarking harness, a ROS 2 grid navigator, and the firmware for a robot charging dock. Outside work I've quantised a wake-word model down to **37 KB** for an ESP32, built an AI microplastics detector that's now becoming a startup, and won funding to build an underwater rover.

I think in **latency, memory and failure modes**, not just accuracy. If a model can't run on the hardware it was built for, it isn't done yet.

## In 30 seconds

- 🎓 **B.E. Computer Science (AI/ML focus)** at KIT Coimbatore, 2024 – present
- 🤖 **6-month R&D internship at GOAT Robotics** (warehouse AMRs): shipped 6 systems across perception, navigation, simulation and embedded firmware
- ⚡ I care about the last mile of ML: **INT8 models on CPUs and microcontrollers**, real cameras, real latency budgets
- 🏆 **3 competition wins**, India Innovates 2026 Grand Finalist, and **₹5 lakh funding** (NASSCOM Foundation × Cisco) for an underwater rover
- 🚀 Founder of **OPTISENSE**, a portable AI microplastics screening device, now turning into a startup

---

## Experience

### R&D Intern · GOAT Robotics · Coimbatore · *Jun 2026 – Dec 2026*

I worked across the whole robot stack, from the camera to the charging dock.

| Area | What I built | Result |
|---|---|---|
| **Edge vision / safety** | Real-time warehouse zone monitor in **C++17**: RTSP camera → **YOLO26n INT8 on OpenVINO (CPU)** → zone occupancy → **Modbus TCP** → **ROS 2** stop/move signal for the robot | Refactored a ~1,400-line monolith into a modular, headless-capable service |
| **3D perception** | Pallet registration pipeline for an autonomous forklift, written with **Eigen only** (no PCL/Open3D): PCA-seeded coarse alignment with an 8-way symmetry search, then multi-scale ICP | **~6.9 mm RMSE in ~28 ms** |
| **Visual SLAM** | Benchmarking harness that runs **RTAB-Map, ORB-SLAM3 and OpenVINS** on the same real-robot rosbags (D455 and Berxel RGB-D, IMU, wheel odometry) and measures per-process CPU, RAM and real-time factor without counting the GUI | Data-driven pick of the lowest-compute VSLAM for CPU-only ARM robots; patched ORB-SLAM3 for map-reuse localization |
| **Navigation** | ROS 2 **DataMatrix grid navigator** in C++: A* path planning, a state machine, trapezoidal speed profiles, PID lateral control, odometry fallback | Root-caused 3 control bugs (inverted speed scaling, a decel profile that never reached cruise speed, a sign error in the cross-track PID); validated over **20 days of logged runs** |
| **Simulation** | **Qt5 + ROS 2** differential-drive simulator: occupancy-grid maps, raycast LiDAR, battery and charging-station model, `/cmd_vel` `/odom` `/scan` | Faster build via `constexpr` toggles, hoisted raycast invariants and `-O3`/LTO; acceptance test + **GitHub Actions CI** |
| **Embedded** | **ESP32-S3** firmware for the auto-docking charger: LVGL touchscreen UI, MQTT telemetry, **CAN + RS-485** robot link, relay control, Wi-Fi provisioning, production flashing scripts | ~18k lines; CAN bench-tested end to end with a Python robot emulator |

<sub>Company code is private. I'm happy to walk through the architecture and design decisions in an interview.</sub>

---

## Featured projects

<table>
<tr>
<td width="50%" valign="top">

### 🔬 OPTISENSE: AI microplastics screening
Portable device that stains water samples with Nile Red, images the whole filter, and counts suspected microplastics with a **custom YOLO model on a Raspberry Pi 4**.
- Detection model **93–96% accuracy**, won **SCIMIT 2026** and **India Innovates 2026** Grand Finalist
- Working prototype, now becoming a startup

`YOLO` `OpenCV` `Raspberry Pi` `Optics`
[microplastic_detect →](https://github.com/Quantlite/microplastic_detect)

</td>
<td width="50%" valign="top">

### 🎙️ CAGE-KWS: on-device wake word (SIH 2026)
Confidence-adaptive keyword spotting ("Hey Astra") built for an **ESP32-S3 + I2S mic**, feeding streaming ASR on a host.
- **DS-CNN INT8, 98.33% validation accuracy, ~37 KB model**
- End-to-end data → train → quantize → evaluate pipeline

`TinyML` `INT8` `ESP32-S3` `Audio ML`
[CAGE-KWS →](https://github.com/Quantlite/CAGE-KWS)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🌊 Underwater robotics
**Semi-autonomous inspection and salvage rover** with ML-based human detection and remote monitoring, **funded ₹5,00,000** by NASSCOM Foundation × Cisco.

Plus a **ROV telemetry ground station** (Python desktop app): 4-axis vehicle simulation with thruster delay and drag, depth/heading hold PD controllers, arm/disarm, E-stop, 1 s input watchdog, live depth plot, OpenStreetMap view, CSV telemetry and unit tests.

`Robotics` `Control` `Safety` `Python`
[Ground station →](https://github.com/Quantlite/Underwater_Rover_Simulation)

</td>
<td width="50%" valign="top">

### 📷 Neural stereo vs RealSense D455
Experiment comparing **S²M²-S neural stereo depth** against the D455's built-in depth on the same IR pairs, for robot obstacle detection and RGB-D SLAM.
- ~151 ms per inference (~6.6 FPS) on an RTX 4050 laptop GPU; accuracy benchmark in progress

`Depth estimation` `PyTorch` `RealSense`
[S2M2-vs-Realsense-D455 →](https://github.com/Quantlite/S2M2-vs-Realsense-D455)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔊 EchoFind: self-supervised audio retrieval
Self-supervised audio search engine built for **IEEE Impulse 2026**.

`Self-supervised learning` `Embeddings`
[EchoFind-Impulse2026 →](https://github.com/Quantlite/EchoFind-Impulse2026)

</td>
<td width="50%" valign="top">

### 🍚 Rice grain classification
CNN classifier for rice varieties, **94% accuracy**; won **IIT PALS Turbotech**.

`CNN` `TensorFlow`
[Rice-Classification →](https://github.com/Quantlite/Rice-Classification)

</td>
</tr>
</table>

<details>
<summary><b>More work</b></summary>

- **Face recognition surveillance**: multi-face recognition on live RTSP CCTV (InsightFace + ONNX Runtime, threaded capture, vectorized similarity search, GPU acceleration)
- **TurtleBot3 autonomous mapping** with ROS 2 SLAM and navigation in Gazebo
- **e-Yantra (IIT Bombay)** robotics tasks: PacBot maze controller, PID line following with pick-and-place, a Q-learning line follower
- **Algorithms**: 0/1 Knapsack with DP and Branch & Bound ([repo](https://github.com/Quantlite/knapsack-branch-and-bound)), a book recommender ([repo](https://github.com/Quantlite/book-recommendation-system-ml))

</details>

---

## Achievements

| | |
|---|---|
| 🏆 **Winner, SCIMIT 2026 (MVIT)** | AI microplastic analysis · ₹25,000 |
| 🏆 **Winner, 36-hour National Hackathon, KIT** | ₹25,000 |
| 🏆 **Winner, IIT PALS Turbotech** | CNN rice classification, 94% accuracy |
| 🎯 **Grand Finalist, India Innovates 2026** | AI microplastic detection |
| 💰 **Funded, NASSCOM Foundation × Cisco** | Underwater rover · ₹5,00,000 |
| 🎓 **e-Yantra, IIT Bombay** | ROS 2 robotics program |

---

## Toolbox

**Languages** &nbsp;
![Python](https://img.shields.io/badge/Python-18181B?style=flat-square&logo=python&logoColor=3776AB)
![C++](https://img.shields.io/badge/C++17-18181B?style=flat-square&logo=cplusplus&logoColor=00599C)
![C](https://img.shields.io/badge/C-18181B?style=flat-square&logo=c&logoColor=A8B9CC)
![Bash](https://img.shields.io/badge/Bash-18181B?style=flat-square&logo=gnubash&logoColor=4EAA25)

**ML & Vision** &nbsp;
![PyTorch](https://img.shields.io/badge/PyTorch-18181B?style=flat-square&logo=pytorch&logoColor=EE4C2C)
![TensorFlow](https://img.shields.io/badge/TensorFlow-18181B?style=flat-square&logo=tensorflow&logoColor=FF6F00)
![OpenVINO](https://img.shields.io/badge/OpenVINO-18181B?style=flat-square&logo=intel&logoColor=0071C5)
![ONNX](https://img.shields.io/badge/ONNX_Runtime-18181B?style=flat-square&logo=onnx&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-18181B?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-18181B?style=flat-square&logo=opencv&logoColor=5C3EE8)
![scikit-learn](https://img.shields.io/badge/scikit--learn-18181B?style=flat-square&logo=scikit-learn&logoColor=F7931E)

**Robotics & 3D** &nbsp;
![ROS 2](https://img.shields.io/badge/ROS_2_Humble-18181B?style=flat-square&logo=ros&logoColor=white)
![SLAM](https://img.shields.io/badge/RTAB--Map_·_ORB--SLAM3_·_OpenVINS-18181B?style=flat-square)
![Eigen](https://img.shields.io/badge/Eigen-18181B?style=flat-square)
![Open3D](https://img.shields.io/badge/Open3D-18181B?style=flat-square)
![RealSense](https://img.shields.io/badge/RealSense_D455-18181B?style=flat-square&logo=intel&logoColor=0071C5)
![Gazebo](https://img.shields.io/badge/Gazebo-18181B?style=flat-square)

**Embedded & Systems** &nbsp;
![ESP32](https://img.shields.io/badge/ESP32--S3_·_ESP--IDF-18181B?style=flat-square&logo=espressif&logoColor=E7352C)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-18181B?style=flat-square&logo=raspberrypi&logoColor=A22846)
![Protocols](https://img.shields.io/badge/CAN_·_RS--485_·_Modbus_TCP_·_MQTT-18181B?style=flat-square)
![Qt](https://img.shields.io/badge/Qt5-18181B?style=flat-square&logo=qt&logoColor=41CD52)
![Linux](https://img.shields.io/badge/Linux-18181B?style=flat-square&logo=linux&logoColor=FCC624)
![CMake](https://img.shields.io/badge/CMake-18181B?style=flat-square&logo=cmake&logoColor=064F8C)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-18181B?style=flat-square&logo=githubactions&logoColor=2088FF)

---

## Right now

- 🔭 Finding the **lowest-compute visual SLAM** that can map once and localize on a CPU-only ARM robot
- 🧪 Training OPTISENSE's detector on a multi-polymer dataset (ABS, Nylon, PE, PET, PS, PVC)
- 🤝 **Open to:** ML / Computer Vision / Robotics Perception internships and junior roles, startups especially

---

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Quantlite/Quantlite/output/github-contribution-grid-snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Quantlite/Quantlite/output/github-contribution-grid-snake.svg"/>
  <img src="https://raw.githubusercontent.com/Quantlite/Quantlite/output/github-contribution-grid-snake.svg" alt="GitHub contribution activity" width="100%"/>
</picture>

**Let's build machines that see, decide and act.**

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/quantlite)
[![Email](https://img.shields.io/badge/Email_me-18181B?style=for-the-badge&logo=gmail&logoColor=white)](mailto:rithish21102006@gmail.com)

</div>
