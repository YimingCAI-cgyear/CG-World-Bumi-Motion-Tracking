# CG-World Motion Tracking on BUMI

[**📄 Paper**](https://arxiv.org/abs/2607.26452) | [**🤗 Dataset**](https://huggingface.co/datasets/YimingCAI-cgyear/CG-World-Dataset-Demo) | [**📊 Benchmark**](https://github.com/YimingCAI-cgyear/CG-World-Benchmark) | [**📖 Detailed Report**](BUMI_evaluation_report.md) | [**中文版**](readme_zh.md)

An application of **CG-World** to embodied motion control: training a motion tracking policy on CG-World motion-capture data and evaluating it in closed-loop physics simulation on the **BUMI 21-DOF** robot.

## 🔔 News

- **[2026-12-16]** Bilingual README and detailed evaluation report released; closed-loop simulation videos and result figures are available.
- **[2026-12-15]** CG-World Dataset Demo is available on [Hugging Face](https://huggingface.co/datasets/YimingCAI-cgyear/CG-World-Dataset-Demo).

## Introduction

CG-World not only provides benchmark data for world model research, but also preserves structured per-frame character skeletons, joint poses, and motion trajectories that can be used as training data for embodied motion control. This repository demonstrates how CG-World motion-capture data is applied to robot motion tracking:

1. **Data processing**: Raw motion-capture data is processed, retargeted to the BUMI 21-DOF robot body via the GMR retargeting algorithm, and quality-screened.
2. **Policy training**: A SuperMimic motion tracking policy is trained on the processed robot motions.
3. **Closed-loop simulation evaluation**: In a physics simulation environment, the trained policy drives the robot to execute reference motions, and motion completion, joint pose error, and global position error are evaluated.
4. **Comparative experiments**: Cross experiments across data sources and training data scales analyze the effect of CG-World motion-capture data on robot motion tracking capability.

> **Note:** All results in this repository come from closed-loop policy evaluation in a physics simulation environment and do not represent real-robot performance. Real-robot deployment and validation are in progress.

![Normalized return under different training data scales](figures/scale_return_trend.jpg)

*Normalized return of models trained with different data scales on proprietary dances and the external Langzi motion.*

## Highlights

- **Data source comparison**: Models trained on CG-World mocap data and public LAFAN1 data both complete all reference motions in closed-loop simulation. The CG-World-trained model achieves lower joint error (12.4% on Langzi, 7.9% on proprietary dances) and lower root position error (13.6% and 59.0%, respectively).
- **Training data scale**: Models trained on 40, 1,000, and the full 6,314 motions show that the full-data model performs best overall, completing 3 of 4 proprietary dances with 83.17% average completion and 56.2% lower joint error than the 40-motion model.
- **Open challenges**: Dance 01 completion (32.69%) and global root/body position tracking remain to be improved.

## Dataset

Experiments use CG-World motion-capture data. The protocol and schema are provided in [**CG-World-Dataset**](https://github.com/YimingCAI-cgyear/CG-World-Dataset), and a demo sample is available on [Hugging Face](https://huggingface.co/datasets/YimingCAI-cgyear/CG-World-Dataset-Demo).

## Evaluation

- **Robot**: BUMI, 21 DOF
- **Simulation**: 50 Hz control frequency, 200 Hz physics simulation frequency
- **Actor input**: 10 history observations + 10 future reference targets
- **Protocol**: closed-loop policy-driven physics simulation (not reference qpos replay)
- **Setup**: 3 model groups × 5 reference trajectories (proprietary Dances 01–04 and public Langzi) = 15 closed-loop tracking runs
- **Metrics**: Success, Completion, Joint MAE, Root Error, Body Error, Normalized Return

See the [detailed report](BUMI_evaluation_report.md) for the full protocol, control variables, per-motion results, and analysis.

## Results at a Glance

### Data Source Comparison (E01–E04)

| Reference motion | Exp. | Training data | Completed | Joint error (°) ↓ | Root position error (cm) ↓ | Body position error (cm) ↓ | Normalized return ↑ |
|---|---|---|---:|---:|---:|---:|---:|
| Public dance Langzi | E01 | CG-World | 1/1 | **6.15** | **107.74** | **108.62** | **0.8002** |
| Public dance Langzi | E04 | LAFAN1 | 1/1 | 7.02 | 124.69 | 125.62 | 0.7654 |
| Proprietary four dances | E03 | CG-World | 4/4 | **8.17** | **83.00** | **83.42** | **0.7174** |
| Proprietary four dances | E02 | LAFAN1 | 4/4 | 8.87 | 202.55 | 202.63 | 0.6508 |

### Training Data Scale

**Proprietary four dances**

| Metric | 40 motions | 1,000 motions | Full data (6,314 motions) |
|---|---:|---:|---:|
| Full successes | 0/4 | 0/4 | **3/4** |
| Average completion | 56.21% | 19.58% | **83.17%** |
| Joint MAE (°) ↓ | 17.92 | 12.65 | **7.85** |
| Root Error (cm) ↓ | 132.43 | 88.92 | **71.63** |
| Body Error (cm) ↓ | 133.16 | 90.24 | **72.00** |
| Normalized Return ↑ | 0.2718 | 0.1042 | **0.5966** |

**External motion Langzi**

| Metric | 40 motions | 1,000 motions | Full data (6,314 motions) |
|---|---:|---:|---:|
| Completion rate | 100% | 100% | 100% |
| Joint MAE (°) ↓ | 12.15 | 13.12 | **6.09** |
| Root Error (cm) ↓ | **71.55** | 217.48 | 107.93 |
| Body Error (cm) ↓ | **73.04** | 219.29 | 108.82 |
| Normalized Return ↑ | 0.6724 | 0.5628 | **0.8021** |

![Training data scale metrics](figures/scale_metrics_comparison.jpg)

![Per-motion completion on proprietary dances](figures/dance_per_motion_completion.png)

## Demo Videos

Each video shows the reference motion on the left and the actual robot motion driven by the tracking policy in the physics simulation on the right.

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

## Repository Structure

```text
CG-World-Bumi-Motion-Tracking/
  README.md / readme_zh.md               Project overview (English / Chinese)
  BUMI_evaluation_report.md / _zh.md     Detailed evaluation report (English / Chinese)
  figures/                               Result figures
  videos/                                Closed-loop simulation comparison videos
```

## Citation

If you use CG-World in your research, please cite:

```bibtex
@article{cai2026cgworld,
  title   = {CG-World: A Large-Scale World-State Dataset for World Model Research},
  author  = {Cai, Yiming and Yu, Fangjie and Yu, Meiqing and Shi, Ziyue and Guo, Yong and Yuan, Pengfei},
  journal = {arXiv preprint arXiv:2607.26452},
  year    = {2026}
}
```

## Contact

For questions or issues, please open an issue in this repository. Use of CG-World data follows the CG-World dataset license terms.
