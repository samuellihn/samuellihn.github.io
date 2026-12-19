# Graduate Researcher (Aug 2026 - Present); Undergraduate Researcher (Aug 2025 - May 2026)
## Autonomous Control and Exploration Lab - Johns Hopkins LCSR
### Aug 2025 - Present

- Developing synthetic dataset generation pipeline and JEPA-based model architecture for a world model over visual and proprioceptive observations to achieve semantically-aware motion planning in space applications (shadow-aware rover navigation, language conditioned satellite control); integrating dataset generation, training, and inference infrastructure with Google Cloud Platform.
- Trained flow-matching policies to distill MPPI expert trajectories into a learned prior for a predictive sampling controller, reducing planning latency approximately 4× in simulated satellite locomanipulation tasks.
- Built a free-floating satellite manipulation environment in MuJoCo/MJX and adapted Hydrax sampling-based MPC to plan coordinated base-arm motion for autonomous grasping.

# Simulation Engineer Intern
## Zoox - Robot Dynamics Team
### May 2026 - Aug 2026

- Developed vehicle-model fidelity metrics using magnitude and phase errors and statistical distribution comparisons to diagnose braking discrepancies; validated metric sensitivity through controlled model-parameter perturbations.
- Designed and deployed a Python vehicle-model validation pipeline that automatically compared simulation against test-track telemetry on every pull request, enabling regression detection between milestone validation sprints.
- Built and deployed a Streamlit dashboard adopted by vehicle dynamics and firmware validation teams to assess model changes and support PR review, with automated reporting and on-demand validation.

# Controls, Autonomy, and Flight Software
## Johns Hopkins APL / JHU Mechanical Engineering Senior Design - Drone Relay at Speed
### Aug 2026 - Present

- Designed and built ROS2 autonomy stack, mission state machine, and fault recovery behaviors for a multi-UAV midair payload handoff.
- Implemented motion planning flight software for minimum-snap trajectory generation and setpoint streaming on Jetson Orin Nano.
- Developed Docker/MuJoCo/PX4 simulation infrastructure for autonomy behavior validation, fault-injection, and distributed HIL tests.
- Deployed autonomy software on Holybro X500 quadrotor and validated end-to-end autonomous mission execution with 0.7 m separation stacked-UAV hover under downwash turbulence.
- Root-caused close-proximity crash to motor saturation caused by canted propellers via flight-log analysis and resolved network time sync, OptiTrack motion-capture packet dropout, and Zenoh router performance issues during testing.

# Suspension Bench Test & Data Analysis Intern
## Zoox - Advanced Chassis Actuators Team
### May 2025 - Aug 2025

- Analyzed three months of production-fleet telemetry, identifying 36% of active-suspension valve cycles as potential reduction opportunities associated with negligible actuator travel or stationary operation.
- Linked intermittent valve jitter to command-signal quantization; evaluated filtering and recommended supplier-supported smooth control and vehicle-state-based suspension gating to reduce unnecessary cycling.
- Implemented a simulated suspension controller in ECU-TEST and executed HIL tests on a rig containing physical suspension hardware and controllers.

# Systems Engineering Intern
## Fulfil Solutions - Integration and Test Team
### Jun 2024 - Aug 2024

- Commissioned grocery induction and storage gantry systems for an initial retail deployment, integrating tray scanning, transfer, and robotic placement into storage racks.
- Calibrated gantry alignment, flashed motor controllers, and diagnosed embedded Linux networking issues; resolved mechanical and electrical integration problems to advance deployment readiness.

# Controls & DAQ Systems Integration Engineer
## Baja SAE at Johns Hopkins
### Aug 2023 - Jul 2025

- Integrated vehicle DAQ electronics and wiring harnesses within tight mass and packaging constraints, addressing water and mud ingress, abrasion, and vibration; validated through shop ingress testing and vehicle test-day operation.
- Designed passive cooling for an enclosed Raspberry Pi using a custom heat spreader and heat pipe coupled to an external heat sink, enabling heat rejection without enclosure ventilation.
- Designed a lightweight rack-and-pinion steering assembly that was manufactured and raced; addressed housing loads through structural analysis and reduced sensing-system mass by replacing an encoder with a Hall-effect sensor.
