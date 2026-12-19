## Robotics Engineer at Dexmate

- **System design and control** · Developing low-level control software and integrating it with onboard computing systems.
- **System identification and simulation** · Estimating model parameters from hardware measurements and validating the robot’s kinematic and dynamic models.
- **Reinforcement learning** · Training control policies and deploy on hardware.

### Public contributions

[Dexmate Vega 1P · MuJoCo Menagerie #384](https://github.com/google-deepmind/mujoco_menagerie/pull/384)

Submitted a MuJoCo model of the Dexmate Vega 1P. Actuator parameters were identified from hardware measurements, and the simulation was validated against separate recordings of the robot’s motion.

[Work GitHub · @elijahchan-dexmate](https://github.com/elijahchan-dexmate)

## Selected projects

### [Human-quadruped proprioceptive co-transport (HQ-PCoT)](https://github.com/elijah-waichong-chan/hq-pcot)

When the person carrying one end of a 2×4 changes direction, the Unitree Go2 follows. The robot uses feedback from its arm and leg joints to infer where to move, without cameras, LiDAR, or a force/torque sensor.

[Hardware demo](https://www.linkedin.com/posts/elijah-chan-waichong_wanna-share-a-cool-demo-from-my-capstone-activity-7448886037247942656-S5v9) · [UC Berkeley capstone](https://funginstitute.berkeley.edu/capstone-project/from-walking-to-working-a-robot-dog-and-human-safely-carrying-objects-together-in-the-real-world/)

### [Convex MPC for the Unitree Go2](https://github.com/elijah-waichong-chan/go2-convex-mpc)

In MuJoCo, the Go2 trots forward and backward at up to 0.8 m/s. At 48 Hz, each model predictive control (MPC) update has a 20.8 ms budget. The model update and solver together averaged 2.70 ms.

[Walking demos](https://github.com/elijah-waichong-chan/go2-convex-mpc#locomotion-capabilities) · [Timing plot](https://github.com/elijah-waichong-chan/go2-convex-mpc/blob/main/media/mpc_timing_stats.png) · [What happened on hardware](https://github.com/elijah-waichong-chan/go2-convex-mpc/issues/1)

### [MPC guidance for a damaged aircraft](https://github.com/elijah-waichong-chan/damaged-aircraft-mpc)

In simulation, the controller tracks a landing path aligned with the runway. If damage limits the aircraft’s ability to maneuver, the planner computes a new path only when the original approach becomes infeasible.

### [Unitree D1 driver](https://github.com/elijah-waichong-chan/icon_lab_d1_driver)

A C++ driver for the Unitree D1 arm sends position commands and reports joint angles, velocities, and servo currents at 20 Hz by default.

### [Self-balancing bike](https://www.linkedin.com/posts/elijah-chan-waichong_hardwaretesting-modelvalidation-esp32-activity-7380769277043441664-OUxv)

The bike runs in Simulink. A physical flywheel responds to torque commands through an ESP32 at 100 Hz. The measured speed tracked the model closely during acceleration, but the wheel slowed down faster than predicted.

---

[LinkedIn](https://www.linkedin.com/in/elijah-chan-waichong)
