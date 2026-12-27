# Vivek Vala

**Robotics and Automation · ROS 2 · SLAM · Embedded Systems**

My background is in Robotics and Automation. With MicroFactory, I worked on a 3-DOF robotic arm prototype and simulation; with TextSidekick, I worked on AI integrations and automation for machining and tool knowledge.

My projects cover physical robot control, simulation benchmarking, and local-first AI execution. I try to be clear about what has been tested on hardware and what is still simulation work.

[Portfolio](https://vivek-vala-portfolio.vercel.app/) · [Contact](https://vivek-vala-portfolio.vercel.app/#contact) · [Repositories](https://github.com/VivekVRobo?tab=repositories)

## Projects

### Gesture-controlled robotic arm

A wearable IMU controller sends commands over 2.4 GHz radio to a physical multi-joint arm. The project uses C++, Arduino, an MPU6050, nRF24L01, and PCA9685.

<p align="center">
  <a href="https://github.com/VivekVRobo/gesture-controlled-robotic-arm">
    <img src="https://raw.githubusercontent.com/VivekVRobo/gesture-controlled-robotic-arm/main/docs/images/arm-and-glove.png" alt="Physical gesture-controlled robotic arm and wearable controller" width="72%" />
  </a>
</p>

[Repository](https://github.com/VivekVRobo/gesture-controlled-robotic-arm) · [Physical demo](https://github.com/VivekVRobo/gesture-controlled-robotic-arm/blob/main/docs/media/physical_actuation_evidence.mp4) · [Firmware tests](https://github.com/VivekVRobo/gesture-controlled-robotic-arm/blob/main/tests/test_firmware_motion_engine.py)

### ROS 2 SLAM benchmarking

A ROS 2 and Gazebo setup for comparing an estimated trajectory with simulation ground truth using ATE and RPE. The published report is simulation evidence; replay and hardware validation remain pending.

[Repository](https://github.com/VivekVRobo/slam-robot-ros2) · [Simulation report](https://github.com/VivekVRobo/slam-robot-ros2/blob/main/evidence/reports/gazebo-2026-09-17-ec9ceb2e.md) · [Benchmark runbook](https://github.com/VivekVRobo/slam-robot-ros2/blob/main/docs/BENCHMARK_EVIDENCE_RUNBOOK.md)

### Universal Brain

A local-first execution system with durable missions, authority checks, recovery, and verification.

[Repository](https://github.com/VivekVRobo/universal-brain) · [Verification record](https://github.com/VivekVRobo/universal-brain/blob/main/docs/testing/ENGINEERING_AGENCY_V53_VERIFICATION.md)

## Open source

- **FusionCore:** [PR #96](https://github.com/manankharwar/fusioncore/pull/96) fixed GNSS frame handling and TF validation. Merged upstream.
- **Prefect:** [PR #23352](https://github.com/PrefectHQ/prefect/pull/23352) made flow-run activity chart cells navigable. Merged upstream.
- I also have several fixes open in my [MoveIt 2 fork](https://github.com/VivekVRobo/moveit2); these are still separate from merged upstream contributions.

## Tools

ROS 2 · Gazebo · C++ · Python · Arduino · GitHub Actions

## Contact

[Portfolio](https://vivek-vala-portfolio.vercel.app/) · [Contact page](https://vivek-vala-portfolio.vercel.app/#contact) · [GitHub](https://github.com/VivekVRobo)
