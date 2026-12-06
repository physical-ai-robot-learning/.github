# Jeong Hwan Lee · Robot learning

I study how to turn human demonstrations into actions that work on physical robots. My current project starts with a person wearing two instrumented grippers and ends with two reBot arms trying to grasp the same piece of cloth. I use the camera recordings, robot telemetry and held-out demonstrations to trace where a policy's prediction diverges from the physical motion.

[![Two reBot grippers holding a blue T-shirt and pulling its sides apart on a real table](https://raw.githubusercontent.com/physical-ai-robot-learning/egocentric-garment-manipulation/main/media/bimanual_spread_20261204_175332.gif)](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/media/bimanual_spread_20261204_175332.mp4)

**Bimanual garment manipulation · physical robot, 4 December 2026.** The fabric follows both jaws as their measured separation increases from 269 to 435 mm. The clip plays at 4× capture speed. [Play the clip](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/media/bimanual_spread_20261204_175332.mp4) · [Recording details](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/media/README.md#bimanual-spread-on-4-december-2026)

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
