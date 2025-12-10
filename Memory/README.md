# Agent Memory 学习资料

## 概述
本目录收集关于智能体（agent）记忆机制与记忆增强学习（memory-augmented learning）的入门与进阶资料，覆盖核心概念、常见模型、实现要点与实践指南。

## 学习目标
- 理解记忆在智能体决策中的作用（短期/长期/情节/语义记忆）。
- 掌握常见记忆结构与算法（replay buffer、episodic memory、memory-augmented neural networks）。
- 能够在实际项目中选型与实现简单的记忆机制。

## 核心概念（简要）
- 短期记忆 / 工作记忆：保存当前任务所需信息，快速读写。
- 情节记忆（Episodic Memory）：存储过去完整轨迹或片段用于回放/检索。
- 语义记忆（Semantic Memory）：抽象的长期知识表示。
- 经验回放（Replay Buffer）：离线/在线强化学习常用的样本重用机制。

## 常见模型与方法
- Replay Buffer（优先经验回放 Prioritized Experience Replay）
- Memory-Augmented Neural Networks（例如 Neural Turing Machine / DNC）
- Transformer / Attention 作为记忆检索机制
- Retrieval-Augmented Generation（检索增强的生成模型）

## 推荐阅读（入门 → 进阶）
- 强化学习中的经验回放与优先经验回放教程
- Neural Turing Machine / Differentiable Neural Computer 原始论文
- 使用 Transformer 做长期上下文建模的综述文章

## 实践与工具
- 实现提示：先从简单的 replay buffer 与固定大小队列入手，再尝试按需检索策略。
- 常用库：可结合现有 RL 框架（如 Stable Baselines、RLlib）或深度学习框架（PyTorch、TensorFlow）实现记忆模块。
- 调试要点：可视化记忆命中率、检索质量与记忆增长趋势。

## 示例/笔记
- 放置简短实现、实验记录与超参数对比的笔记文件（建议按主题在本目录新增 md 文件或 notebook）。

## 如何开始
1. 阅读本页核心概念并选定一个记忆类型（例如 replay buffer）。
2. 在本仓库添加小规模实现与测试脚本，记录实验结论。
3. 逐步引入复杂检索或可微记忆模块，比较性能差异。