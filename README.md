# 数据驱动模型预测控制 (DDMPC)

[![MATLAB](https://img.shields.io/badge/MATLAB-R2019b%2B-blue.svg)](https://www.mathworks.com/products/matlab.html)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

本仓库提供针对线性时不变（LTI）系统的数据驱动模型预测控制（DDMPC）的 MATLAB 实现。算法框架基于 Berberich 等人提出的方法 (IEEE TAC, 2021)。

## 核心特性

与依赖显式参数化系统模型的传统模型预测控制 (MPC) 不同，本 DDMPC 框架直接利用历史输入-输出数据来合成最优控制输入。
- **数据驱动**：无需事先进行系统辨识。
- **鲁棒性**：在代价函数中引入松弛变量 ($\sigma$)，有效处理有界的测量噪声。
- **凸优化建模**：将控制问题转化为凸优化任务，确保通过 CVX 求解器实现高效可靠的求解。

## 方法论摘要

该控制策略利用了 Willems 的基本引理 (Fundamental Lemma)。假设离线收集的输入数据满足 $L+n$ 阶（其中 $L$ 为预测时域，$n$ 为系统阶数）的持续激励 (persistently exciting) 条件，那么长度为 $L$ 的任何可行未来轨迹都可以表示为由 Hankel 矩阵参数化的收集数据的线性组合。

## 快速开始

### 前置要求
- MATLAB R2019b 及以上版本
- [CVX - Convex Optimization System](http://cvxr.com/cvx/) 已安装并配置完毕

### 运行仿真
1. 打开主脚本 `ddmpc_main.m`。
2. 配置特定 LTI 系统的维度 ($n, m, p$)、预测时域 ($L$) 和离线数据收集长度 ($N$)。
3. 运行脚本。程序将自动处理离线数据收集、Hankel 矩阵构建和在线滚动时域优化过程。

## 性能评估

仿真内置了与传统基于模型的 MPC（假设系统矩阵已知）的基准对比。
- **DDMPC 成本：** 13.5458
- **基于模型的 MPC 成本：** 15.0739
- **性能差异：** 在模拟工况下，控制成本降低了约 10.14%。

### 可视化结果


![Image 1](https://github.com/user-attachments/assets/c08af08d-4ab6-467a-9c4a-55eda8d934de)
*图 1：DDMPC 与传统 MPC 的状态轨迹追踪对比。*

![Image 2](https://github.com/user-attachments/assets/b306cc40-c932-443b-85ff-de9c57bf5c3f)
*图 2：DDMPC 求解器生成的最佳控制输入序列。*

![Image 3](https://github.com/user-attachments/assets/57c68f70-c72b-41ec-b082-796f84ba9fb2)
*图 3：有界测量噪声下的输出跟踪性能评估。*

![Image 4](https://github.com/user-attachments/assets/d2561e7b-5f93-431d-8760-179f6627ffcd)
*图 4：仿真时间内的误差收敛情况。*

## 开源协议
本项目采用 MIT 协议 - 详情请参阅 LICENSE 文件。
