# Lichang Zeng | Robotics Portfolio

Robotics Engineering undergraduate at **Xi'an Jiaotong-Liverpool University (XJTLU)**, building learning-enabled robotic systems that connect perception, decision-making, and physical action.

My current focus is **learning-based whole-body control and simulation-to-real transfer for contact-rich humanoid robots**. Across research, internships, and hardware projects, I have worked from embedded firmware and robot perception to reinforcement learning, ROS2 navigation, and real-world manipulation.

> **Current direction:** embodied intelligence algorithms and robust motion control for deployable robots.

## Featured work

### Humanoid Whole-Body Balance and Target-Reaching Control *(Final Year Project — in progress)*

**[Project source and results](https://github.com/Lichang-zyfh/FYP/tree/codex/simulation-sim2sim-20261130)** · **[Sim-to-sim validation](https://github.com/Lichang-zyfh/FYP/tree/codex/simulation-sim2sim-20261130/H1_2_Deployment)**

**Platform:** Unitree H1-2 humanoid robot · Isaac Lab / PhysX · MuJoCo · PPO · Unitree SDK2 / DDS

I built a simulation pipeline for single-arm 3D reaching while the H1-2 maintains standing balance. The policy takes a 79-dimensional observation and outputs 21 joint-position offsets at 50 Hz.

- Trained and evaluated B1–B4 across two curriculum routes and five seeds per method and route. Compared unified PPO, Advantage Mixing, and CoM- and ZMP-based reward variants on matched evaluation cases.
- Ran curriculum ablations and evaluated a capture-point precision gate in B5. On the shared F4 benchmark, old-C0 B1 achieved 84.4% safe final precision within 25 mm, compared with 71.2% for full B5 and 78.0% for B5 without precision gating.
- Transferred a frozen B1 standing policy to MuJoCo and validated the closed loop through an isolated Unitree SDK2/DDS bridge. The corrected bridge passed 22 registered closed-loop and fault-injection tests.

**Status:** Formal simulation and standing sim-to-sim evaluation are complete. Physical H1-2 validation remains pending.

---

### Friendy: Embodied Multimodal AI Desktop Tutor

**[Source code](https://github.com/Lichang-zyfh/ENT208TC-Friendy)** · **[Demo video](https://www.youtube.com/watch?v=vNoVkv8muMY)**  
**Stack:** M5Stack CoreS3 / ESP32 · C++ · Python · OpenCV · EasyOCR · VLM · Vosk

Friendy is an embodied AI tutor that converts a spoken hardware question into physical guidance. A camera observes the workspace; local OCR and a cloud vision-language model identify the requested component; a two-axis laser gimbal then points to it.

- Built an edge–hub–cloud system: embedded actuation on CoreS3, perception/orchestration on a Python hub, and semantic reasoning through a VLM.
- Implemented global-anchor homography calibration to map image locations to pan/tilt laser commands, with software limits to protect the hardware.
- Integrated offline speech recognition, OCR, JSON-based tool commands, I2C/PWM control, Wi-Fi video streaming, and serial communication.
- Iterated through hardware and cross-layer failures, including servo current issues, I2C deadlock, timing, and threading problems.

---

### 12-DoF Bipedal Robot: Vision-Based Autonomous Navigation and Target Touching

**[Demo video](https://www.youtube.com/watch?v=eSwz9dzyCuo)**  
**Stack:** ESP32 · PlatformIO · ESP32-CAM · YOLOv8 · Wi-Fi control

Developed a 12-DoF bipedal robot that detects obstacles and targets, estimates their relative position from monocular vision, and executes navigation and target-touching behaviors.

- Developed ESP32 firmware and a browser-based servo calibration/debugging tool.
- Collected and annotated a custom image dataset; trained and deployed a YOLOv8 object detector.
- Designed an upper-computer vision / lower-controller motion architecture with real-time Wi-Fi commands.
- Learned first-hand how actuator limits, calibration, and compute constraints shape practical robot control.

---

### TurtleBot3: Autonomous Navigation and Vision-Guided Mobile Manipulation

**[Mobile manipulation demo · Nov. 2026](https://youtu.be/R1uOWeSRUu0?si=u3UcXKQ9CGMWSqGW)** · **[Original navigation demo](https://www.youtube.com/watch?v=VpFFS7rriPE)**  
**Platform:** TurtleBot3 Waffle · Camera · Robot arm  
**Navigation stack:** ROS 2 · Gazebo · Cartographer · Nav2 · AMCL

This project started with indoor mapping, localization, and autonomous navigation on TurtleBot3. The November 2026 extension integrated camera-based block detection, mobile navigation, and arm motion into a single pick, carry, and place task.

- Built a ROS 2 simulation in Gazebo, used Cartographer for LiDAR mapping, and deployed AMCL localization and Nav2 on a physical TurtleBot3 Waffle.
- Implemented a Python middleware node to resolve message type and timestamp mismatches between the navigation stack and the low-level hardware interface.
- Integrated camera-based block detection with navigation and arm control so the robot could approach the block, pick it up, and stow it on its upper deck.
- Demonstrated onboard transport and unloading: the base carried the block to the destination, where the arm retrieved it from the deck and placed it at the drop-off location.

---

### Vision-Based Autonomous Line-Tracking Robot

**[Demo video](https://www.youtube.com/watch?v=0a2DnCCf1dk)**  
**Stack:** Raspberry Pi 5 · OpenCV · PID control · IMU · MATLAB · SolidWorks

Built an autonomous line-following mobile robot for environmental monitoring.

- Designed the chassis and test track in SolidWorks.
- Used OpenCV to detect a blue guidance line and PID control to regulate steering and speed.
- Logged temperature/humidity, voltage/current, and trajectory data; used MATLAB for analysis and visualization.

---

### Autonomous Vision-Based Grasping and Manipulation

**[Demo video](https://www.youtube.com/watch?v=uGvG3kty1Q8&t=28s)**  
**Platform:** 6-DoF Piper arm · Intel RealSense D405 · OpenCV

Developed a visual grasping pipeline for object pickup and placement in an unstructured workspace.

- Combined image segmentation, depth sensing, and forward kinematics to estimate grasp-relevant object positions.
- Executed autonomous grasp-and-place behavior with a 6-DoF robot arm.

---

### 3-DoF SCARA Robot for Vision-Guided Block Sorting

[Demo video](https://xjtlums-my.sharepoint.com/:v:/g/personal/lichang_zeng23_student_xjtlu_edu_cn/IQAeg-1HaXHORpr_Hy2gSYFcAdUo4gv7bBB5JeuCTRJQr6g?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=y3ejx3)

**Stack:** Python · OpenCV · YOLO11 Pose · Arduino Mega2560 · MATLAB/Simulink · Simscape Multibody

In this RBE301TC team project, we used a fixed USB camera and a suction gripper to pick up coloured blocks and move them to predefined drop locations. I wrote the robot control software, built the operator interface, and integrated the team's vision model with the motion pipeline.

- Assembling a SCARA robot from scratch by hand, from zero to one.
- Modelled the SCARA arm in MATLAB/Simulink and verified its forward and inverse kinematics, Cartesian trajectories, and reachable workspace.
- Converted detected block centres into motor commands using camera calibration, inverse kinematics, and position-dependent compensation.
- Built an operator console for target selection, homing, manual jogging, suction control, and serial diagnostics.
- The team also tested pre-grasp visual feedback, using a tracked tool reference to iteratively correct XY alignment before suction.

---

## Research and engineering experience

- **Robot social navigation research:** Proposed an Interaction-Prior Attention Network for dynamic crowd navigation; evaluated against ORCA, SARL, and RGL using OOD environments, ablations, attention visualization, and trajectory analysis.
- **Chinese Academy of Sciences internship:** Developed FreeRTOS/ESP-IDF firmware for a tendon-driven dexterous hand; worked on adaptive grasping, load-sensing homing, tactile simulation, and PPO-based manipulation tasks.
- **Simulation and learning:** Experience with MuJoCo, Isaac Sim/Gym, Gazebo, PPO, tactile simulation, and robot-system debugging.

## Technical toolkit

`Python` · `C/C++` · `MATLAB` · `Linux` · `ROS2` · `MuJoCo` · `Isaac Sim / Isaac Lab` · `Gazebo` · `OpenCV` · `PyTorch / YOLOv8` · `ESP32 / ESP-IDF / FreeRTOS` · `PlatformIO`

## Links

- **YouTube demos:** [@曾李畅](https://www.youtube.com/@%E6%9B%BE%E6%9D%8E%E7%95%85)
- **GitHub:** [@Lichang-zyfh](https://github.com/Lichang-zyfh)
- **Email:** 15038572597@163.com

---

*I welcome conversations on humanoid whole-body control, reinforcement learning, robot perception, and real-world embodied AI systems.*
