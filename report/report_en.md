# Evaluating Human-to-Robot Action Transfer and Closed-Loop Control Across Four Robotics Studies

Jeong Hwan Lee · 6 December 2026

## Abstract

Four studies examine how measurements made during learning relate to physical or simulated execution. Two manipulation studies reconstruct human demonstrations for a dual-arm reBot. Two control studies isolate grasp readiness and humanoid navigation in simulation. In garment manipulation, a physical bimanual spread coexists with conflicting rankings of checkpoints by jaw timing and position. In cube stacking, a stationary baseline outperforms the learned predictor on overall joint error, but the ordering reverses on moving samples. In grasping, geometric proximity is frequent while the sensor trigger remains inactive. In locomotion, a raw-physics evaluation distinguishes walking from motion followed by a fall. This comparative report identifies the experimental unit, decision criterion and evidential limit of each study. The outcomes use different units and do not support a pooled performance score.

Robot learning · cross-embodiment learning · contact-rich manipulation · evaluation

![Figure 1](figures/observations.jpg)

Figure 1. A physical reBot spreading a blue T-shirt on 4 December 2026. Both grippers carry the fabric while the measured distance between their tips rises from 269 to 435 mm. The crop shows one continuous interval. [1]

## 1. Introduction

A robot policy can score well while failing the next physical decision. A predicted pose may be accurate during idle periods, a simulated gripper can approach an object without being able to acquire it, and a forward-moving humanoid can fall before the rollout ends. Each discrepancy changes the conclusion one may draw from a nominally favorable metric.

This report synthesizes four studies through a common question: what observation supports the transition from predicted motion to task execution? The projects span different embodiments and tasks. Their value as a group lies in tracking where supervision, control and evaluation refer to different physical quantities. The report introduces no new trials or pooled benchmark. [2, 3, 4, 5]

## 2. Related work

The Universal Manipulation Interface motivates recording robot-relevant actions outside the robot. HandUMI provides the wearable hardware design shared by the two bimanual studies. X-VLA and FoldNet++ provide pretrained models for different settings of cross-embodiment learning and garment manipulation. The humanoid study adopts the MuJoCo Playground locomotion recipe. The contribution of this portfolio is the adaptation, instrumentation and evaluation of these systems. [6, 7, 8, 9, 10]

## 3. Comparative method

For each study the analysis identifies the source of actions, the observations available to the deployed controller, and the unit used to score results. Physical recordings, operator observations, simulation endpoints and held-out forecasts remain separate evidence categories. Where an outcome was not recorded, the missing denominator is retained explicitly. Results are reported from the study records with the original test conditions. [2, 3, 11, 12]

### 3.1 Wearable demonstrations

For cube stacking, wrist-camera SLAM yields trajectories whose metric scale is estimated from inertial data per episode. For garment manipulation, near-field cloth frequently obscures useful stationary features. The marker-based garment pipeline therefore reconstructs motion from a calibrated fixed RGB-D view with marker anchors and inertial gap filling. Both pipelines express task motion in a robot-relevant frame, but their sensing choices respond to different visibility constraints. [13, 14]

### 3.2 Control experiments

The single-arm grasping study uses a learned search policy, a learned approach controller and a sensor-defined transition to a rule-based grasp. The G1 study uses a keyword-selected object position, a hand-written navigator and a velocity-conditioned PPO gait. In both cases the transition conditions between components are accessible to the evaluator, enabling a failure to be localized to a stage. [11, 12]

## 4. Experimental findings

### 4.1 Garment manipulation

A filmed DiT deployment retained the shirt between two jaws as their separation increased by about 166 mm (Fig. 1). An audit found 215 distinct physical DiT deployments with transmitted commands. Starts and stops varied, and the runs lacked per-attempt task scores. On a separate held-out adaptation study, mean FoldNet++ close-event F1 improved from 0.084 to 0.376 from epoch 8 to 10 as positional error increased in both arms. At epoch 11 the policy predicted sustained bilateral rise on 13 of 20 positive human examples. This last score describes motion forecasts. [1, 2]

### 4.2 Cube stacking

Of 349 source demonstrations, 259 passed the synchronization and quality gates. Median 30-step TCP error was 5.7 mm across all 798 arm samples and 39.9 mm on 187 moving samples. A stationary predictor had lower overall joint error, while the learned model had lower joint error during motion. A later Cartesian model was fine-tuned on 312 robot episodes. Complete stacks were observed by the operator without a counted trial series. Early training-loss gains do not establish an improvement in held-out physical success. [13, 15, 3]

### 4.3 Single-arm grasping

On a 400-position simulation grid, 394 episodes reached the approach phase and 292 reached a privileged geometric threshold below 7 cm. The observable grasp trigger fired in zero. In a separate 86-episode run with the grasp rule enabled and early proximity termination removed, zero episodes reached the rule. A separate hardware controller combined perception, inverse kinematics and a state machine to produce an operator-observed lift. The physical observation pertains to a different controller. [4, 16, 11]

### 4.4 Humanoid navigation

Direct CPU stepping of 16 checkpoints distinguished a gait from a trajectory that moved forward and then fell. The final G1 policy reached 0.52 m/s under a 0.60 m/s command. In three seeded scenes it stopped upright at 0.39, 0.41 and 0.54 m from the target, within the 0.55 m radius. Positions came from the simulator and keyword matching selected the target, separating the locomotion result from visual grounding. [5, 17, 12]

**Table 1.** Unit of observation and outcome boundary across studies. The table describes what was measured in each experiment.

| Study | Evaluation unit | Scope of outcome |
| --- | --- | --- |
| Garment | Run or human forecast | Contact segment or motion match |
| Stacking | Source episode or arm | Human error; robot observation |
| Grasping | Simulated placement | Search, reach, sensor trigger |
| Walking | Checkpoint or scene | Upright gait and endpoint |

## 5. Discussion and limitations

Three design choices recur across the studies. First, the evaluation unit should match the scientific claim. Adjacent predictions from a single demonstration cannot stand in for independent physical trials. Second, sensors used in a stopping rule should be compared with those available during deployment. A simulator-only distance can diagnose approach while remaining unavailable to trigger a real grasp. Third, the outcome after a decision must be recorded. Retaining cloth through a spread, observing a full stack and staying upright after a turn each require evidence beyond an intermediate motion estimate.

The studies share neither a dataset nor a standardized task distribution. The published evidence supports case-specific conclusions. A future controlled manipulation evaluation could pair identical starting conditions across policies and log acquisition, retention, release and recovery for every attempt. For navigation, target sensing and locomotion would require independently scored tests.

## 6. Conclusion

The portfolio traces learned actions through sensing, representation and execution. Across all four studies, the most informative changes in interpretation came from conditioning a metric on motion, using a sensor-realizable event, retaining a failure in the rollout, or examining a time-aligned recording of contact. These practices identify what has been demonstrated and what the next experiment must test.

## Data and code availability

Each study repository provides its technical manuscript, selected media, evaluation records and access terms. The garment video and directly inspectable result files are linked in the references. [1, 15, 4, 17]

## References

1. [J. H. Lee, “Bimanual spread on 4 December and recording coordinates,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/media/README.md#bimanual-spread-on-4-december-2026)

2. [J. H. Lee, “Garment deployment census and native-speed checkpoint evaluations,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/docs/status_2026-12-06.md)

3. [J. H. Lee, “Cube-stacking transfer experiments and claims audit,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/docs/FINAL_CLAIMS.md)

4. [J. H. Lee, “Spatial-grid grasping evaluation,” project record, 2026.](https://github.com/physical-ai-robot-learning/rebot-cube-grasping/blob/main/results/project2/reeval/grid400/summary.json)

5. [J. H. Lee, “Raw-physics CPU re-evaluation of walking checkpoints,” project record, 2026.](https://github.com/physical-ai-robot-learning/g1-target-walking/blob/main/results/walk_sweep_cpu/walk_sweep.json)

6. [C. Chi et al., “Universal Manipulation Interface: In-the-Wild Robot Teaching Without In-the-Wild Robots,” Robotics: Science and Systems, 2024.](https://umi-gripper.github.io/)

7. [BrikHMP18, “HandUMI,” open-source hand-worn parallel-jaw gripper design, murobotics-ai.](https://github.com/murobotics-ai/handumi-hw)

8. [J. Zheng et al., “X-VLA: Soft-Prompted Transformer as Scalable Cross-Embodiment Vision-Language-Action Model,” arXiv:2510.10274, 2025.](https://arxiv.org/abs/2510.10274)

9. [Y. Chen, Z. Wei, B. Xiao, Z. Zhang and H. Wang, “FoldNet++: A Large-Scale Synthetic Dataset for Robotic T-Shirt Folding and Unfolding,” Conference on Robot Learning, 2026.](https://pku-epic.github.io/FoldNetXX/)

10. [K. Zakka et al., “MuJoCo Playground,” arXiv:2502.08844, 2025.](https://arxiv.org/abs/2502.08844)

11. [J. H. Lee, “Staged grasping methods and hardware observations,” project record, 2026.](https://github.com/physical-ai-robot-learning/rebot-cube-grasping/blob/main/EXPERIMENTS.md)

12. [J. H. Lee, “Audit of G1 navigation, target selection and observations,” project record, 2026.](https://github.com/physical-ai-robot-learning/g1-target-walking/blob/main/docs/claims.md)

13. [J. H. Lee, “Stacking dataset, pose reconstruction and evaluation protocol,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/docs/results.md)

14. [J. H. Lee, “World frame, sensor synchronization and jaw-tip reconstruction,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/docs/pipeline.md)

15. [J. H. Lee, “Held-out evaluation of the 300k-step stacking model,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/results/eval/300000.json)

16. [J. H. Lee, “Extended grasp-enabled simulator evaluation,” project record, 2026.](https://github.com/physical-ai-robot-learning/rebot-cube-grasping/blob/main/results/project2/reeval/staged_e2e/summary.json)

17. [J. H. Lee, “G1 navigation on CPU: seeded episode records,” project record, 2026.](https://github.com/physical-ai-robot-learning/g1-target-walking/blob/main/results/demo_rerun_cpu/episodes.json)
