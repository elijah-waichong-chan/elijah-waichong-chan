## Robotics Engineer at Dexmate

[**elijahchan.dev**](https://elijahchan.dev/) · [LinkedIn](https://www.linkedin.com/in/elijah-chan-waichong/) · [Work GitHub](https://github.com/elijahchan-dexmate)

- **System design and control** · Developing low-level control software and integrating it with onboard computing systems.
- **System identification and simulation** · Estimating model parameters from hardware measurements and validating the robot’s kinematic and dynamic models.
- **Reinforcement learning** · Training control policies in simulation and deploying them on hardware.

### Dexmate Vega 1P in MuJoCo

I used hardware recordings to fit servo gains, damping, and command filters for the Vega 1P. Across 15 unloaded validation trials, joint-angle RMSE was **0.209°** for the fitted model and 3.876° for the baseline.

[Validation results and replay](https://elijahchan.dev/projects/vega) · [MuJoCo Menagerie submission #384](https://github.com/google-deepmind/mujoco_menagerie/pull/384)

## Selected projects

### [Human-quadruped proprioceptive co-transport (HQ-PCoT)](https://github.com/elijah-waichong-chan/hq-pcot)

When the person carrying one end of a 2×4 changes direction, the Unitree Go2 follows. The robot uses feedback from its arm and leg joints to infer where to move, without cameras, LiDAR, or a force/torque sensor.

[Hardware demo](https://www.linkedin.com/posts/elijah-chan-waichong_wanna-share-a-cool-demo-from-my-capstone-activity-7448886037247942656-S5v9) · [UC Berkeley capstone](https://funginstitute.berkeley.edu/capstone-project/from-walking-to-working-a-robot-dog-and-human-safely-carrying-objects-together-in-the-real-world/)

### [Convex MPC for the Unitree Go2](https://github.com/elijah-waichong-chan/go2-convex-mpc)

In MuJoCo, the Go2 trots forward and backward at up to 0.8 m/s. At 48 Hz, each model predictive control (MPC) update has a 20.8 ms budget. The model update and solver together averaged 2.70 ms.

[Walking demos](https://github.com/elijah-waichong-chan/go2-convex-mpc#locomotion-capabilities) · [Timing plot](https://github.com/elijah-waichong-chan/go2-convex-mpc/blob/main/media/mpc_timing_stats.png) · [What happened on hardware](https://github.com/elijah-waichong-chan/go2-convex-mpc/issues/1)

### [Fault-tolerant aircraft MPC](https://github.com/elijah-waichong-chan/damaged-aircraft-mpc)

In simulation, the controller tracks a landing path aligned with the runway. If damage limits the aircraft’s ability to maneuver, the planner computes a new path only when the original approach becomes infeasible.

### [Unitree D1 driver](https://github.com/elijah-waichong-chan/icon_lab_d1_driver)

A C++ driver for the Unitree D1 arm sends position commands and reports joint angles, velocities, and servo currents at 20 Hz by default.

### [Hardware-in-the-loop test for a self-balancing bicycle](https://www.linkedin.com/posts/elijah-chan-waichong_hardwaretesting-modelvalidation-esp32-activity-7380769277043441664-OUxv)

An ESP32 exchanges torque commands and sensor readings between a physical flywheel and a simulated bicycle at 100 Hz. The simulated bicycle recovered from a 2° lean in about 0.5 seconds.
