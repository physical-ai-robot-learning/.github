# Jeong Hwan Lee · Robot learning

I study how to turn human demonstrations into actions that work on physical robots. My current project starts with a person wearing two instrumented grippers and ends with two reBot arms trying to grasp the same piece of cloth. I use the camera recordings, robot telemetry and held-out demonstrations to trace where a policy's prediction diverges from the physical motion.

[![Two reBot grippers holding a blue T-shirt and pulling its sides apart on a real table](https://raw.githubusercontent.com/physical-ai-robot-learning/egocentric-garment-manipulation/main/media/bimanual_spread_20261204_175332.gif)](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/media/bimanual_spread_20261204_175332.mp4)

**Bimanual garment manipulation · physical robot, 4 December 2026.** The fabric follows both jaws as their measured separation increases from 269 to 435 mm. The clip plays at 4× capture speed. [Play the clip](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/media/bimanual_spread_20261204_175332.mp4) · [Recording details](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/media/README.md#bimanual-spread-on-4-december-2026)

[Read the comparative paper, *When Does a Predicted Robot Action Become Evidence of Task Performance?* (PDF)](https://github.com/physical-ai-robot-learning/.github/blob/main/report/report_en.pdf)

## Selected projects

### 1. Bimanual garment manipulation
When does a two-arm robot need to close its jaws to keep hold of a shirt? I reconstructed human jaw-tip trajectories, trained visuomotor policies and compared predicted contact timing with filmed deployments. The project includes 215 physical DiT runs with transmitted commands and a separate held-out study of jaw timing and lift motion. [Repository](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation) · [Technical report](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/report/report_en.pdf)

### 2. Human-to-robot cube stacking
Which parts of a two-handed task transfer across different wrists and cameras? I collected 349 wearable demonstrations and tested how much a stationary baseline explains. On held-out demonstrations, median 30-step fingertip error was 5.7 mm overall and 39.9 mm during motion. Full stacks after robot fine-tuning were observed by the operator. [Repository](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking) · [Technical report](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/report/report_en.pdf)

### 3. Sensor-based cube grasping
How does an arm decide it is ready to close? On a 400-position simulated grid, the jaws came within 7 cm of the cube in 292 cases, but the grasp trigger available to the physical arm never fired. I used this discrepancy to locate where a staged grasping policy failed. [Repository](https://github.com/physical-ai-robot-learning/rebot-cube-grasping) · [Technical report](https://github.com/physical-ai-robot-learning/rebot-cube-grasping/blob/main/report/report_en.pdf)

### 4. Humanoid target walking
I coupled a PPO walking policy to a navigator with known target positions, then replayed 16 checkpoints outside the training wrapper to expose falls. In three seeded MuJoCo scenes the G1 stopped upright 0.39, 0.41 and 0.54 m from its target. [Repository](https://github.com/physical-ai-robot-learning/g1-target-walking) · [Technical report](https://github.com/physical-ai-robot-learning/g1-target-walking/blob/main/report/report_en.pdf)

The wearable grippers in the first two projects use BrikHMP18's open HandUMI design. Each repository documents my adaptations, the public evidence and conditions for research access. [Upstream hardware](https://github.com/murobotics-ai/handumi-hw)
## How the research developed

### From wearable sensing to contact on hardware

Both manipulation projects began with BrikHMP18's HandUMI design. I assembled the rigs, added inertial sensing and calibrated the path from a camera observation to the robot's tool center. For cube stacking, wrist-camera SLAM and per-episode inertial scaling recovered metric motion. When the T-shirt filled the wrist view at contact, I moved pose reconstruction to a fixed depth camera, anchored gripper points to markers and used inertial orientation across short gaps. Open-loop replay then isolated calibration and timing errors before learned policies were deployed. [Stacking pose estimates](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/docs/results.md#dataset) · [Garment pipeline and replay](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/docs/pipeline.md)

### What changed the interpretation of each result

| Study | Comparison that mattered | Evidence |
|---|---|---|
| Garments | One DiT checkpoint predicted jaw closures more accurately while another had lower position error. FoldNet++ improved offline closure timing while positional error increased. The project retains separate records of physical contact. | [Checkpoint comparisons](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/docs/status_2026-12-06.md) |
| Stacking | A stationary baseline beat the learned policy on overall joint error. During actual motion the learned policy did better. Early benefits from human initialization weakened as robot fine-tuning continued. | [Held-out predictions](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/results/eval/300000.json) · [Transfer ablations](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/docs/FINAL_CLAIMS.md) |
| Grasping | A simulator distance threshold marked many approaches as close. The wrist-centering, apparent-area and height conditions available to the arm never jointly triggered the grasp in the seeded tests. A separate perception–IK controller lifted a cube in the operator's notes. | [Evaluation records](https://github.com/physical-ai-robot-learning/rebot-cube-grasping/tree/main/results/project2/reeval) |
| Walking | Forward displacement can include a fall. Evaluating saved checkpoints outside the reset wrapper and checking gravity projection during turns exposed errors hidden by straight-line rollouts. | [CPU sweep](https://github.com/physical-ai-robot-learning/g1-target-walking/blob/main/results/walk_sweep_cpu/walk_sweep.json) · [Engineering log](https://github.com/physical-ai-robot-learning/g1-target-walking/blob/main/report/archive/report.md) |

The project READMEs include the hardware, methods, intermediate designs, unsuccessful transfers, operating limits, attribution and original result records.
