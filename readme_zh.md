# CG-World 运动跟踪应用：BUMI 机器人

[**📄 论文**](https://arxiv.org/abs/2607.26452) | [**🤗 数据集**](https://huggingface.co/datasets/YimingCAI-cgyear/CG-World-Dataset-Demo) | [**📊 基准**](https://github.com/YimingCAI-cgyear/CG-World-Benchmark) | [**📖 详细报告**](BUMI_evaluation_report_zh.md) | [**English Version**](README.md)

**CG-World** 在具身运动控制方向的应用：基于 CG-World 动捕数据训练运动跟踪策略，并在 **BUMI 21-DOF** 机器人的物理仿真环境中进行闭环追踪评测。

## 🔔 更新

- **[2026-12-16]** 中英文 README 与详细评测报告发布；闭环仿真对比视频和结果图表已上线。
- **[2026-12-15]** CG-World Dataset Demo 在 [Hugging Face](https://huggingface.co/datasets/YimingCAI-cgyear/CG-World-Dataset-Demo) 发布。

## 简介

CG-World 不仅提供面向世界模型研究的基准数据，其制作过程中还保留了逐帧角色骨骼、关节姿态及运动轨迹等结构化数据，可用于具身运动控制训练。本仓库展示 CG-World 动捕数据在机器人运动跟踪任务中的应用流程：

1. **动作数据处理**：对原始动捕数据进行骨骼运动提取，通过 GMR 重定向算法映射至 BUMI 21 DOF 机器人本体，并进行动作质量筛选。
2. **策略训练**：基于处理后的机器人动作数据训练 SuperMimic 运动跟踪策略。
3. **闭环仿真评测**：在 BUMI 物理仿真环境中由训练策略驱动机器人执行参考动作，评测动作完成情况、关节姿态误差与全局位置误差。
4. **对比实验**：通过不同数据来源与不同训练数据规模的交叉实验，分析 CG-World 动捕数据对机器人运动跟踪能力的影响。

> **说明：** 本仓库所有结果均来自物理仿真环境中的策略闭环评测，尚不代表真机运行效果。真机部署及相关验证工作正在进行中。

![不同训练数据规模下的归一化回报趋势](figures/scale_return_trend.jpg)

*不同训练数据规模模型在自有 Dance 与外部动作 Langzi 上的归一化回报。*

## 核心亮点

- **数据来源对比**：基于 CG-World 动捕数据与公开数据集 LAFAN1 训练的模型均完成全部参考动作的闭环追踪。CG-World 数据训练的模型关节误差更低（Langzi 降低 12.4%，自有舞蹈降低 7.9%），根节点位置误差也更低（分别降低 13.6% 和 59.0%）。
- **训练数据规模**：对比 40 条、1000 条和全量 6314 条数据训练的模型，全量数据模型综合表现最好：完成 4 条自有舞蹈中的 3 条，平均完成度 83.17%，关节误差较 40 条数据模型降低 56.2%。
- **待改进方向**：Dance 01 完成度（32.69%）以及全局根节点/身体位置追踪仍有优化空间。

## 数据集

实验使用 CG-World 动捕数据。数据协议与 Schema 见 [**CG-World-Dataset**](https://github.com/YimingCAI-cgyear/CG-World-Dataset)，Demo 样例托管在 [Hugging Face](https://huggingface.co/datasets/YimingCAI-cgyear/CG-World-Dataset-Demo)。

## 评测设置

- **机器人**：BUMI，21 DOF
- **仿真配置**：控制频率 50 Hz，物理仿真频率 200 Hz
- **Actor 输入**：历史 10 帧观测 + 未来 10 帧参考目标
- **评测方式**：策略闭环驱动物理仿真（非参考 qpos 回放）
- **实验规模**：3 组模型 × 5 条参考轨迹（自有 Dance 01–04 与公开 Langzi）= 15 次闭环追踪
- **评价指标**：Success、Completion、Joint MAE、Root Error、Body Error、Normalized Return

完整协议、控制变量、逐动作结果及分析见[详细评测报告](BUMI_evaluation_report_zh.md)。

## 结果速览

### 数据来源对比（E01–E04）

| 参考动作 | 实验 | 训练数据 | 完成数 | 关节误差（°）↓ | 根节点位置误差（cm）↓ | 身体位置误差（cm）↓ | 归一化回报 ↑ |
|---|---|---|---:|---:|---:|---:|---:|
| 公开舞蹈 Langzi | E01 | CG-World | 1/1 | **6.15** | **107.74** | **108.62** | **0.8002** |
| 公开舞蹈 Langzi | E04 | LAFAN1 | 1/1 | 7.02 | 124.69 | 125.62 | 0.7654 |
| 自有四条舞蹈 | E03 | CG-World | 4/4 | **8.17** | **83.00** | **83.42** | **0.7174** |
| 自有四条舞蹈 | E02 | LAFAN1 | 4/4 | 8.87 | 202.55 | 202.63 | 0.6508 |

### 训练数据规模

**四条自有 Dance 总体结果**

| 指标 | 40 条数据 | 1000 条数据 | 全量数据（6314 条） |
|---|---:|---:|---:|
| 完整成功数 | 0/4 | 0/4 | **3/4** |
| 平均完成度 | 56.21% | 19.58% | **83.17%** |
| Joint MAE (°) ↓ | 17.92 | 12.65 | **7.85** |
| Root Error (cm) ↓ | 132.43 | 88.92 | **71.63** |
| Body Error (cm) ↓ | 133.16 | 90.24 | **72.00** |
| Normalized Return ↑ | 0.2718 | 0.1042 | **0.5966** |

**外部动作 Langzi 结果**

| 指标 | 40 条数据 | 1000 条数据 | 全量数据（6314 条） |
|---|---:|---:|---:|
| 完成率 | 100% | 100% | 100% |
| Joint MAE (°) ↓ | 12.15 | 13.12 | **6.09** |
| Root Error (cm) ↓ | **71.55** | 217.48 | 107.93 |
| Body Error (cm) ↓ | **73.04** | 219.29 | 108.82 |
| Normalized Return ↑ | 0.6724 | 0.5628 | **0.8021** |

![不同训练数据规模下的综合指标对比](figures/scale_metrics_comparison.jpg)

![四条 Dance 逐动作完成度](figures/dance_per_motion_completion.png)

## 演示视频

每个视频左侧为参考动作，右侧为运动跟踪策略在物理仿真环境中驱动下的机器人实际运动结果。

| 实验 | 模型（训练数据） | 参考动作 | 视频 |
|---|---|---|---|
| E01 | CG-World 数据模型 | 公开测试舞蹈 Langzi | [查看视频](videos/E01_cgworld_model_langzi.mp4) |
| E02 | LAFAN1 基线模型 | 自有舞蹈 01 | [查看视频](videos/E02_baseline_model_own_dance01.mp4) |
| E02 | LAFAN1 基线模型 | 自有舞蹈 02 | [查看视频](videos/E02_baseline_model_own_dance02.mp4) |
| E02 | LAFAN1 基线模型 | 自有舞蹈 03 | [查看视频](videos/E02_baseline_model_own_dance03.mp4) |
| E02 | LAFAN1 基线模型 | 自有舞蹈 04 | [查看视频](videos/E02_baseline_model_own_dance04.mp4) |
| E03 | CG-World 数据模型 | 自有舞蹈 01 | [查看视频](videos/E03_cgworld_model_own_dance01.mp4) |
| E03 | CG-World 数据模型 | 自有舞蹈 02 | [查看视频](videos/E03_cgworld_model_own_dance02.mp4) |
| E03 | CG-World 数据模型 | 自有舞蹈 03 | [查看视频](videos/E03_cgworld_model_own_dance03.mp4) |
| E03 | CG-World 数据模型 | 自有舞蹈 04 | [查看视频](videos/E03_cgworld_model_own_dance04.mp4) |
| E04 | LAFAN1 基线模型 | 公开测试舞蹈 Langzi | [查看视频](videos/E04_baseline_model_langzi.mp4) |

## 仓库结构

```text
CG-World-Bumi-Motion-Tracking/
  README.md / readme_zh.md               项目介绍（英文 / 中文）
  BUMI_evaluation_report.md / _zh.md     详细评测报告（英文 / 中文）
  figures/                               结果图表
  videos/                                闭环仿真对比视频
```

## 引用

如果使用 CG-World 开展研究，请引用：

```bibtex
@article{cai2026cgworld,
  title   = {CG-World: A Large-Scale World-State Dataset for World Model Research},
  author  = {Cai, Yiming and Yu, Fangjie and Yu, Meiqing and Shi, Ziyue and Guo, Yong and Yuan, Pengfei},
  journal = {arXiv preprint arXiv:2607.26452},
  year    = {2026}
}
```

## 联系

如有问题或建议，请在本仓库提交 Issue。CG-World 数据的使用遵循 CG-World 数据集许可条款。
