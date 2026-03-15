# agent-intrinsic-drive

*[English](README.md)*

> 最接近 AI agent 内在驱动力的工程实现。

## 背景

当前的 AI agent 本质上是被动的。它们在被调用时响应，执行被告知的任务，在会话之间忘记一切。这不是智能上的局限——而是架构层面的缺口。

人类的动力机制完全不同。人们行动是因为内在驱动力：好奇心、对失败的恐惧、成长的欲望。这些驱动力跨时间持续存在，在偏离轨道时自我纠正，并从更深层的目标感中自主生成行动。

**agent-drive** 试图弥合这一差距——不是通过模拟人类情感（这在当前技术上不可能），而是通过创造功能上的等价物：一个给 agent 提供持久状态、自主目标推导、自我评估和主动行动能力的层。

核心洞察：内在驱动力和智能行为在功能上可能是可分离的。正如 LLM 通过与人脑完全不同的机制产生类人推理，agent 也可以通过结构化机制表现出类内驱行为——而无需主观体验。

## 功能

- **持久内部状态**：agent 跨会话维护结构化的 `state.yaml`，追踪目标、评分、连续记录、待执行行动和环境信号
- **自主目标层级**：agent 从人类设定的根目标推导长/中/短期目标，推理链条显式持久化并持续演进
- **隔离评估**：独立的评估者 agent 客观审计行为，不访问被评估 agent 的视角
- **基于规则的决策循环**：heartbeat + cron 驱动的循环检查阈值并自动触发主动行动
- **涌现支持**：agent 可以提出规则之外的行动；这些行动被记录、分级，由人类审查

## 不做什么

- 替代人类对目标方向的判断（人类设定根目标并验证重大调整）
- 模拟真实情感或主观体验（这是开放的研究问题）
- 保证对齐（这是对对齐工作的补充，而非替代）

## 项目结构

```
agent-drive/
├── README.md               # 英文版（默认）
├── README.zh.md            # 本文件（中文版）
└── skill/                  # OpenClaw Skill（当前阶段）
    ├── SKILL.md            # 面向 agent 的说明和接入指南
    ├── templates/
    │   ├── state.yaml      # 内部状态模板
    │   └── rules.yaml      # 决策规则模板
    ├── protocols/
    │   ├── session-end.md  # 会话结束协议
    │   └── heartbeat.md    # Heartbeat 检查协议
    ├── evaluator/
    │   └── SOUL.md         # 隔离评估者 agent 人格
    └── observatory/
        └── emergence-log.md # 涌现行为记录模板
```

未来：当移植为 OpenClaw Plugin 时，将添加 `plugin/` 目录，实现更强的约束和自动触发。

## 快速开始

完整接入说明见 [`skill/SKILL.md`](skill/SKILL.md)。

5 步摘要：
1. 复制 `skill/templates/state.yaml` 到 agent 工作区，填写 `agentId` 和 `rootGoal`
2. 复制 `skill/templates/rules.yaml`，按需调整阈值
3. 在 `HEARTBEAT.md` 中加入 agent-drive heartbeat 协议
4. 在 `AGENTS.md` 中加入会话结束协议
5. 将评估者 agent 配置为每周 cron job

## 设计理念

- **功能等价而非模拟**：不试图伪造感受；构建产生等价行为的机制
- **人类保持在回路中**：agent 提议，人类审批高风险行动并验证目标方向
- **为涌现留空间**：过度规则化会扼杀意外能力；规则定义边界，而非每个决策
- **透明性**：所有状态、推理和提议都写入可读文件；没有隐藏内容

## 状态

- [x] Skill 设计完成
- [x] 首次集成：bilingual agent（英语辅导）
- [ ] 验证进行中
- [ ] ClawhHub 发布（待验证）
- [ ] Plugin 移植（未来）

## License

MIT
