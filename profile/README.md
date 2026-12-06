# Jeong Hwan Lee · Robot learning

I build systems that turn human demonstrations into actions for physical robots. On a low-cost dual-arm reBot, I
recorded two-handed tasks, reconstructed fingertip trajectories, trained manipulation policies and compared their
predictions with what the robot did at contact. The projects below also include two reinforcement-learning studies
on grasping and humanoid locomotion.

[![A reBot gripper pinches a T-shirt sleeve on a physical table](https://raw.githubusercontent.com/physical-ai-robot-learning/egocentric-garment-manipulation/main/media/pinching_robot_20261102_113704.gif)](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/media/pinching_robot_20261102_113704.mp4)

**Physical robot, 2 November 2026.** A diffusion policy trained on 197 human demonstrations closes the left gripper on a
sleeve and pulls it. The fixed and wrist cameras show the same run. The clip plays at approximately 2.8× speed.
[Experiment and recording details](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/media/README.md)

## Research projects

| Project | Engineering question | Evidence |
|---|---|---|
| [Bimanual garment manipulation](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation) | Can a policy trained on a person's hand motion reproduce the timing of a grasp on a two-arm robot? | A sleeve grasp and pull was filmed on the reBot. Trials were uncounted. A later audit identified 215 DiT runs with transmitted commands. The December evaluation compares jaw timing and fingertip motion on held-out demonstrations. [Robot video](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/media/pinching_robot_20261102_113704.mp4) · [December evaluation](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/docs/status_2026-12-06.md) |
| [Bimanual cube stacking](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking) | How much of a two-handed task transfers from a human demonstrator to a robot with different cameras? | 349 demonstrations recorded. After fine-tuning on 312 robot episodes, the operator observed full three-cube stacks on hardware. Trial counts and video are unavailable for those stacks. [Dataset and held-out results](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/docs/results.md) |
| [reBot cube grasping](https://github.com/physical-ai-robot-learning/rebot-cube-grasping) | Can the arm tell from its cameras when it is close enough to grasp? | The camera-based grasp condition fired in 0 of 646 simulated episodes. A separate perception and inverse-kinematics controller achieved a physical lift in the operator’s notes. [Seeded evaluations](https://github.com/physical-ai-robot-learning/rebot-cube-grasping/tree/main/results/project2/reeval) |
| [Unitree G1 target walking](https://github.com/physical-ai-robot-learning/g1-target-walking) | Can one learned walking controller reach different targets when given their positions? | In three MuJoCo scenes, the G1 stopped 0.39, 0.41 and 0.54 m from the instructed objects and stayed upright. Target positions came from the simulator. [Rollout](https://github.com/physical-ai-robot-learning/g1-target-walking/blob/main/media/seed0_go-to-the-orange-cylinder.gif) · [Per-scene measurements](https://github.com/physical-ai-robot-learning/g1-target-walking/blob/main/results/demo_rerun_cpu/episodes.json) |

## Hardware and public material

I assembled the two hand-worn grippers from [BrikHMP18’s HandUMI design](https://github.com/murobotics-ai/handumi-hw),
added wrist IMUs and adapted the sensing and calibration for the two manipulation projects. Cube stacking uses
wrist-camera SLAM with metric scale from the IMU. In the garment project, grasping often hides the table from the
wrist cameras, so I used a fixed camera and markers to track the hands through contact.
[Garment pipeline](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/docs/pipeline.md) · [Cube pose reconstruction](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/docs/results.md#dataset)

The repositories provide technical reports, selected recordings and evaluation records. Research access to the
implementation can be requested through the relevant repository. Each repository gives its licensing terms and
credits third-party work.
