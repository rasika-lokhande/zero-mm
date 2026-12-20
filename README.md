# zero-MM

**System**: Differential-drive mobile base with an articulated robotic arm and gripper
**Approach**: First-principles study, subsystem design, simulation, verification, and progressive integration


PROJECT ZERO-MM is an end-to-end engineering project to design and simulate a complete mobile manipulator from the ground up. The robot combines a differential-drive mobile base with a custom articulated arm and gripper. The long-term demonstration is an autonomous, vision-guided pick-and-place task in a 3D physics simulator.

The final outcome is a documented, simulated autonomous mobile manipulator developed from its requirements and mechanical foundations through electrical engineering, embedded control, robotics mathematics, unified simulation, perception, and autonomous manipulation.

## Project Objectives

- Define the requirements and architecture of the complete mobile manipulator.
- Design the arm, gripper, and differential-drive base as mechanically compatible subsystems.
- Assess reach, payload, actuator requirements, mass distribution, and stability.
- Design electrical power, motor-drive, protection, and sensor-interface systems.
- Develop embedded firmware and feedback control for the arm and mobile base.
- Implement 7-DOF arm kinematics, rigid-body dynamics, redundant inverse-kinematics methods, model-based control foundations, trajectory generation, and mobile-base motion models.
- Develop mobile-base state estimation by combining wheel-encoder odometry and IMU measurements, and quantify estimation uncertainty.
- Calibrate key geometric and sensor parameters, model actuator non-idealities, and evaluate sensor measurement quality.
- Analyse gripper contact mechanics and grasp stability, with a staged introduction to force-aware manipulation.
- Create a unified robot description with suitable mass and inertia properties.
- Simulate the complete robot in MuJoCo and connect it to ROS 2.
- Integrate simulated sensors, coordinate frames, and camera-based object detection.
- Implement an autonomous pick-and-place sequence using clear task logic.
- Document design decisions, assumptions, requirements traceability, tests, results, risks, and simulator limitations.
- Verify each subsystem and integrated behaviour against measurable acceptance criteria.

