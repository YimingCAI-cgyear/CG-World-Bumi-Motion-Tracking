# CG-World Application: Motion-Capture Data-Based Motion Tracking Policy Training and Simulation Evaluation for the BUMI Robot

*[中文版](readme_zh.md)*

*This document demonstrates the application of [CG-World: A Large-Scale World-State Dataset for World Model Research](https://arxiv.org/abs/2607.26452) to embodied motion control. A motion tracking policy trained on CG-World motion-capture data performs closed-loop tracking of reference motions for the BUMI robot in a physics simulation environment and is compared with a baseline model trained on public motion-capture data.*

## Overview

CG-World not only provides benchmark evaluation data for world model research, but its production process also preserves structured data such as per-frame character skeletons, joint poses, and motion trajectories, providing usable training data for embodied motion control.

This project applies CG-World motion-capture data to the robot motion tracking task and builds a training and evaluation pipeline from human motion data to robot motion control policies:

1. **Motion data processing**: Skeletal motion is extracted from raw motion-capture data, mapped to the BUMI 21-DOF robot body via the GMR retargeting algorithm, and motion quality screening is performed.
2. **Motion policy training**: A SuperMimic motion tracking policy is trained on the processed robot motion data.
3. **Closed-loop simulation evaluation**: In the BUMI physics simulation environment, the trained policy drives the robot to execute reference motions, and its motion completion, joint pose error, and global position error are evaluated.
4. **Comparative experiments**: Cross experiments across different data sources and different training data scales are conducted to analyze the effect of CG-World motion-capture data on robot motion tracking capability.

> **Evaluation note:** All experimental results currently presented in this project come from closed-loop policy evaluation in a physics simulation environment and do not yet represent real-robot performance. Real-robot deployment and related validation are in progress.

The project contains two sets of experiments:

- **Experiment 1: Data source comparison.** Using a 2×2 cross-experiment design, it compares models trained on CG-World proprietary motion-capture data and the public LAFAN1 dataset in terms of tracking performance on public and proprietary motions (E01–E04).
- **Experiment 2: Training data scale comparison.** Models are trained on 40, 1,000, and the full 6,314 proprietary motion-capture motions, respectively, to evaluate the effect of training data scale on motion tracking performance across different motions.

## Experiments at a Glance

| Experiment group | Exp. ID | Training data | Evaluation reference motions | Main focus |
|---|---|---|---|---|
| Data source comparison | E01 | CG-World proprietary mocap data | Public test dance Langzi | Tracking performance of the proprietary-data model on public motions |
| Data source comparison | E02 | Public dataset LAFAN1 | Proprietary dances 01–04 | Tracking performance of the public-data model on proprietary motions |
| Data source comparison | E03 | CG-World proprietary mocap data | Proprietary dances 01–04 | Tracking performance of the proprietary-data model on proprietary motions |
| Data source comparison | E04 | Public dataset LAFAN1 | Public test dance Langzi | Tracking performance of the public-data model on public motions |
| Data scale experiment | — | Proprietary mocap data (40 / 1,000 / 6,314 motions) | Proprietary Dances 01–04, public Langzi | Motion tracking performance under different training data scales |

## Data Composition

| Data category | Source and processing | Count |
|---|---|---:|
| Training data of this project | CG-World proprietary mocap data, motion-retargeted and quality-screened | 6,314 |
| Training data of the baseline model | LAFAN1 public mocap data | 40 |
| Original evaluation data of the baseline model | Dance reference trajectories provided by the original project | 1 |
| Evaluation data of this project | Proprietary mocap dance data, processed into robot reference trajectories | 4 |

**Data note:** The proprietary mocap data originally contained 10,000 motions; after quality screening, 6,314 motions were finally included in model training, referred to below as "full data". The 40 and 1,000 motions in the data scale experiment are both sampled from this dataset by motion-difficulty proportion.

## Experiment 1: Comparison of Motion Tracking Performance Across Data Sources

### Experimental Design

A 2×2 cross-experiment design is used: motion tracking models are trained on CG-World proprietary mocap data and the public LAFAN1 dataset, respectively, and evaluated in closed loop on two types of reference motions:

- **Public motion test:** The public test dance Langzi provided by the original project is used to examine the tracking performance of both model types on public motions.
- **Proprietary motion test:** Four proprietary mocap dance reference trajectories are used to examine the tracking performance of both model types on proprietary motions.

Through cross evaluation, the effect of different training data sources on model motion tracking performance is compared.

### Experimental Results

| Reference motion | Exp. | Training data | Completed | Joint error (°) ↓ | Root position error (cm) ↓ | Body position error (cm) ↓ | Normalized return ↑ |
|---|---|---|---:|---:|---:|---:|---:|
| Public dance Langzi | E01 | CG-World | 1/1 | **6.15** | **107.74** | **108.62** | **0.8002** |
| Public dance Langzi | E04 | LAFAN1 | 1/1 | 7.02 | 124.69 | 125.62 | 0.7654 |
| Proprietary four dances | E03 | CG-World | 4/4 | **8.17** | **83.00** | **83.42** | **0.7174** |
| Proprietary four dances | E02 | LAFAN1 | 4/4 | 8.87 | 202.55 | 202.63 | 0.6508 |

### Experimental Analysis

1. **Both model types complete closed-loop tracking of all reference motions.** On the public test dance Langzi and the four proprietary dances, both model types achieve a 100% full tracking success rate, indicating that both training datasets can support the BUMI robot in executing the corresponding reference motions.

2. **The model trained on CG-World data achieves lower tracking error on both types of evaluation motions.** In the Langzi test, joint error decreases from 7.02° to 6.15°, a reduction of about 12.4%; root position error decreases from 124.69 cm to 107.74 cm, a reduction of about 13.6%. In the four proprietary dance tests, joint error decreases from 8.87° to 8.17°, a reduction of about 7.9%; root position error decreases from 202.55 cm to 83.00 cm, a reduction of about 59.0%.

3. **Different data sources have a relatively pronounced effect on global position tracking capability.** In the proprietary dance tests, the model trained on CG-World data has a relatively large advantage in root and body position errors, suggesting that the degree of match between the training data's motion distribution and the reference motions may significantly affect the robot's tracking of global motion trajectories.

**Experiment conclusion:** Under the current training configuration and simulation evaluation conditions, the model trained on CG-World mocap data achieves lower joint pose error and global position error on both types of reference motions, as well as higher normalized return. The results preliminarily validate the value of CG-World mocap data for training robot motion tracking policies and show its good performance in cross-data-source motion tests.

It should be noted that both model types still exhibit some global position tracking drift, especially the relatively large root and body position errors; further analysis of motion trajectories, support transitions, and policy control factors is needed.

## Experiment 2: Effect of Training Data Scale on Motion Tracking Capability

### Experimental Design

To analyze the effect of training data scale on motion tracking policy performance, training subsets of 40 and 1,000 motions are sampled by motion-difficulty proportion from the CG-World proprietary mocap data and compared with a model trained on the full 6,314 motions.

The three model groups use the same evaluation reference motions and closed-loop simulation evaluation procedure, and are tested on five reference trajectories: four proprietary Dance trajectories (Dance 01–04) and one public test dance Langzi, for a total of 15 closed-loop tracking tests.

### Evaluation Results on the Four Proprietary Dance Trajectories

| Metric | 40 motions | 1,000 motions | Full data (6,314 motions) |
|---|---:|---:|---:|
| Full successes | 0/4 | 0/4 | **3/4** |
| Average completion | 56.21% | 19.58% | **83.17%** |
| Joint MAE (°) ↓ | 17.92 | 12.65 | **7.85** |
| Root Error (cm) ↓ | 132.43 | 88.92 | **71.63** |
| Body Error (cm) ↓ | 133.16 | 90.24 | **72.00** |
| Normalized Return ↑ | 0.2718 | 0.1042 | **0.5966** |

### Evaluation Results on the Public Motion Langzi

| Metric | 40 motions | 1,000 motions | Full data (6,314 motions) |
|---|---:|---:|---:|
| Completion rate | 100% | 100% | 100% |
| Joint MAE (°) ↓ | 12.15 | 13.12 | **6.09** |
| Root Error (cm) ↓ | **71.55** | 217.48 | 107.93 |
| Body Error (cm) ↓ | **73.04** | 219.29 | 108.82 |
| Normalized Return ↑ | 0.6724 | 0.5628 | **0.8021** |

### Metric Visualization

**Comparison of overall metrics under different training data scales**

![Comparison of overall metrics under different training data scales](figures/scale_metrics_comparison.jpg)

**Normalized return trend under different training data scales**

![Normalized return trend under different training data scales](figures/scale_return_trend.jpg)

### Experimental Analysis

1. **The full-data model performs best on the proprietary motion tests.** Among the four Dance trajectories, the full-data model completes 3 in full, with an average completion of 83.17%, clearly outperforming the 40-motion and 1,000-motion models; joint error also decreases from 17.92° for the 40-motion model to 7.85°, a reduction of about 56.2%. This indicates that richer training data helps improve the model's ability to learn and track complex motions.

2. **Increasing data scale does not necessarily improve performance synchronously on all motions.** The 1,000-motion model achieves an average completion of only 19.58% on the four Dance trajectories, lower than the 56.21% of the 40-motion model. This phenomenon indicates that training effectiveness is affected not only by data volume but may also be related to motion-type distribution, sample coverage, training stability, and data subset composition, requiring further analysis combining training process and per-motion results.

3. **The full-data model shows good tracking performance on external motions.** In the Langzi test, all three model groups complete the full motion, and the full-data model achieves the lowest joint error (6.09°) and highest normalized return (0.8021). However, in root and body position errors, the 40-motion model is instead lower, indicating that under different training configurations, joint pose tracking and global position tracking capabilities are not fully consistent.

4. **Performance differences remain across motions.** Although the full-data model completes three of the four Dance trajectories, its completion on Dance 01 is only 32.69%, indicating that the model's adaptability to different motion types is still uneven. Follow-up work should focus on factors such as motion speed, support transitions, foot contact, root trajectory, and joint limits in failing motions.

**Experiment conclusion:** Under the current experimental setup, the model trained on the full 6,314 motions performs best in overall motion tracking, especially with clear advantages in completion, joint pose error, and normalized return on proprietary Dance trajectories. However, the performance of models with different data scales does not simply vary monotonically with data volume; motion distribution, coverage, and training stability of the training data also deserve attention. In addition, tracking failures on some motions and inconsistencies between global position and joint pose metrics indicate that the current motion tracking policy still has room for further optimization.

## Related Materials

- **Detailed experiment report:** [BUMI_evaluation_report.md](BUMI_evaluation_report.md), containing detailed results of the proprietary motion-capture data scale and motion tracking experiment. The "OTA Actuator Latency Adaptation Experiment" mentioned in the document title has no body text yet.
- **Evaluation figures:** [figures/](figures/), containing metric comparisons and return trend charts for the training data scale experiment.

## Experiment Videos

The following videos show the closed-loop motion tracking results of each model group in the BUMI physics simulation environment. In each video, the left side shows the reference motion and the right side shows the actual robot motion driven by the motion tracking policy.

| Exp. | Model (training data) | Reference motion | Video |
|---|---|---|---|
| E01 | CG-World data model | Public test dance Langzi | [Watch video](videos/E01_cgworld_model_langzi.mp4) |
| E02 | LAFAN1 baseline model | Proprietary dance 01 | [Watch video](videos/E02_baseline_model_own_dance01.mp4) |
| E02 | LAFAN1 baseline model | Proprietary dance 02 | [Watch video](videos/E02_baseline_model_own_dance02.mp4) |
| E02 | LAFAN1 baseline model | Proprietary dance 03 | [Watch video](videos/E02_baseline_model_own_dance03.mp4) |
| E02 | LAFAN1 baseline model | Proprietary dance 04 | [Watch video](videos/E02_baseline_model_own_dance04.mp4) |
| E03 | CG-World data model | Proprietary dance 01 | [Watch video](videos/E03_cgworld_model_own_dance01.mp4) |
| E03 | CG-World data model | Proprietary dance 02 | [Watch video](videos/E03_cgworld_model_own_dance02.mp4) |
| E03 | CG-World data model | Proprietary dance 03 | [Watch video](videos/E03_cgworld_model_own_dance03.mp4) |
| E03 | CG-World data model | Proprietary dance 04 | [Watch video](videos/E03_cgworld_model_own_dance04.mp4) |
| E04 | LAFAN1 baseline model | Public test dance Langzi | [Watch video](videos/E04_baseline_model_langzi.mp4) |
