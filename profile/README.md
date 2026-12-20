# Jeong Hwan Lee · Robot learning

I study how to teach physical robots from demonstrations when the camera loses sight of contact. I instrumented two wearable grippers, built a metric reconstruction pipeline, and used two reBot arms to test where a human demonstration stops predicting what happens to the object. The garment study below follows one such failure from calibration through a filmed two-handed spread. [Read the garment paper (PDF)](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/report/report_en.pdf)

[![Two reBot grippers holding a blue T-shirt and pulling its sides apart on a real table](https://raw.githubusercontent.com/physical-ai-robot-learning/egocentric-garment-manipulation/main/media/bimanual_spread_20261204_175332.gif)](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/media/bimanual_spread_20261204_175332.mp4)

**Bimanual garment manipulation · physical robot, 4 December 2026.** The fabric follows both jaws as their measured separation increases from 269 to 435 mm. The clip plays at 4× capture speed. [Play the clip](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/media/bimanual_spread_20261204_175332.mp4) · [Recording details](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/media/README.md#bimanual-spread-on-4-december-2026)

[Reproduce the shirt-width measurement (141 to 251 px)](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/report/report_en.md#measuring-the-shirt-separately-from-the-jaws) · [Compare the two HandUMI pipelines](https://github.com/physical-ai-robot-learning/.github/blob/main/report/report_en.md#how-the-wearable-demonstrations-became-robot-actions) · [Read the comparative paper, *When Does a Predicted Robot Action Become Evidence of Task Performance?* (PDF)](https://github.com/physical-ai-robot-learning/.github/blob/main/report/report_en.pdf)

**When does perception change a grasp?** I replayed four demonstrations in which the right hand held the shirt. With the observations and diffusion noise fixed, I changed the model's estimate of right-hand contact from 1% to 99%. Its estimate of the task phase shifted, yet the left jaw's first closure stayed the same in all 20 paired predictions across five seeds. Reversing the hands changed the timing in three of 20 pairs. This led me to test the two roles separately. [Read the offline experiment and check the counts](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/report/evidence/contact/README.md)

## Selected projects

### 1. Measuring bimanual garment contact

I recovered the HandUMI jaw-tip path when cloth filled the wrist view. CoTracker3 tracked gripper points in a fixed RGB-D view. Depth placed them in 3-D, visible AprilTags anchored the path, and wrist IMU acceleration bridged tracking gaps. On matched hidden-marker frames, interpolation and fusion gave 102.5 and 15.9 mm on the left and 111.7 and 18.9 mm on the right (frame-count-weighted demonstration medians). I measured jaw and arm delays separately, then compared held-out closure timing with filmed execution. Review of all 125 kinematically eligible runs identified nine with an observed bilateral acquisition and verified spread. The behavior recurred in two recordings each at two DiT steps on 4 December. At step 038055, the measured holds lasted 8.415 and 3.381 s, with less than one second between camera exposures during both holds. The archive does not identify held-out starting layouts. The complete recording behind the public clip shows acquisition at both jaws and 4.665 s of measured spreading above the 100 mm threshold. [215-run evidence ledger](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/report/evidence/README.md#physical-runs) [Paper](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/report/report_en.pdf) · [Experiment record](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/docs/results.md) · [Repository](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation)

### 2. Transferring cube-stacking demonstrations

I calibrated retargeting on 30 robot episodes and checked the recovered postures against 120 others. The same human recordings then supplied 689 usable segments instead of 449. Median six-joint error favored a stationary baseline over all 798 arms and the learned policy on the 187 moving arms. [Paper](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/report/report_en.pdf) · [Experiment record](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/results/retarget_v2/compare_R30_heldout.json) · [Repository](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking)

### 3. Finding the blocked stage of a cube grasp

I trained the two stages of the simulated controller and tested whether its observable rule would authorize closure. Even after I disabled early stopping on proximity, 84 of 86 runs entered approach and none triggered grasp. On hardware I observed a lift with a separate calibrated perception–IK controller. [Paper](https://github.com/physical-ai-robot-learning/rebot-cube-grasping/blob/main/report/report_en.pdf) · [Experiment record](https://github.com/physical-ai-robot-learning/rebot-cube-grasping/blob/main/results/project2/reeval/staged_e2e/summary.json) · [Repository](https://github.com/physical-ai-robot-learning/rebot-cube-grasping)

### 4. Evaluating a humanoid during turns and falls

I connected a learned G1 gait to a navigator and replayed 16 checkpoints without automatic reset. A fallen policy moved faster than the first upright walker. After matching the deployment observations to training, the final policy reached three known target locations upright in simulation. [Paper](https://github.com/physical-ai-robot-learning/g1-target-walking/blob/main/report/report_en.pdf) · [Experiment record](https://github.com/physical-ai-robot-learning/g1-target-walking/blob/main/results/walk_sweep_cpu/walk_sweep.json) · [Repository](https://github.com/physical-ai-robot-learning/g1-target-walking)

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

## Reproduce the comparisons

The four project analyses below use the published clip or result files. The readers can inspect the observations underlying each number.

| Study | Reproducible result | Public analysis |
|---|---|---|
| Garment | Projected shirt width increased by 110 pixels in the selected spread at three color thresholds. | [Measure each video frame](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/report/measure_spread.py) |
| Stacking | The learned predictor beat holding still on moving arms, but lost over all samples, at all 30 saved checkpoints. | [Compare both populations](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/report/reproduce_tables.py) |
| reBot | At all 20 fixed x coordinates the low-y band had more geometric reaches than the high-y band. | [Recount the 400 placements](https://github.com/physical-ai-robot-learning/rebot-cube-grasping/blob/main/report/reproduce_tables.py) |
| G1 | Fourteen checkpoints passed the speed threshold. Twelve also passed the upright-height threshold. | [Reclassify the raw replays](https://github.com/physical-ai-robot-learning/g1-target-walking/blob/main/report/reproduce_tables.py) |

The project READMEs link to the full experiment histories and implementation access conditions.
