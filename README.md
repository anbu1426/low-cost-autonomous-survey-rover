# Low-Cost Autonomous DGPS Survey Rover (Sub-3 cm Precision)

An autonomous land-surveying rover engineered under a **₹40,000 budget** to replicate the sub-3 cm positional accuracy of ₹6+ Lakh industrial Differential GPS (DGPS) systems using network-based GNSS corrections, rough-terrain wheel geometry, and edge computing.

## Problem Statement
Traditional industrial DGPS surveying setups cost ₹5–10 Lakhs, require specialized operators, and often force construction and civil teams to wait days for external survey crews—causing costly project delays.

## The Solution
Instead of relying on expensive proprietary local base stations, this rover combines low-cost multi-band GNSS hardware with software-driven network corrections and custom rough-terrain mechanics:

1. **CORS / NTRIP Virtual Reference Station (VRS) Logic:** Streams real-time RTCM3 correction packets over cellular networks to cancel out atmospheric and ionospheric signal distortion without needing a physical local base station.
2. **Offline Dead-Zone Failsafe:** Combines a high-gain cellular signal amplifier (for weak 2G/3G zones) with onboard **Precise Point Positioning (PPP)** fallback to maintain ~2–3 cm positioning tolerance even when cellular connectivity drops completely.
3. **Rough-Terrain Wave-Wheel Chassis:** Incorporates **3D sine-wave wheel geometry (Shark Wheel mechanics)** to traverse loose gravel, mud, and uneven construction terrain smoothly without wheel wobble.
4. **Onboard Edge Processing:** Processes telemetry and mapping coordinates locally on the rover to minimize latency and enable simple mobile/laptop control by a single site supervisor.

## Current Build Status
* **Completed:** 
  * 4-wheel mobile base chassis assembly and motor-driver power distribution.
  * Diagnosed and resolved chassis grounding loops and buck-converter voltage drops under load.
  * Designed the CORS/NTRIP VRS correction architecture and web/mobile control workflow.
* **Currently Integrating:** 
  * Multi-band **u-blox ZED-F9P GNSS** module and multi-band antenna.
  * 2D LiDAR obstacle avoidance and Raspberry Pi edge-compute integration.
  * Side-by-side field calibration benchmarks against commercial DGPS equipment.

## Tech Stack
* **GNSS & Positioning:** u-blox ZED-F9P Multi-Band RTK, CORS/NTRIP Streams, VRS Client Logic, Precise Point Positioning (PPP).
* **Hardware & Power:** Raspberry Pi, ESP32, Motor Drivers, Buck Converters, 2D LiDAR, 3D Sine-Wave Terrain Wheels.
* **Software & Interface:** Python, ROS (Robot Operating System), Mobile/Web Telemetry Interface.

