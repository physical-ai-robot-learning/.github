# When Does a Predicted Robot Action Become Evidence of Task Performance?

Jeong Hwan Lee · Technical report · 20 December 2026

## Abstract

How much of a physical task can be inferred from an accurate predicted action? I examine four robot-learning systems I developed: wearable-to-robot garment manipulation and cube stacking, staged grasping on a single arm, and target-directed humanoid walking. Each case pairs an intermediate measurement with a second observation that can contradict it. A human-to-robot replay can agree within roughly 1 mm across repetitions yet close on the table after the shirt moves. A stationary stacking forecast outranks a learned model on all arms and loses on moving arms. A simulated arm reaches privileged proximity in 292 of 400 placements without activating closure. An early G1 policy moves faster during a fall than the first upright walker. I trace these disagreements to the choice of reference, evaluated population, available sensor signal or reset rule. Auditing 215 archived garment runs identified nine with visible bilateral acquisition and a verified retained spread. A paired offline intervention then changed estimated task phase without changing the reaching jaw's first closure in any of 20 right-hold comparisons.

**Keywords.** Embodied learning · cross-embodiment imitation · contact · evaluation methodology

## Introduction

Consider a policy that sends both grippers away from the center of a table (Fig. 1). The robot can execute that action accurately while holding nothing. Alternatively, both grippers can carry a shirt apart and still release it in a heap. Which observation establishes success depends on whether the scientific question concerns command tracking, acquisition, retention, or the final configuration. An evaluation of any of these outcomes needs an observable event and a defined population of attempts.

![Bimanual spreading by two physical reBot arms](figures/observations.jpg)

**Figure 1.** Bimanual spreading by two physical reBot arms. The interval was selected from recorded deployments. Identifying visible cloth motion and measuring inter-jaw separation establish a local manipulation event. [1, 2]

I used the wearable recording rigs across the first two projects, trained and tested the staged arm controller, and connected a simulated walking policy to a target navigator. This paper returns to those experiment records to ask which control changed the conclusion in each case. It links each reported quantity to an observation that another reader can inspect. The experimental sample stays within each original study: a repeat of a robot trajectory, a held-out human episode, a cube placement or a seeded scene. [3, 4, 5, 6]

## How the wearable demonstrations became robot actions

The garment and stacking projects both start with HandUMI, a wearable implementation of the Universal Manipulation Interface idea. I recorded the quantities shared by the operator and the robot: where each jaw tip goes, how its orientation changes and when it opens. The operator never supplies the reBot joint angles. To turn a demonstration into usable supervision, I had to choose a metric reference for each tool, align it with the robot convention and decide at which stage to invoke inverse kinematics (IK). Fig. 2 shows where the two implementations diverge. [7, 8, 3, 4]

![Two measured routes from wearable demonstrations to robot actions](figures/handumi_pipeline.png)

**Figure 2.** Two measured routes from wearable demonstrations to robot actions. For garments, an external depth view puts both hands in a common frame tied to the robot. For stacking, wrist motion is recovered separately for each hand and converted into either robot joint targets or relative Cartesian targets. Both routes retain a distinct signal for jaw opening. [3, 4, 9]

With cloth, I used a calibrated external camera because the wrist image often lost sight of the tool at grasp time. I first replayed marker-and-depth reference paths on the robot. For the policy dataset I used CoTracker3 on the fixed RGB stream, lifted the tracks with aligned depth, anchored each gripper to visible AprilTags, and used wrist IMU acceleration only inside tracking gaps. That combination preserved pre-IK supervision near contact. [10, 11] For stacking, I converted metric wrist-camera trajectories into tool motion. The early representation resolved that motion into feasible robot joint sequences. A later representation expressed future tool poses relative to the current tool and paired them with jaw opening. Its learning path included adaptation on robot recordings. Consequently the filmed garment replay, the accuracy of a human stacking forecast and the operator-observed robot stack answer three different questions about transfer. [3, 11, 4, 9, 12]

## Comparative design and sources of identification

The evidence follows a chain from a requested action to an effect on the environment. In imitation learning, a person's motion must first be observed, expressed in robot coordinates and converted into a physically admissible command. A policy predicts such commands from observations. A controller executes them, after which a sensor or observer can determine whether the object responded. In locomotion there is no manipulated object, but a command, body trajectory and final target-relative state remain distinct. A broken link can leave the upstream measurement nearly perfect.

**Table I. Evidence across four studies.** Independent sources of evidence available at each transition. The observation unit limits the conclusion that can be drawn from its count.

| Study | Observable boundary | Unit and comparison |
| --- | --- | --- |
| Garment | Human path, commands, encoder kinematics, cloth video | Matched replay or selected physical interval |
| Stacking | Human forecast, robot posture and training curves | Held-out episode, arm forecast or matched training window |
| Single-arm grasping | Search handover, simulator distance and sensor trigger | Episode or equally weighted placement |
| Humanoid navigation | Training return, raw kinematics and settled endpoint | Saved checkpoint or scene trajectory |

We distinguish a fixed-input intervention from a change of population (Table I). Swapping prompts while holding an image fixed tests whether the prediction depends on that prompt. Restricting evaluation to moving arms changes the population being scored and tests what an aggregate conceals. Comparing two controllers on different private hardware sessions does neither unless starting conditions and outcomes can be matched. Likewise a count of control updates gives exposure, but defines a trial count only if an attempt boundary is recorded. [13, 12, 14]

Mandlekar et al. compared offline checkpoint selection with task outcomes in robot imitation and found that validation loss could select weaker policies. We pursue a narrower attribution question: when two measurements disagree, can the record locate the disagreement in tracking, action choice, contact or termination? The conditional evaluations below make that question concrete in four systems with different sensing and control interfaces. [15]

The cases were selected because their underlying measurements were available to the author, not sampled from the broader robotics literature. The reanalyses use previously recorded observations. They introduce no new hardware executions or training replicates. The contribution is a set of checkable within-study comparisons that alter the interpretation of a result, together with experimental designs capable of discriminating among the explanations that survive.

### Establishing whose contribution each comparison tests

The two wearable studies share BrikHMP18’s mechanical HandUMI design (Table II). My work on the rigs included wrist inertial instrumentation, modified mounts and acquisition software. I then made different choices for the tasks: metric visual–inertial reconstruction and robot retargeting for rigid cube stacking, and an external depth reference plus synchronized jaw timing for cloth. The reason for that divergence was empirical. The cube study could test wrist scale against fiducials, while the garment study found that a wrist view often disappeared exactly when the hand approached contact. [8, 4, 3, 11]

On the single arm I trained detector-based stages and changed the termination rules in the simulator to discriminate between approach and grasp readiness. The learning algorithm and simulation stack were existing components. On the G1, the training recipe and robot model were also upstream. I wrote the navigator and matched the observation and control conventions to that recipe. These are distinct integration contributions. Their strongest evidence is a controlled change in what can be observed during execution: enable the downstream grasp rule, or keep the full walking trajectory after a fall. [5, 16, 6, 17]

**Table II. Experimental interventions and upstream components.** Original experimental interventions and the work they build on. The study-specific papers provide implementation details and primary records. [8, 4, 3, 5, 6]

| Study | Existing component | Project-specific contribution |
| --- | --- | --- |
| Garment | HandUMI, visuomotor policy backbones | Fixed-view reconstruction, timing, replay and contact intervention |
| Stacking | HandUMI, MASt3R-SLAM, X-VLA | Synchronized metric capture, robot retargeting and matched transfer controls |
| Grasping | Isaac Lab and distributional actor–critic | Staged detection controller and paired geometric/sensor criteria |
| Walking | MuJoCo Playground G1 joystick and PPO | Navigator, observation reconstruction and raw checkpoint replays |

## Wearable demonstrations and the observability of contact

The two bimanual projects use related handheld or hand-worn grippers, motivated by the Universal Manipulation Interface. The instruments bring the human contact geometry closer to a robot jaw and allow wrist images to follow the demonstration. The underlying HandUMI device is the work of its original designer. The two studies make different choices about how to recover metric action labels. That difference becomes consequential when the gripper view contains almost nothing except the object being held. [7, 8, 3, 4]

In the garment experiments wrist-camera SLAM reached 2–14 mm error on held-out visible-marker frames where tracking worked. Yet it recovered only 19–48% of all frames and as little as 0–38% of marker-hidden frames around a grasp. Connecting restarted segments produced jumps of 40–73 mm. A small residual measured on trackable views can thus coexist with a poor label precisely where the jaw closes. An intervention masked visible reference markers and estimated their locations using a fixed RGB-D view. On identical hidden frames, linear interpolation and fusion gave 102.49 and 15.89 mm on the left (5,791 frames), and 111.67 and 18.86 mm on the right (1,171 frames). Each value weights the within-demonstration medians by frame count. Two held-out takes supply the independent recording units. [18] Hiding a known target creates a reference unavailable in a naturally occluded segment. [11, 3]

![The physical measurement chain in the garment study](figures/acquisition_replay.jpg)

**Figure 3.** The physical measurement chain in the garment study. The first pair shows the instrumented wearable grippers. The second pair aligns the human demonstration with its executed robot replay. Independent measurement is needed at both ends before a discrepancy can be assigned to control. [3, 11]

Why was an independent check necessary? An earlier garment reconstruction passed its internal tests while differing by several centimeters from the jaw position in the external view (Fig. 3). In the stacking corpus, conversely, valid rig measurements could still yield an unusable joint posture. These two failures would look alike in a count of discarded training examples. They imply different experiments: conceal a known 3-D reference to test sensing, or hold the input trajectory fixed while changing the inverse mapping to robot posture. One intervention changes what the estimator can observe. The other changes how the same observation is converted into an action. [11, 19]

In cube stacking, wrist trajectory reconstruction feeds retargeting to a particular pair of arms. Holding the 1,229 candidate segments fixed, an alternative retargeting procedure increased usable segments from 449 to 689. The nearest-neighbor robot-posture distance on the archived comparison fell from 1.494 to 0.272 rad. At the earlier collection stage, 259 of 349 recorded human episodes entered the training or validation split. Relative to the original set of candidates, the retargeting change recovers a net 240 usable segments, or 19.5 percentage points. Such a difference could reflect bringing more examples inside the robot workspace without increasing the precision of the human labels. The segment yield and episode yield use different parents and cannot be multiplied into a collection-to-execution success rate. [19, 20, 21]

These interventions answer complementary questions. The garment comparison identifies accuracy on deliberately hidden reference positions. The stacking comparison identifies compatibility with a robot posture distribution. Neither alone verifies physical contact after execution. A joint experiment could retain every rejected example and score wrist visibility, metric reference error and robot feasibility on common identifiers to learn whether the same contact phases are lost twice.

## When aggregate error changes the selected policy

A motion forecast can score well by persisting at the current pose whenever demonstrations contain long holds. The held-out stacking record contains 798 arm samples, of which 187 pass a movement criterion. At a horizon of 30 steps the learned model's median endpoint error is 5.7 mm over all arms and 39.9 mm on moving arms (Fig. 4). The joint-angle comparison on those same samples reverses the model ranking. For each arm the evaluator averages absolute displacement error over six joints and then takes the median across arms. The medians favor persistence over the full set (0.51° versus 0.97°) and the learned model on moving arms (6.59° versus 8.68°). The position medians and joint-angle means are distinct measurements. The conditional result is difficult because motion was selected explicitly. It answers what happens when an action is needed, while the aggregate describes the recorded mixture of action and waiting. [13]

![Within-study comparison of the median TCP error on all arm samples and the motion-conditioned subset, against the same horizon](figures/motion.png)

**Figure 4.** Within-study comparison of the median TCP error on all arm samples and the motion-conditioned subset, against the same horizon. The two curves share observations, so their separation is descriptive. [13]

A second reversal concerns two garment diffusion checkpoints evaluated on identical starting frames from 48 held-out demonstrations. Moving from epoch 47 to 55 reduces mean position error from 44.26 to 43.62 mm while reducing close-event F1 from 0.490 to 0.467. An optimizer that selects position error would choose epoch 55. One that selects event agreement would choose epoch 47. The 1,882 sampled starts are nested in demonstrations. The archive does not provide a demonstration-blocked uncertainty interval for the 0.64 mm difference. [2]

The mechanisms differ. In stacking the comparator changes rank when the evaluated population changes. In garment manipulation two endpoints on a fixed population favor different choices. Selecting a motion-conditioned endpoint or a contact metric after seeing the results can itself overfit the development set. A prospective comparison should prespecify the motion threshold, event tolerance and primary endpoint, carry along the complementary scores, and resample whole demonstrations where uncertainty is required.

## From a command to a physical manipulation event

Open-loop garment replay permits a three-way comparison between the desired path, forward kinematics of joint commands and forward kinematics of measured joints. Across repeated two-arm executions, agreement was about 1 mm even though left-arm position RMSE against the robotized reference was approximately 29–30 mm. Stable reproduction of a biased path is precisely what permits diagnosis. Moving the shirt before replay caused closures on the table. Another replay caught an edge. Those outcomes give direct evidence that the alignment of object state and planned contact affects this apparatus. [11]

The public December garment interval joins a video to commanded-run telemetry. A T-shirt visibly follows both grippers as their separation grows from 269 to 435 mm. The source is one of 85 deployments on 4 December, included in a five-date census of 215 deployments with transmitted commands. The clip was selected for a clear example of spreading. A later audit screened the full archive using measured joint data. A 100 mm separation gain lasting one second was kinematically possible in 125 runs, absent in the sampled interval in 82, and unassessable in eight single-frame recordings. A retrospective review of candidate intervals confirmed bilateral acquisition and a 100 mm spread held for at least one second in nine distinct runs. Two DiT step labels each had two separate recordings with the event. At step 038055, both holds (8.415 and 3.381 s) had a maximum fixed-camera gap below one second. The four recordings at these two steps were collected on the same day. Initial layouts were not indexed, and later attempts often remained unobserved. For R211, the complete source shows both contacts followed by at least 108.68 mm of additional separation for 4.665 s. Stops, starts and checkpoint selection varied. [18] [1, 2]

**Table III. Physical observations and outcome definitions.** Physical evidence and the unanswered denominator in each manipulation project. [1, 12, 14, 22]

| System | Positive physical observation | What would define a repeatable endpoint? |
| --- | --- | --- |
| Garment DiT | Nine verified acquisitions and retained spreads in the hardware archive | New layouts, release and post-release cloth configuration |
| Stacking policy | Operator observed completed three-cube stacks | Labeled attempts by checkpoint, order and initial layout |
| Single-arm perception–IK | Operator observed a cube lift | Timed closure, clearance and retained hold for each start |

The stacking archive associates 49,431 control cycles with 71 checkpoints (Table III). A cycle cannot be equated with an attempt. The single-arm lookup also distinguishes the observed physical lift under a perception–IK state machine from a learned staged pair measured in simulation. These distinctions preserve affirmative evidence of physical capability without turning a visual or operator observation into a counted comparison. [14, 12, 22]

The released garment clip permits one direct check on the object itself. Counting blue-dominant pixels in each fixed-camera frame, the horizontal distance between their 5th and 95th percentiles grew from 141 to 251 pixels. The sign and the 110-pixel endpoint change were the same at three color cutoffs. This can be recomputed without a robot, model weights or private telemetry. It establishes projected widening during this selected bimanual spread, while acquisition and release lie outside the clip. Compare this with the cube predictor, whose ranking against holding still reversed between all arms and moving arms at every one of 30 saved checkpoints. In both studies the result depends on naming the observable and its sampling unit: an image-space change in one run, or a score on a motion-conditioned set. [23, 1, 24]

## Does the policy act on an estimate of contact?

An estimate of contact is useful to the robot only insofar as the policy can use it. To test that link, I intervened on the estimated probability that the supporting jaw held cloth. For each hand I used four recorded human demonstrations and five diffusion seeds per scene. At Joint11 epoch 6 I held the images, joint state, jaw observations, other hand's estimate and initial noise fixed within each pair. I set the supporting hand's estimate to 0.01 and 0.99 in separate forecasts and retained an unmodified run as a reference. Each prediction lasted 32 steps at 20 Hz.

With the right hand supporting the shirt, the mean probability assigned to the two-hand phase rose from 56.1% to 62.4%. Its unmodified value was 60.2%. The reaching hand's predicted path changed by a mean of 2.42 mm. Yet the first closure of the left jaw stayed the same in all 20 pairs, including nine in which the jaw never closed. When the hands exchanged roles, the first closure changed in three pairs. The total number of forecasts satisfying the joint timing criterion remained unchanged for each direction (Table IV).

**Table IV. Effect of changing the supporting hand's contact estimate.** Four scenes per direction, five paired samples per scene. The holding jaw must stay closed, and the reaching jaw must close within four steps of the demonstrated closure and remain closed. A normalized opening of 0.30 or less counts as closed. Measurements concern predictions on recorded inputs.

| Measurement | Right holds | Left holds |
|---|---:|---:|
| First closure changed | 0/20 | 3/20 |
| Mean displacement of reaching tip | 2.42 mm | 5.40 mm |
| Timing passes at 0.01 | 1/20 | 15/20 |
| Timing passes without intervention | 1/20 | 15/20 |
| Timing passes at 0.99 | 1/20 | 15/20 |

This probe and the stationary baseline in stacking reveal two different aggregation problems. A model can change the timing on individual examples without changing a total. A change in which examples receive weight can also reverse a checkpoint comparison. I examined the second issue by reviewing 222 candidate transitions across 48 held-out wearable demonstrations. After excluding empty or uncertain supporting grasps, short windows and invalid trajectories, 89 left-hold and four right-hold windows remained. Equal weighting of the two directional rates gives one right-hold example the same influence as 22.25 left-hold examples.

At Joint13 epoch 6, the fixed-seed forecast passed in 61 of 89 left-hold cases and none of the four right-hold cases. Pooling those windows gives 65.6%. Averaging the two directional rates gives 34.3%. The two numbers answer different questions. The pooled rate describes the observed mix of windows. The second asks how often the command criterion would be met under equal weighting of the observed directions. Both estimates depend on the four right-hold examples. Repeating diffusion sampling leaves that constraint intact.

I also examined whether the construction of training targets excluded useful motion. In a separate set of 49 right-hold regrasp candidates from an earlier collection, I solved bimanual inverse kinematics in both temporal directions. I retained a continuous segment from a single traversal for each usable example. Seventeen full windows yielded 544 action targets. Twelve partial windows provided 259 more after masking the remaining steps. Twenty windows had no usable paired action trajectory. These 803 targets count training time steps. [31] A hardware comparison on reserved layouts would be needed to learn whether this coverage improves regrasping.

The contact intervention leaves the images available to the model and changes a single internal signal. A camera motion can change the visibility of an edge, the estimated approach pose and the disturbance to the object together. A follow-up test would randomize a new wrist view before the second approach, retain the same time budget and score both the change in command and the subsequent retention of cloth.

## Decisions made with privileged or incomplete information

The staged grasping controller hands over from search to approach, optionally reaches a distance condition available in simulation, then needs a visible sensor conjunction to activate closure. In a grid of 400 distinct placements, 394 episodes entered approach and 292 reached privileged proximity. There were 102 search-only episodes and six without a handover. None triggered closure. In a second protocol, termination on proximity was disabled to permit grasp and lift to proceed; 84 of 86 entered approach and none triggered. Observing zero lifts after zero activations leaves conditional lift ability unidentified. [25, 16, 5]

![Furthest measured stage at each placement on the single-arm simulation grid](figures/spatial.png)

**Figure 5.** Furthest measured stage at each placement on the single-arm simulation grid. The high-y band had 99 handovers but only ten privileged reaches in 100 cases. The axes refer to the stored simulation coordinates. [25]

In the repeated 86-placement benchmark the published episode-weighted reach fraction is 141/160, or 88.1%. Giving each placement equal weight yields 81.4%. The choice determines whether a commonly revisited cell contributes more evidence to the reported population. On the uniform 400-cell grid, the four equal-size y bands have 98, 97, 87 and ten reach events (Fig. 5). Explanations involving wrist orientation, arm geometry or detector thresholds remain compatible with these binary data. Per-frame residuals would make those explanations distinguishable. [26, 25]

In navigation, the converse issue occurs: the goal position is available from simulator state and the reported behavior tests control given that information. Of sixteen checkpoints evaluated without auto-reset, an early falling policy averages 0.412 m/s while the first stable one averages 0.323 m/s. Speed alone selects the wrong one for an upright-walking objective. Among the three seeded navigation endpoints, two lie within 0.50 m, while all three lie within 0.55 m. Rescoring fixed endpoints measures reporting sensitivity. Commanding the robot to stop at a new radius would require new trajectories. [17, 27, 28]

### Two negative controls with a positive readout

The garment rig offers an unusually direct test of a contact estimator. When the robot closed an empty jaw, a classifier trained on human grippers assigned probabilities of 0.97 and 0.94 to the held state on the two sides. Nothing was present to be held. A detector can therefore respond consistently to jaw appearance while failing to measure the interaction that gave the label its name. Empty jaws provide a physical negative control that can be recorded on the same camera and lighting setup as the manipulation. [29]

The single-arm study illustrates the complementary direction of disagreement. An object was geometrically close in 292 simulated episodes and the trigger based on observable signals stayed negative. The privileged simulator distance helps identify the stage at which the signals diverge, while the empty-jaw experiment establishes that a high contact score can occur in the absence of an object. These results do not estimate a common false-positive or false-negative rate. They motivate logging positive and negative physical states on each embodiment before using a sensor score as a task endpoint. [25, 16]

For a paired physical trial, the unit should be one starting configuration recorded before dispatch of the first command. Each checkpoint should see a matched distribution of starting layouts, with every termination retained. Logging only episodes with a handover would answer a different conditional question and could favor the model that declines difficult attempts. One can report both the proportion reaching each stage and the fraction completing the task from all starts. The existing archives support some of the former quantities and identify exactly where new annotations would be required for the latter. [2, 26, 25]

## Comparing optimization, execution and external validity

The human-pretrained stacking model illustrates how a legitimate advantage can be specific to the part of the learning curve being measured. With thirty robot demonstrations, the 300k human initialization has a training-loss ratio of 0.493 relative to scratch in the 1k–5k update window. The ratio becomes 0.998 in the 250k–300k window. Holding the robot data and time window fixed identifies an early optimization difference within those runs. One seed per condition, rounded training losses and absent matched physical outcomes prevent extrapolation to trial-level gains. [30, 12]

The garment adaptation study presents a different trade-off. On a panel of twenty demonstrations selected for positive sustained bilateral lift motion, predicted agreement rises from four to thirteen between epochs 8 and 11. Between epochs 8 and 10, right-jaw mean delay falls from 635 to 237 ms, while both fingertip errors increase. Selection on positive examples removes the negative cases needed to estimate false lifts. A predicted closed jaw and rising fingertips supply no direct measurement that cloth remained between those jaws. Video and the positive-motion panel therefore measure different parts of the contact hypothesis. [2, 1]

**Table V. Proposed controlled comparisons.** Proposed matched tests with outcomes that could contradict the motivating explanation. None of the comparisons in this table is reported as completed.

| Hypothesis | Matched intervention | Outcome that would weaken it |
| --- | --- | --- |
| Human initialization improves task transfer | Hold robot layouts and trial counts fixed across initializations | Early training lead with equal physical completion |
| Jaw timing limits spreading | Vary timing with layout and spatial policy fixed | Event timing improves while bilateral retention stays unchanged |
| Approach is blocked by one sensor gate | Rescore stored residuals, then vary that gate alone | No recovered eligible grasps in the affected region |
| Turning exposes an observation error | Replay common poses at multiple headings | Normalized inputs agree across controlled rotations |

A common comparison unit is essential within each row (Table V). Between rows it would be misleading to combine a training-loss ratio, a grid reach percentage and a three-scene endpoint count. Their value as a set lies in how different interventions resolve distinct ambiguities, including the possibility of finding that the favored explanation is wrong.

### A prospective test that distinguishes failure before and after closure

Of the four systems, garment spreading offers a direct opportunity to connect a measured correction to an object-level outcome. A paired trial could compare two prespecified jaw schedules while holding the spatial action policy, cameras, checkpoint and rate of replanning fixed. Blocks would be defined by garment and layout, with condition order randomized within each block. Separate recordings of both grippers and the fixed-camera view would identify the first contact, bilateral retention during separation, and cloth coverage after release. Since one attempted spread changes the garment, the reset procedure should also be recorded and the initial layouts compared before dispatch.

The predicted signatures differ. If timing is the limiting factor, a schedule change should affect acquisition or retention before it affects post-release coverage. If the underlying error is spatial, the signed jaw-to-target discrepancy at closure may persist under both schedules. If release is the weak stage, bilateral retention can improve without changing the final garment area. Coding these outcomes for every transmitted attempt would allow the evidence to contradict the preferred explanation. The present work supplies timing estimates and a filmed interval. The paired trial described here remains prospective. [29, 1, 2]

## Discussion and conclusions

Across these cases, disagreements between metrics are experimentally informative. In stacking a stationary baseline reveals how often an aggregate rewards doing little. In garment replay high repeatability alongside persistent left-arm error points to reproducible geometric bias. In single-arm grasping a high handover fraction coexists with a localized deficit in privileged reach and a global deficit in sensor readiness. In walking the raw trajectory records a fall that positive forward speed would otherwise conceal. Each comparison specifies a smaller, testable problem than an overall claim that a policy works or fails. [13, 11, 25, 17]

The strongest next physical design would reserve matched initial layouts before checkpoint selection and retain every attempt from command transmission to outcome. For bimanual tasks, the identification of each jaw and the time of acquisition, separation, release and recovery can be scored from synchronized views and telemetry. For navigation, factorial variation of initial range, bearing and checkpoint would test whether straight-line tracking rank predicts target arrival. Independent training seeds and independently drawn physical layouts address distinct sources of uncertainty. Reporting one as a substitute for the other would make the resulting interval difficult to interpret.

The evidence remains bounded by a single author's collection and engineering choices, selected footage, limited hardware annotations and mostly single-seed training. The proposed comparisons have not been run. Four types of artifact permit stronger inference: episode-disjoint manifests, aligned reference and command traces, raw trajectories that retain failures, and rules stating which states were observable during execution. The substantive conclusion is that a claim about task performance becomes defensible when a record connects the predicted action to the specific retained effect on the object or body that the claim names.

## Data and code availability

This comparative article uses the four project archives in the Physical AI Robot Learning organization. The references link to the filmed interval, manifests, per-episode records, training comparisons and complete motion sweep underlying the reanalysis. [1, 20, 13, 30, 26, 25, 17, 27]

## References

1. [J. H. Lee, “Bimanual spread on 4 December and recording coordinates,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/media/README.md#bimanual-spread-on-4-december-2026)

2. [J. H. Lee, “Garment deployment census and native-speed checkpoint evaluations,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/docs/status_2026-12-06.md)

3. [J. H. Lee, “World frame, sensor synchronization and jaw-tip reconstruction,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/docs/pipeline.md)

4. [J. H. Lee, “Stacking dataset, pose reconstruction and evaluation protocol,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/docs/results.md)

5. [J. H. Lee, “S4 training and evaluation protocols,” project record, 2026.](https://github.com/physical-ai-robot-learning/rebot-cube-grasping/blob/main/results/project2/README.md)

6. [J. H. Lee, “G1 locomotion and navigation engineering record,” project record, 2026.](https://github.com/physical-ai-robot-learning/g1-target-walking/blob/main/report/archive/report.md)

7. [C. Chi et al., “Universal Manipulation Interface: In-the-Wild Robot Teaching Without In-the-Wild Robots,” Robotics: Science and Systems, 2024.](https://umi-gripper.github.io/)

8. [BrikHMP18, “HandUMI,” open-source hand-worn parallel-jaw gripper design, murobotics-ai.](https://github.com/murobotics-ai/handumi-hw)

9. [J. H. Lee, “Cartesian stacking export: sensor frames, action contract and integrity checks,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/docs/cart20/SPEC_STATUS_2026-10-01.md)

10. [J. H. Lee, “Trajectory-source comparison and implementation history,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/docs/history.md)

11. [J. H. Lee, “Garment trajectory replay and policy results,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/docs/results.md)

12. [J. H. Lee, “Cube-stacking transfer experiments and claims audit,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/docs/FINAL_CLAIMS.md)

13. [J. H. Lee, “Held-out evaluation of the 300k-step stacking model,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/results/eval/300000.json)

14. [J. H. Lee, “Control cycles on hardware by stacking checkpoint,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/results/v3/hardware_cycles_by_ckpt.csv)

15. [A. Mandlekar et al., “What Matters in Learning from Offline Human Demonstrations for Robot Manipulation,” CoRL 2021, PMLR 164, 2022.](https://proceedings.mlr.press/v164/mandlekar22a.html)

16. [J. H. Lee, “Extended grasp-enabled simulator evaluation,” project record, 2026.](https://github.com/physical-ai-robot-learning/rebot-cube-grasping/blob/main/results/project2/reeval/staged_e2e/summary.json)

17. [J. H. Lee, “Raw-physics CPU re-evaluation of walking checkpoints,” project record, 2026.](https://github.com/physical-ai-robot-learning/g1-target-walking/blob/main/results/walk_sweep_cpu/walk_sweep.json)

18. [J. H. Lee, “Archived physical outcomes and matched hidden-marker measurements,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/report/evidence/README.md)

19. [J. H. Lee, “Held-out robot posture comparison under alternate retargeting,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/results/retarget_v2/compare_R30_heldout.json)

20. [J. H. Lee, “Wearable stacking episode manifest with collection and split labels,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/results/episode_manifest.csv)

21. [J. H. Lee, “Episode-disjoint training and evaluation split,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/results/split_index.json)

22. [J. H. Lee, “Staged grasping methods and hardware observations,” project record, 2026.](https://github.com/physical-ai-robot-learning/rebot-cube-grasping/blob/main/EXPERIMENTS.md)

23. [J. H. Lee, “Pixel-width analysis of the released dual-arm spread clip,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/report/measure_spread.py)

24. [J. H. Lee, “Python script reproducing numerical comparisons from the public records,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/report/reproduce_tables.py)

25. [J. H. Lee, “Per-episode records for all four hundred grid placements,” project record, 2026.](https://github.com/physical-ai-robot-learning/rebot-cube-grasping/blob/main/results/project2/reeval/grid400/episodes.csv)

26. [J. H. Lee, “Per-episode records for the repeated 86-placement benchmark,” project record, 2026.](https://github.com/physical-ai-robot-learning/rebot-cube-grasping/blob/main/results/project2/reeval/bench86/episodes.csv)

27. [J. H. Lee, “G1 navigation on CPU: seeded episode records,” project record, 2026.](https://github.com/physical-ai-robot-learning/g1-target-walking/blob/main/results/demo_rerun_cpu/episodes.json)

28. [J. H. Lee, “Audit of G1 navigation, target selection and observations,” project record, 2026.](https://github.com/physical-ai-robot-learning/g1-target-walking/blob/main/docs/claims.md)

29. [J. H. Lee, “Garment deployment and timing adjustments, 12 November,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/docs/status_2026-11-12.md)

30. [J. H. Lee, “Matched training windows on 30 robot episodes,” project record, 2026.](https://github.com/physical-ai-robot-learning/egocentric-cube-stacking/blob/main/results/v4/r30_ablation_summary.json)

31. [J. H. Lee, “Contact intervention, directional scores and regrasp trajectory coverage,” 20 December 2026.](https://github.com/physical-ai-robot-learning/egocentric-garment-manipulation/blob/main/report/evidence/contact/README.md)
