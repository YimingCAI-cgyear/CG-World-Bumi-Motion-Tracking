# Experiment on the Effect of BUMI Proprietary Motion-Capture Data Scale on Motion Tracking

*[中文版](BUMI_evaluation_report_zh.md)*

- **Project:** Noetix BUMI / SuperMimic / MuJoCo / Isaac Lab
- **Robot DOF:** 21 DOF

---

> **Report note:** All experimental results presented in this report come from closed-loop policy evaluation in a physics simulation environment, i.e., a trained motion control policy drives the robot to execute reference motions, rather than directly replaying reference joint states. Real-robot deployment and related validation are currently in progress.

## 1. Objective

This experiment aims to evaluate the effect of proprietary motion-capture data of different scales on the full-body motion tracking capability of the BUMI robot, and to analyze the relationship between training data scale and robot motion control performance.

It focuses on the following questions:

1. **Usability of small-scale data:** Can a motion control policy with basic motion tracking capability be obtained by training on only 40 motion-capture motions?
2. **Training effectiveness of medium-scale data:** Can expanding the training data to 1,000 motions further improve motion tracking accuracy and full-motion execution capability?
3. **Performance of full data:** After training on the complete 6,314 retargeted motion data, can the model improve its tracking capability on proprietary dances and external reference motions?
4. **Relationship among different metrics:** As training data scale changes, do motion completion rate, joint pose error, global position error, and normalized cumulative return show consistent trends?

By comparing the closed-loop tracking results of models trained with different data scales on unified reference motions, the effect of training data scale and data distribution on robot motion control performance is analyzed.

## 2. Models and Training Data

### 2.1 Model Groups

This experiment sets up three model groups, trained on 40, 1,000, and 6,314 proprietary motion-capture motions, respectively.

| Model group | Number of training motions | Data source | Checkpoint iteration |
|---|---:|---|---:|
| Small-scale model | 40 | Subset of the company's proprietary animation and performance mocap data | 40K |
| Medium-scale model | 1,000 | Subset of the company's proprietary animation and performance mocap data | 42K |
| Full-data model | 6,314 | Company's proprietary animation and performance mocap data | 25K |

Note: The checkpoint iteration denotes the training iteration record of the corresponding model and does not mean that the three model groups have the same number of training iterations.

### 2.2 Training Data Sources and Processing

**(1) 40-motion model**

Forty motions are sampled from the company's proprietary animation and performance mocap data as training data to evaluate the model's basic motion learning and tracking capability under small-scale training data.

The exact sampling list, sample IDs, and hash checksums are subject to the original training manifest and remain to be further verified.

**(2) 1,000-motion model**

One thousand motions are sampled from the company's proprietary animation and performance mocap data as training data to evaluate the effect of medium-scale training data on motion tracking performance.

The exact sampling list, sample IDs, and hash checksums are subject to the original training manifest and remain to be further verified.

**(3) Full-data model**

The company's proprietary mocap data is retargeted to the BUMI 21-DOF robot body using the improved GMR (General Motion Retargeting) algorithm and quality-screened; finally, 6,314 training trajectories are used for model training.

This model group is used to evaluate the capability of the current complete proprietary motion-capture dataset to support training of robot motion tracking policies.

## 3. Evaluation Data and Reference Trajectories

The three model groups are cross-evaluated on exactly the same five robot reference trajectories, comprising four proprietary dance motions and one public test motion.

| Reference motion | Data source and processing | Reference trajectory duration | Tracking steps |
|---|---|---:|---:|
| Dance 01 | Proprietary BVH, retargeted by the improved GMR algorithm | 110.12 s | 5506 |
| Dance 02 | Proprietary BVH, retargeted by the improved GMR algorithm | 118.60 s | 5930 |
| Dance 03 | Proprietary BVH, retargeted by the improved GMR algorithm | 117.40 s | 5870 |
| Dance 04 | Proprietary BVH, retargeted by the improved GMR algorithm | 116.52 s | 5826 |
| Langzi | Open-source project `examples/langzi/langzi_bumi.csv` | 74.62 s | 3731 |

Among them:

- **Dance 01–04:** Derived from the company's proprietary BVH motion-capture data and processed by the improved retargeting algorithm to generate BUMI robot reference trajectories, mainly used to evaluate the model's tracking capability on the proprietary motion distribution.
- **Langzi:** A robot reference trajectory provided by a public project, used as an external motion test set to examine the model's adaptability to reference motions from a different source.

All reference trajectories are generated and fixed in advance, and are not re-retargeted, truncated, or modified during model evaluation.

## 4. Experimental Design and Evaluation Protocol

### 4.1 Experiment Matrix

Each of the three model groups performs one independent closed-loop tracking test on each of the five reference trajectories, forming a 3×5 experiment matrix.

| Model | Dance 01 | Dance 02 | Dance 03 | Dance 04 | Langzi | Total |
|---|---:|---:|---:|---:|---:|---:|
| 40 motions | 1 | 1 | 1 | 1 | 1 | 5 |
| 1,000 motions | 1 | 1 | 1 | 1 | 1 | 5 |
| Full data | 1 | 1 | 1 | 1 | 1 | 5 |
| **Total** | **3** | **3** | **3** | **3** | **3** | **15** |

This experiment completes a total of **15 closed-loop tracking tests** and produces **15 corresponding comparison videos**.

### 4.2 Simulation Environment and Control Configuration

| Configuration item | Parameter |
|---|---|
| Robot platform | BUMI 21 DOF |
| Control frequency | 50 Hz |
| Physics simulation frequency | 200 Hz |
| Actor input | 10 history observations + 10 future reference targets |
| Reference motion | Fixed five robot reference trajectory CSVs |
| Execution mode | Motion tracking policy closed-loop driving physics simulation |
| Evaluation mode | Frame-by-frame comparison between simulated actual state and reference trajectory |

It should be particularly noted that this experiment adopts closed-loop policy control: the model generates control outputs from historical observations and future reference targets, and the robot executes the corresponding motions in the physics simulation environment.

The evaluation target is the difference between the actual motion states produced by the robot under policy driving and the reference trajectories, rather than directly replaying the joint positions (qpos) in the reference trajectories onto the robot body. Therefore, the experimental results reflect the actual motion tracking capability of the policy in the physics simulation environment.

### 4.3 Control Variables and Evaluation Constraints

To ensure comparability of results among the three model groups, the following unified evaluation constraints are adopted:

- **Fixed models:** All three model groups use their own trained checkpoints; no retraining or fine-tuning is performed during evaluation.
- **Fixed reference trajectories:** All five robot reference trajectories complete retargeting and data processing before evaluation; no retargeting is re-executed during evaluation.
- **Consistent test input:** All three model groups use exactly the same reference trajectories, with no additional modification, truncation, or difficulty adjustment of motions.
- **Consistent simulation configuration:** All three model groups use the same robot body, control frequency, physics simulation frequency, and evaluation environment configuration.

### 4.4 Metrics

The experiment comprehensively evaluates motion tracking performance using metrics including motion completion, joint pose error, global position error, and normalized cumulative return.

| Metric | Definition and meaning | Direction |
|---|---|---|
| Success | Whether the reference trajectory is fully executed without triggering early termination | Higher is better |
| Completion | Actual executed steps / total reference target steps | Higher is better |
| Joint MAE | Mean absolute error between the 21 joint angles and the reference joint angles | Lower is better |
| Root Error | Mean error between the robot root's global position and the reference root position | Lower is better |
| Body Error | Mean error between the global positions of the robot's body nodes and the reference positions | Lower is better |
| Normalized Return | Normalized cumulative reward, reflecting the policy's tracking performance comprehensively | Higher is better |

**Supplementary metric notes:**

1. Success is a binary judgment of full execution success. It counts as success only when the reference trajectory is fully executed without triggering early termination.
2. Completion is trajectory execution completeness, quantifying the proportion of the reference trajectory completed before early termination. It is 100% for full execution.
3. Joint MAE is in degrees and reflects the deviation between the robot joint poses and the reference motion.
4. Root Error and Body Error are both in cm and reflect the robot's position tracking deviation in the global coordinate frame.
5. Body Error includes the effect of root translation on the global positions of body nodes and is not a root-relative local pose error.
6. Normalized Return reflects the policy's comprehensive reward performance over the entire evaluation process; a higher value indicates better overall performance under the current reward function.

## 5. Experimental Results

### 5.1 Overall Performance on the Four Proprietary Dance Trajectories

First, the performance of the three model groups on the four proprietary Dance reference trajectories is summarized, comparing full execution successes, average completion, joint pose error, global position error, and normalized cumulative return.

| Metric | 40 motions | 1,000 motions | Full data (6,314 motions) |
|---|---:|---:|---:|
| Full successes | 0/4 | 0/4 | **3/4** |
| Average completion | 56.21% | 19.58% | **83.17%** |
| Joint MAE (°) ↓ | 17.92 | 12.65 | **7.85** |
| Root Error (cm) ↓ | 132.43 | 88.92 | **71.63** |
| Body Error (cm) ↓ | 133.16 | 90.24 | **72.00** |
| Normalized Return ↑ | 0.2718 | 0.1042 | **0.5966** |

**Average completion comparison**

![Dance average completion](./figures/dance_avg_completion.png)

**Joint pose error comparison**

![Dance joint MAE](./figures/dance_joint_mae.png)

**Root position error comparison**

![Dance root error](./figures/dance_root_error.png)

**Normalized cumulative return comparison**

![Dance normalized return](./figures/dance_normalized_return.png)

From the overall results:

- Neither the 40-motion model nor the 1,000-motion model fully executes the four proprietary Dance reference trajectories.
- The full-data model fully executes three of them, with an average completion of 83.17%, clearly outperforming the other two model groups overall.
- The full-data model has the lowest Joint MAE, Root Error, and Body Error and the highest Normalized Return among the three groups.

### 5.2 Per-Motion Completion on the Four Proprietary Dance Trajectories

To further analyze how different models adapt to specific motions, the completion of the four Dance trajectories is calculated separately.

| Reference motion | 40 motions | 1,000 motions | Full data |
|---|---:|---:|---:|
| Dance 01 | 80.55% | 23.77% | 32.69% |
| Dance 02 | 56.78% | 17.61% | **100.00%** |
| Dance 03 | 56.32% | 19.11% | **100.00%** |
| Dance 04 | 31.19% | 17.83% | **100.00%** |
| **Average completion** | **56.21%** | **19.58%** | **83.17%** |

![Dance per-motion completion](./figures/dance_per_motion_completion.png)

The per-motion results show clear differences in the tracking capability of the three model groups for different reference motions.

**40-motion model:** Dance 01 has the highest completion at 80.55%, and Dance 04 the lowest at 31.19%. Although the model can execute part of each motion, none of the four trajectories is completed in full, indicating that a policy trained on small-scale data does not yet possess stable long-horizon motion tracking capability.

**1,000-motion model:** Completion on the four Dances ranges from 17.61% to 23.77%, lower overall than the 40-motion model. Although its average joint error and root position error decrease, early termination during motion execution is more pronounced.

**Full-data model:** Dances 02, 03, and 04 all reach 100% completion, but Dance 01 is only 32.69% complete. This indicates that full data significantly improves the model's ability to fully execute some motions, but obvious performance differences remain across motion types.

Among them, Dance 01 is the main failure case of the current full-data model and merits further analysis in terms of motion timing, speed, support states, and robot joint constraints.

### 5.3 Evaluation Results on the External Reference Motion Langzi

In addition to the four proprietary Dances, this experiment also uses the Langzi reference trajectory provided by the public project for external motion testing, to examine the tracking performance of the three model groups on motions from different sources.

| Metric | 40 motions | 1,000 motions | Full data (6,314 motions) |
|---|---:|---:|---:|
| Completion rate | 100% | 100% | 100% |
| Joint MAE (°) ↓ | 12.15 | 13.12 | **6.09** |
| Root Error (cm) ↓ | **71.55** | 217.48 | 107.93 |
| Body Error (cm) ↓ | **73.04** | 219.29 | 108.82 |
| Normalized Return ↑ | 0.6724 | 0.5628 | **0.8021** |

**Joint pose error comparison**

![Langzi joint MAE](./figures/langzi_joint_mae.png)

**Root position error comparison**

![Langzi root error](./figures/langzi_root_error.png)

**Normalized cumulative return comparison**

![Langzi normalized return](./figures/langzi_normalized_return.png)

All three model groups fully execute the Langzi reference motion, with a completion rate of 100%.

From the tracking metrics:

1. **Joint pose tracking:** The full-data model has the lowest Joint MAE at 6.09°, clearly better than the 40-motion and 1,000-motion models.
2. **Global position tracking:** The 40-motion model has the lowest Root Error and Body Error at 71.55 cm and 73.04 cm, respectively; the full-data model ranks second.
3. **Comprehensive reward performance:** The full-data model has the highest Normalized Return at 0.8021, indicating better comprehensive tracking performance under the current reward function.

It is worth noting that although the 40-motion model performs best in global position error, its joint pose error and normalized cumulative return are inferior to the full-data model. This indicates that joint pose tracking, global position tracking, and comprehensive reward performance are not fully consistent, and a single error metric cannot determine the overall quality of a policy.

## 6. Conclusions

Based on the 15 closed-loop tracking tests of the three model groups trained with different data scales on four proprietary Dances and one public Langzi reference trajectory, the following conclusions can be drawn:

**1. Small-scale data can support training of basic motion tracking policies, but full execution capability on complex motions remains limited.**

The 40-motion model already possesses some motion tracking capability and achieves full tracking on Langzi, but fails to fully execute any of the four proprietary Dances, indicating that small-scale training data is not yet sufficient to stably cover the motion distribution of the current test motions.

**2. The metrics of the medium-scale model do not improve synchronously with increasing data.**

The 1,000-motion model has better joint pose error and root position error than the 40-motion model, but its average completion and normalized return on proprietary Dances decrease instead. This indicates that data scale is not the sole factor determining motion tracking performance, and training data distribution also deserves attention.

**3. The full-data model achieves the best overall performance under the current experimental configuration.**

The model trained on 6,314 motions fully executes three of the four proprietary Dances, reaches an average completion of 83.17%, and achieves better comprehensive results in main metrics including joint pose error, global position error, and normalized return. In the Langzi test, this model also achieves the lowest joint error and the highest normalized return.

**4. Obvious tracking performance differences remain across motion types.**

The full-data model achieves full tracking on Dances 02, 03, and 04, but its completion on Dance 01 is only 32.69%. This indicates that the current model still has failure modes under specific motion types, which need to be further optimized in combination with motion features, support states, and robot kinematic constraints.

**5. Joint pose tracking and global position tracking still require coordinated optimization.**

In the Langzi test, the 40-motion model has lower Root / Body error than the full-data model, while the full-data model has better Joint MAE and Normalized Return. This indicates that optimizing only one metric such as local joint pose or global position is not yet sufficient to guarantee overall motion tracking performance.

**In summary, the experiment preliminarily validates the application value of large-scale proprietary motion-capture data for training BUMI robot motion tracking policies. The full-data model shows better overall motion tracking capability under the current evaluation conditions, but the relationship between data scale and motion distribution still requires further study.**
