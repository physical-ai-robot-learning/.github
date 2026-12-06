# When Does a Predicted Robot Action Become Evidence of Task Performance?

Jeong Hwan Lee · Technical report · 6 December 2026

## Abstract

A trajectory forecast, an approach to an object and a successful contact are often measured at different points in a robot-learning system. This comparative study examines where those measurements disagree in four projects: bimanual garment spreading, instructed cube stacking, staged single-arm grasping and humanoid navigation. We reconstruct changes in model ranking, sampling weights and endpoint criteria from archived experiments. A stationary forecast reverses its ranking against a learned stacking model when evaluation is restricted to motion. Reweighting the same grasping benchmark by placement changes the geometric reach estimate from 88.1% to 81.4%. A falling humanoid checkpoint moves faster than the first upright walker. A physical garment recording provides a contrasting positive example in which jaw telemetry and cloth motion can be inspected together. These cases motivate explicit tests of geometry, execution and retained physical effects.

**Keywords.** Embodied learning · cross-embodiment imitation · contact · evaluation methodology

## Introduction

Consider a policy that sends both grippers away from the center of a table. The robot can execute that action accurately while holding nothing. Alternatively, both grippers can carry a shirt apart and still release it in a heap. Which observation establishes success depends on whether the scientific question concerns command tracking, acquisition, retention, or the final configuration. A reviewer should be able to identify the measured event without inferring it from the name of the task.

![Bimanual spreading by two physical reBot arms](figures/observations.jpg)

**Figure 1.** Bimanual spreading by two physical reBot arms. The interval was selected from recorded deployments. Identifying visible cloth motion and measuring inter-jaw separation establish a local manipulation event. [1, 2]

This paper asks when a surrogate measurement preserves an ordering or a claim about the target behavior. The projects offer different access to object state and different opportunities to intervene. We use their records as comparative cases and examine the transitions for which both sides can be measured. Their outcomes, units and levels of physical validation differ. Each comparison below is made within a study before its methodological implication is considered across studies.

## Comparative design and sources of identification

The evidence follows a chain from a requested action to an effect on the environment. In imitation learning, a person's motion must first be observed, expressed in robot coordinates and converted into a physically admissible command. A policy predicts such commands from observations. A controller executes them, after which a sensor or observer can determine whether the object responded. In locomotion there is no manipulated object, but a command, body trajectory and final target-relative state remain distinct. A broken link can leave the upstream measurement nearly perfect.

**Table 1.** Independent sources of evidence available at each transition. The observation unit limits the conclusion that can be drawn from its count.

| Study | Observable boundary | Unit and comparison |
| --- | --- | --- |
| Garment | Human path, commands, encoder kinematics, cloth video | Matched replay or selected physical interval |
| Stacking | Human forecast, robot posture and training curves | Held-out episode, arm forecast or matched training window |
| Single-arm grasping | Search handover, simulator distance and sensor trigger | Episode or equally weighted placement |
| Humanoid navigation | Training return, raw kinematics and settled endpoint | Saved checkpoint or scene trajectory |

We distinguish a fixed-input intervention from a change of population. Swapping prompts while holding an image fixed tests whether the prediction depends on that prompt. Restricting evaluation to moving arms changes the population being scored and tests what an aggregate conceals. Comparing two controllers on different private hardware sessions does neither unless starting conditions and outcomes can be matched. Likewise a count of control updates gives exposure, but defines a trial count only if an attempt boundary is recorded. [3, 4, 5]

Mandlekar et al. compared offline checkpoint selection with task outcomes in robot imitation and found that validation loss could select weaker policies. We pursue a narrower attribution question: when two measurements disagree, can the record locate the disagreement in tracking, action choice, contact or termination? The conditional evaluations below make that question concrete in four systems with different sensing and control interfaces. [6]

The cases were selected because their underlying measurements were available to the author, not sampled from the broader robotics literature. The reanalyses use previously recorded observations. They introduce no new hardware executions or training replicates. The contribution is a set of checkable within-study comparisons that alter the interpretation of a result, together with experimental designs capable of discriminating among the explanations that survive.

## Wearable demonstrations and the observability of contact

The two bimanual projects use related handheld or hand-worn grippers, motivated by the Universal Manipulation Interface. The instruments bring the human contact geometry closer to a robot jaw and allow wrist images to follow the demonstration. The underlying HandUMI device is the work of its original designer. The two studies make different choices about how to recover metric action labels. That difference becomes consequential when the gripper view contains almost nothing except the object being held. [7, 8, 9, 10]

In the garment experiments wrist-camera SLAM reached 2–14 mm error on held-out visible-marker frames where tracking worked. Yet it recovered only 19–48% of all frames and as little as 0–38% of marker-hidden frames around a grasp. Connecting restarted segments produced jumps of 40–73 mm. A small residual measured on trackable views can thus coexist with a poor label precisely where the jaw closes. An intervention masked visible reference markers and estimated their locations using a fixed RGB-D view. Against the concealed reference, point tracking reduced median position error from about 42 mm for interpolation to 16–19 mm. Hiding a known target creates a reference unavailable in a naturally occluded segment. [11, 9]

In cube stacking, wrist trajectory reconstruction feeds retargeting to a particular pair of arms. Holding the 1,229 candidate segments fixed, an alternative retargeting procedure increased usable segments from 449 to 689. The nearest-neighbor robot-posture distance on the archived comparison fell from 1.494 to 0.272 rad. At the earlier collection stage, 259 of 349 recorded human episodes entered the training or validation split. Relative to the original set of candidates, the retargeting change recovers a net 240 usable segments, or 19.5 percentage points. Such a difference could reflect bringing more examples inside the robot workspace without increasing the precision of the human labels. The segment yield and episode yield use different parents and cannot be multiplied into a collection-to-execution success rate. [12, 13, 14]

These interventions answer complementary questions. The garment comparison identifies accuracy on deliberately hidden reference positions. The stacking comparison identifies compatibility with a robot posture distribution. Neither alone verifies physical contact after execution. A joint experiment could retain every rejected example and score wrist visibility, metric reference error and robot feasibility on common identifiers to learn whether the same contact phases are lost twice.

## When aggregate error changes the selected policy

A motion forecast can score well by persisting at the current pose whenever demonstrations contain long holds. The held-out stacking record contains 798 arm samples, of which 187 pass a movement criterion. At a horizon of 30 steps the learned model's median endpoint error is 5.7 mm over all arms and 39.9 mm on moving arms. The joint-angle comparison on those same samples reverses the model ranking. On all arms, persistence has 0.51° mean absolute error and the model 0.97°. On moving arms, persistence has 8.68° and the model 6.59°. The position medians and joint-angle means are distinct measurements. The conditional result is difficult because motion was selected explicitly. It answers what happens when an action is needed, while the aggregate describes the recorded mixture of action and waiting. [3]

![Within-study comparison of the median TCP error on all arm samples and the motion-conditioned subset, against the same horizon](figures/motion.png)

**Figure 2.** Within-study comparison of the median TCP error on all arm samples and the motion-conditioned subset, against the same horizon. The two curves share observations, so their separation is descriptive. [3]

A second reversal concerns two garment diffusion checkpoints evaluated on identical starting frames from 48 held-out demonstrations. Moving from epoch 47 to 55 reduces mean position error from 44.26 to 43.62 mm while reducing close-event F1 from 0.490 to 0.467. An optimizer that selects position error would choose epoch 55. One that selects event agreement would choose epoch 47. The 1,882 sampled starts are nested in demonstrations. The archive does not provide a demonstration-blocked uncertainty interval for the 0.64 mm difference. [2]

The mechanisms differ. In stacking the comparator changes rank when the evaluated population changes. In garment manipulation two endpoints on a fixed population favor different choices. Selecting a motion-conditioned endpoint or a contact metric after seeing the results can itself overfit the development set. A prospective comparison should prespecify the motion threshold, event tolerance and primary endpoint, carry along the complementary scores, and resample whole demonstrations where uncertainty is required.

## From a command to a physical manipulation event

Open-loop garment replay permits a three-way comparison between the desired path, forward kinematics of joint commands and forward kinematics of measured joints. Across repeated two-arm executions, agreement was about 1 mm even though left-arm position RMSE against the robotized reference was approximately 29–30 mm. Stable reproduction of a biased path is precisely what permits diagnosis. Moving the shirt before replay caused closures on the table. Another replay caught an edge. Those outcomes give direct evidence that the alignment of object state and planned contact affects this apparatus. [11]

The public December garment interval joins a video to commanded-run telemetry. A T-shirt visibly follows both grippers as their separation grows from 269 to 435 mm. The source is one of 85 deployments on 4 December, included in a five-date census of 215 deployments with transmitted commands. The clip was selected for a clear example of spreading. Stops and initial conditions varied, and full outcomes were not labeled for the census. Dividing one by 85, or by 215, would convert the act of selecting a video into an estimate of robot reliability. [1, 2]

**Table 2.** Physical evidence and the unanswered denominator in each manipulation project. [1, 4, 5, 15]

| System | Positive physical observation | What would define a repeatable endpoint? |
| --- | --- | --- |
| Garment DiT | Fabric retained while jaws separate in a selected clip | All starts, releases and post-release cloth configurations |
| Stacking policy | Operator observed completed three-cube stacks | Labeled attempts by checkpoint, order and initial layout |
| Single-arm perception–IK | Operator observed a cube lift | Timed closure, clearance and retained hold for each start |

The stacking archive associates 49,431 control cycles with 71 checkpoints. A cycle cannot be equated with an attempt. The single-arm lookup also distinguishes the observed physical lift under a perception–IK state machine from a learned staged pair measured in simulation. These distinctions preserve affirmative evidence of physical capability without turning a visual or operator observation into a counted comparison. [5, 4, 15]

## Decisions made with privileged or incomplete information

The staged grasping controller hands over from search to approach, optionally reaches a distance condition available in simulation, then needs a visible sensor conjunction to activate closure. In a grid of 400 distinct placements, 394 episodes entered approach and 292 reached privileged proximity. There were 102 search-only episodes and six without a handover. None triggered closure. In a second protocol, termination on proximity was disabled to permit grasp and lift to proceed; 84 of 86 entered approach and none triggered. Observing zero lifts after zero activations leaves conditional lift ability unidentified. [16, 17, 18]

![Furthest measured stage at each placement on the single-arm simulation grid](figures/spatial.png)

**Figure 3.** Furthest measured stage at each placement on the single-arm simulation grid. The high-y band had 99 handovers but only ten privileged reaches in 100 cases. The axes refer to the stored simulation coordinates. [16]

In the repeated 86-placement benchmark the published episode-weighted reach fraction is 141/160, or 88.1%. Giving each placement equal weight yields 81.4%. The choice determines whether a commonly revisited cell contributes more evidence to the reported population. On the uniform 400-cell grid, the four equal-size y bands have 98, 97, 87 and ten reach events. Explanations involving wrist orientation, arm geometry or detector thresholds remain compatible with these binary data. Per-frame residuals would make those explanations distinguishable. [19, 16]

In navigation, the converse issue occurs: the goal position is available from simulator state and the reported behavior tests control given that information. Of sixteen checkpoints evaluated without auto-reset, an early falling policy averages 0.412 m/s while the first stable one averages 0.323 m/s. Speed alone selects the wrong one for an upright-walking objective. Among the three seeded navigation endpoints, two lie within 0.50 m, while all three lie within 0.55 m. Rescoring fixed endpoints measures reporting sensitivity. Commanding the robot to stop at a new radius would require new trajectories. [20, 21, 22]

## Comparing optimization, execution and external validity

The human-pretrained stacking model illustrates how a legitimate advantage can be specific to the part of the learning curve being measured. With thirty robot demonstrations, the 300k human initialization has a training-loss ratio of 0.493 relative to scratch in the 1k–5k update window. The ratio becomes 0.998 in the 250k–300k window. Holding the robot data and time window fixed identifies an early optimization difference within those runs. One seed per condition, rounded training losses and absent matched physical outcomes prevent extrapolation to trial-level gains. [23, 4]

The garment adaptation study presents a different trade-off. On a panel of twenty demonstrations selected for positive sustained bilateral lift motion, predicted agreement rises from four to thirteen between epochs 8 and 11. Between epochs 8 and 10, right-jaw mean delay falls from 635 to 237 ms, while both fingertip errors increase. Selection on positive examples removes the negative cases needed to estimate false lifts. A predicted closed jaw and rising fingertips supply no direct measurement that cloth remained between those jaws. Video and the positive-motion panel therefore measure different parts of the contact hypothesis. [2, 1]

**Table 3.** Proposed matched tests with outcomes that could contradict the motivating explanation. None of the comparisons in this table is reported as completed.

| Hypothesis | Matched intervention | Outcome that would weaken it |
| --- | --- | --- |
| Human initialization improves task transfer | Hold robot layouts and trial counts fixed across initializations | Early training lead with equal physical completion |
| Jaw timing limits spreading | Vary timing with layout and spatial policy fixed | Event timing improves while bilateral retention stays unchanged |
| Approach is blocked by one sensor gate | Rescore stored residuals, then vary that gate alone | No recovered eligible grasps in the affected region |
| Turning exposes an observation error | Replay common poses at multiple headings | Normalized inputs agree across controlled rotations |

A common comparison unit is essential within each row. Between rows it would be misleading to combine a training-loss ratio, a grid reach percentage and a three-scene endpoint count. Their value as a set lies in how different interventions resolve distinct ambiguities, including the possibility of finding that the favored explanation is wrong.

## Discussion and conclusions

Across these cases, disagreements between metrics are experimentally informative. In stacking a stationary baseline reveals how often an aggregate rewards doing little. In garment replay high repeatability alongside persistent left-arm error points to reproducible geometric bias. In single-arm grasping a high handover fraction coexists with a localized deficit in privileged reach and a global deficit in sensor readiness. In walking the raw trajectory records a fall that positive forward speed would otherwise conceal. Each comparison specifies a smaller, testable problem than an overall claim that a policy works or fails. [3, 11, 16, 20]

The strongest next physical design would reserve matched initial layouts before checkpoint selection and retain every attempt from command transmission to outcome. For bimanual tasks, the identification of each jaw and the time of acquisition, separation, release and recovery can be scored from synchronized views and telemetry. For navigation, factorial variation of initial range, bearing and checkpoint would test whether straight-line tracking rank predicts target arrival. Independent training seeds and independently drawn physical layouts address distinct sources of uncertainty. Reporting one as a substitute for the other would make the resulting interval difficult to interpret.

The evidence remains bounded by a single author's collection and engineering choices, selected footage, limited hardware annotations and mostly single-seed training. The proposed comparisons have not been run. Four types of artifact permit stronger inference: episode-disjoint manifests, aligned reference and command traces, raw trajectories that retain failures, and rules stating which states were observable during execution. The substantive conclusion is that a claim about task performance becomes defensible when a record connects the predicted action to the specific retained effect on the object or body that the claim names.

### Data and code availability

This comparative article uses the four project archives in the Physical AI Robot Learning organization. The references link to the filmed interval, manifests, per-episode records, training comparisons and complete motion sweep underlying the reanalysis. [1, 13, 3, 23, 19, 16, 20, 21]

## References

1. [J. H. Lee, “Bimanual spread on 4 December and recording coordinates,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/media/README.md#bimanual-spread-on-4-december-2026)

2. [J. H. Lee, “Garment deployment census and native-speed checkpoint evaluations,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/docs/status_2026-12-06.md)

3. [J. H. Lee, “Held-out evaluation of the 300k-step stacking model,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/results/eval/300000.json)

4. [J. H. Lee, “Cube-stacking transfer experiments and claims audit,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/docs/FINAL_CLAIMS.md)

5. [J. H. Lee, “Control cycles on hardware by stacking checkpoint,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/results/v3/hardware_cycles_by_ckpt.csv)

6. [A. Mandlekar et al., “What Matters in Learning from Offline Human Demonstrations for Robot Manipulation,” CoRL 2021, PMLR 164, 2022.](https://proceedings.mlr.press/v164/mandlekar22a.html)

7. [C. Chi et al., “Universal Manipulation Interface: In-the-Wild Robot Teaching Without In-the-Wild Robots,” Robotics: Science and Systems, 2024.](https://umi-gripper.github.io/)

8. [BrikHMP18, “HandUMI,” open-source hand-worn parallel-jaw gripper design, murobotics-ai.](https://github.com/murobotics-ai/handumi-hw)

9. [J. H. Lee, “World frame, sensor synchronization and jaw-tip reconstruction,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/docs/pipeline.md)

10. [J. H. Lee, “Stacking dataset, pose reconstruction and evaluation protocol,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/docs/results.md)

11. [J. H. Lee, “Garment trajectory replay and policy results,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/docs/results.md)

12. [J. H. Lee, “Held-out robot posture comparison under alternate retargeting,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/results/retarget_v2/compare_R30_heldout.json)

13. [J. H. Lee, “Wearable stacking episode manifest with collection and split labels,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/results/episode_manifest.csv)

14. [J. H. Lee, “Episode-disjoint training and evaluation split,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/results/split_index.json)

15. [J. H. Lee, “Staged grasping methods and hardware observations,” project record, 2026.](https://github.com/physical-ai-robot-learning/rebot-cube-grasping/blob/main/EXPERIMENTS.md)

16. [J. H. Lee, “Per-episode records for all four hundred grid placements,” project record, 2026.](https://github.com/physical-ai-robot-learning/rebot-cube-grasping/blob/main/results/project2/reeval/grid400/episodes.csv)

17. [J. H. Lee, “Extended grasp-enabled simulator evaluation,” project record, 2026.](https://github.com/physical-ai-robot-learning/rebot-cube-grasping/blob/main/results/project2/reeval/staged_e2e/summary.json)

18. [J. H. Lee, “S4 training and evaluation protocols,” project record, 2026.](https://github.com/physical-ai-robot-learning/rebot-cube-grasping/blob/main/results/project2/README.md)

19. [J. H. Lee, “Per-episode records for the repeated 86-placement benchmark,” project record, 2026.](https://github.com/physical-ai-robot-learning/rebot-cube-grasping/blob/main/results/project2/reeval/bench86/episodes.csv)

20. [J. H. Lee, “Raw-physics CPU re-evaluation of walking checkpoints,” project record, 2026.](https://github.com/physical-ai-robot-learning/g1-target-walking/blob/main/results/walk_sweep_cpu/walk_sweep.json)

21. [J. H. Lee, “G1 navigation on CPU: seeded episode records,” project record, 2026.](https://github.com/physical-ai-robot-learning/g1-target-walking/blob/main/results/demo_rerun_cpu/episodes.json)

22. [J. H. Lee, “Audit of G1 navigation, target selection and observations,” project record, 2026.](https://github.com/physical-ai-robot-learning/g1-target-walking/blob/main/docs/claims.md)

23. [J. H. Lee, “Matched training windows on 30 robot episodes,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/results/v4/r30_ablation_summary.json)
