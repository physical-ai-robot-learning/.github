# Jeong Hwan Lee · Robot learning and manipulation

I study how a robot chooses its next action when the first contact changes the scene. On a pair of reBot arms, I have explored two approaches to garment manipulation. In one, a vision-language model selects targets and geometry turns them into motion. In the other, a policy learns motion from wearable-gripper demonstrations.

[VLM-guided unfolding](https://github.com/physical-ai-robot-learning/vlm-garment-unfolding-without-action-experts) · [Learning from demonstrations](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation) · [Cube stacking](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking) · [Cube grasping](https://github.com/physical-ai-robot-learning/rebot-cube-grasping) · [Humanoid walking](https://github.com/physical-ai-robot-learning/g1-target-walking) · [Comparative report (PDF)](https://github.com/physical-ai-robot-learning/.github/blob/main/report/report_en.pdf)

## Can a VLM guide both hands without a learned action expert?

**[VLM-Guided Bimanual Garment Unfolding Without a Learned Action Expert](https://github.com/physical-ai-robot-learning/vlm-garment-unfolding-without-action-experts)** · 20 December 2026

I asked Qwen to choose where to grasp a shirt and which hand should go first. It chose points 2 and 4, with the right hand first. After the cloth moved, the controller automatically asked Qwen to select a new left-hand target in a fresh view. A geometric planner used depth, grasp checks and inverse kinematics to generate the motion without a learned action policy.

| Qwen selects two points | After the right hand lifts | Physical sequence at 8× |
|---|---|---|
| [![Five numbered grasp candidates](https://raw.githubusercontent.com/physical-ai-robot-learning/vlm-garment-unfolding-without-action-experts/main/media/candidates.jpg)](https://github.com/physical-ai-robot-learning/vlm-garment-unfolding-without-action-experts/blob/main/media/candidates.jpg) | [![The left hand needs a new target after the shirt moves](https://raw.githubusercontent.com/physical-ai-robot-learning/vlm-garment-unfolding-without-action-experts/main/media/relocalize.jpg)](https://github.com/physical-ai-robot-learning/vlm-garment-unfolding-without-action-experts/blob/main/media/relocalize.jpg) | [![Two arms spread a shirt and put it down](https://raw.githubusercontent.com/physical-ai-robot-learning/vlm-garment-unfolding-without-action-experts/main/media/spread.gif)](https://github.com/physical-ai-robot-learning/vlm-garment-unfolding-without-action-experts/blob/main/media/spread.mp4) |

Across **65 physical runs**, 16 contained both grasp approvals, a lift, outward and return motion markers and a release request in the same round. In [one recorded attempt](https://github.com/physical-ai-robot-learning/vlm-garment-unfolding-without-action-experts/blob/main/media/loss.mp4), the left gripper appeared empty by the end of the lift. The sequence of events alone cannot establish continued contact or a fully unfolded shirt.

**What could the robot reuse?** It took me about a month to progress from a single sleeve to a two-handed spread with a policy trained on wearable demonstrations. With the calibrated setup in place, I extended the sequence through placement in one more day of development. The robot could reuse the same motion routines as the grasp target changed. In the [offline replay](https://github.com/physical-ai-robot-learning/vlm-garment-unfolding-without-action-experts#replay-the-decisions), a reviewer can inspect the camera views, check the age of the evidence and revise the second target.

[Watch the robot](https://github.com/physical-ai-robot-learning/vlm-garment-unfolding-without-action-experts/blob/main/media/spread.mp4) · [Technical report (PDF)](https://github.com/physical-ai-robot-learning/vlm-garment-unfolding-without-action-experts/blob/main/docs/technical-report.pdf) · [LaTeX source](https://github.com/physical-ai-robot-learning/vlm-garment-unfolding-without-action-experts/blob/main/docs/technical-report.tex) · [Review the decisions](https://github.com/physical-ai-robot-learning/vlm-garment-unfolding-without-action-experts#replay-the-decisions) · [Audit the 65 runs](https://github.com/physical-ai-robot-learning/vlm-garment-unfolding-without-action-experts/blob/main/data/events.csv)

## Learning garment manipulation from demonstrations

[![Two reBot grippers holding a blue T-shirt and pulling its sides apart on a real table](https://raw.githubusercontent.com/physical-ai-robot-learning/egocentric-garment-manipulation/main/media/bimanual_spread_20261204_175332.gif)](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/media/bimanual_spread_20261204_175332.mp4)

**Two-arm reBot · physical deployment · 4 December 2026**  
The grippers move from **269 to 435 mm** apart. To check whether the shirt follows, I measured its projected width separately. It grew from **141 to 251 pixels** across the 94 frames. The clip plays at 4× speed and covers the spread after acquisition. [Play MP4](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/media/bimanual_spread_20261204_175332.mp4) · [Source interval](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/media/README.md#bimanual-spread-on-4-december-2026) · [Width measurement](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/report/report_en.md#measuring-the-shirt-separately-from-the-jaws)

## Does sensing contact in one hand change what the other hand does?

**20 December 2026 · [New experiment and data](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/report/evidence/contact/README.md)**

I replayed four human demonstrations in which the right hand supported a shirt. For each of five diffusion seeds I fixed the images, state and sampling noise, then changed just the model's estimate of right-hand contact from 1% to 99%.

| Question | What I measured |
|---|---|
| Did the estimated task phase change? | The mean probability assigned to the two-hand phase increased from **56.1% to 62.4%**. |
| Did the other jaw close at a different time? | **0 of 20** paired forecasts changed the left jaw’s first closure, including nine pairs in which it never closed. With the hands reversed, timing changed in **3 of 20** pairs. |
| Could the data conceal this difference? | Of 222 candidates from 48 validation demonstrations, 89 left-hold and only 4 right-hold windows met the 32-step criteria. I report each direction separately. |
| Could I recover more training examples? | From a separate set of 49 regrasp candidates, I recovered 17 full and 12 partial trajectories. Masking unusable steps retained **803 training targets** in this subset, up from 544 with full windows alone. |

The paired forecasts reuse the same scenes. The 29 recovered windows above are part of [55 additional training windows](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/report/evidence/contact/README.md#6-equal-count-comparisons-before-retraining). Whether the extra training targets improve physical recovery is still open. [Check the command scores](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/report/evidence/contact/audit.py) · [Inspect the trajectory lengths](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/report/evidence/contact/README.md#4-recovering-examples-for-the-underrepresented-direction) · [Garment report (PDF)](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/report/report_en.pdf)

## Evidence from the robot

I screened **215 physical deployments** and reviewed selected intervals from all 125 candidates in fixed and wrist views. Nine recordings show both jaws acquiring fabric and keeping it as the grippers widened their separation by at least 100 mm for at least one second.

At DiT step 038055, two recorded holds lasted **8.415 s and 3.381 s**. The first followed a reacquisition. In the second, the right jaw released just after the measured interval. The recording behind the clip above shows a 4.665 s hold. The archive lacks labels for unseen starting layouts, and some attempts remain indeterminate. I use these records to show recurrence and leave the success rate on new layouts open.

[Review the 215 runs](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/report/evidence/README.md#physical-runs) · [Reproduce the video measurement](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/report/measure_spread.py) · [Compare checkpoints](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/docs/status_2026-12-06.md) · [Replay experiments](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/docs/results.md)

**How much of the spread can the cameras resolve?** With a minimum three-second hold and no more than a second between fixed-camera exposures, three of the nine intervals remain. Two come from the same checkpoint. [Compare duration and camera coverage](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/report/evidence/retention.svg) · [Recompute the counts](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/report/evidence/retention.py)

**Research question.** Should the free wrist move for a better view before the next grasp? I designed a matched comparison of acting now, reducing scene uncertainty and choosing the view most likely to preserve both contacts. The physical experiment is pending. [Read the proposed test](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/report/evidence/view_choice.md)

## From two wearable grippers to two robot arms

[![Two paths from handheld demonstrations to robot actions, using fixed RGB-D for cloth and wrist SLAM for cubes](https://raw.githubusercontent.com/physical-ai-robot-learning/.github/main/report/figures/handumi_pipeline.png)](https://github.com/physical-ai-robot-learning/.github/blob/main/report/report_en.md#how-the-wearable-demonstrations-became-robot-actions)

I adapted [BrikHMP18’s HandUMI design](https://github.com/murobotics-ai/handumi-hw) with wrist IMUs and calibrated the grippers to the robot. During garment grasps, the shirt often filled the wrist view. I ran **CoTracker3** in a fixed camera view, lifted tracks with aligned **depth**, anchored poses with visible **AprilTags** and used **wrist IMU acceleration** during tracking gaps.

On identical withheld marker frames, position error fell from 102.49 to 15.89 mm on the left and from 111.67 to 18.86 mm on the right compared with linear interpolation. These are frame-count-weighted means of demonstration medians. I also measured arm and jaw latency separately. The same plan could repeat to about 1 mm and still miss when the shirt moved.

[Compare the two pipelines](https://github.com/physical-ai-robot-learning/.github/blob/main/report/report_en.md#how-the-wearable-demonstrations-became-robot-actions) · [Garment reconstruction](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/docs/pipeline.md) · [Stacking pose estimates](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/docs/results.md#dataset) · [Hidden-marker measurements](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/report/evidence/README.md#hidden-marker-reconstruction)

## Three related experiments

**Additional checks on the released records · 20 December 2026**

| Study | What the additional comparison showed | Reproduce |
|---|---|---|
| Cube stacking | X-VLA reduced error on 136 of 187 moving arm samples. Both arms crossed the motion threshold together at only 3 of 399 prediction times. | [Pair arm errors](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/report/paired_arm_errors.py) |
| Cube grasping | On 68 placements that met the distance test on every benchmark visit, all 68 extended episodes entered approach and none triggered closure. | [Match placements](https://github.com/physical-ai-robot-learning/rebot-cube-grasping/blob/main/report/match_placements.py) |
| G1 walking | Every lower speed cutoff disagreed with at least two of the 16 stored fall or walk labels. | [Enumerate cutoffs](https://github.com/physical-ai-robot-learning/g1-target-walking/blob/main/report/speed_cutoffs.py) |

### [Transferring cube-stacking demonstrations](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking)

I recorded 349 human demonstrations across six orders, calibrated retargeting on 30 robot episodes and checked the resulting postures against 120 others. Of the same 1,229 candidate segments, **689 passed the calibrated conversion, up from 449**.

On all 798 arm samples, a stationary prediction had lower median joint error than X-VLA (0.51° vs. 0.97°). On the 187 moving samples, X-VLA led (6.59° vs. 8.68°). I checked this reversal at all 30 saved checkpoints. Early gains from human initialization weakened as robot fine-tuning continued.

[Report (PDF)](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/report/report_en.pdf) · [Retargeting](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/results/retarget_v2/compare_R30_heldout.json) · [Predictions](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/results/eval/300000.json) · [Transfer ablations](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/docs/FINAL_CLAIMS.md) · [Recompute errors](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/report/reproduce_tables.py)

### [Testing when a single arm should close its gripper](https://github.com/physical-ai-robot-learning/rebot-cube-grasping)

I trained separate search and approach policies in Isaac Lab. In **292 of 400 placements**, the simulator measured an approach within 7 cm. The wrist-centering, image-area and height criteria never jointly authorized closure. When I let the episodes run past proximity, 84 of 86 reached approach and none triggered grasp. On hardware I observed a lift with a separate calibrated perception and inverse-kinematics controller.

[Report (PDF)](https://github.com/physical-ai-robot-learning/rebot-cube-grasping/blob/main/report/report_en.pdf) · [Grid records](https://github.com/physical-ai-robot-learning/rebot-cube-grasping/tree/main/results/project2/reeval) · [Extended rollouts](https://github.com/physical-ai-robot-learning/rebot-cube-grasping/blob/main/results/project2/reeval/staged_e2e/summary.json) · [Recount the 400 placements](https://github.com/physical-ai-robot-learning/rebot-cube-grasping/blob/main/report/reproduce_tables.py)

### [Testing Unitree G1 walking through turns and falls](https://github.com/physical-ai-robot-learning/g1-target-walking)

I trained a gait in MuJoCo and MJX and wrote a navigator for known target coordinates. A falling policy averaged 0.412 m/s, faster than the first upright walker at 0.323 m/s. I replayed 16 checkpoints without automatic resets. **Fourteen met the speed threshold and twelve also passed the minimum torso-height check.** After matching the policy inputs to training, the simulated G1 stopped upright at 0.39, 0.41 and 0.54 m from its three targets.

[Report (PDF)](https://github.com/physical-ai-robot-learning/g1-target-walking/blob/main/report/report_en.pdf) · [CPU sweep](https://github.com/physical-ai-robot-learning/g1-target-walking/blob/main/results/walk_sweep_cpu/walk_sweep.json) · [Engineering log](https://github.com/physical-ai-robot-learning/g1-target-walking/blob/main/report/archive/report.md) · [Reclassify the replays](https://github.com/physical-ai-robot-learning/g1-target-walking/blob/main/report/reproduce_tables.py)

---

**[When Does a Predicted Robot Action Become Evidence of Task Performance?](https://github.com/physical-ai-robot-learning/.github/blob/main/report/report_en.pdf)**  
The comparative report connects the four studies. [Read online](https://github.com/physical-ai-robot-learning/.github/blob/main/report/report_en.md) · [LaTeX source](https://github.com/physical-ai-robot-learning/.github/blob/main/report/report_en.tex)
