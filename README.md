# QA Momentum — 测试方法论与实践技能库

> 构建完整的 QA 测试知识体系，覆盖方法论、最佳实践与全流程指南。

## 项目介绍

QA Momentum 是一套面向测试工程师和开发者的系统性测试知识库，涵盖：

- **TEST_METHODOLOGY**：主流测试方法论（ISTQB、TMMi、Agile Testing 等）
- **TEST_BEST_PRACTICES**：测试代码质量最佳实践（F.I.R.S.T、AAA、Page Object 等）
- **TEST_PROCESS_GUIDE**：测试全流程操作指南（需求分析 → 测试设计 → 执行 → 报告）

适用场景：
- 建立或改进测试流程
- 提升测试代码质量
- 准备测试相关面试
- 形成团队测试规范

---

## 三个 Skill 概览

### TEST_METHODOLOGY
**何时使用**：选择测试策略、评估测试成熟度、设计测试分层架构

**核心内容**：
- ISTQB 四级测试（单元/集成/系统/验收）
- TMMi 五级成熟度模型
- Agile Testing Quadrants 四象限
- Shift-Left / Shift-Right Testing
- Test Pyramid vs Test Trophy
- MBT 模型驱动测试
- CTR 测试可靠性指标
- A/B Testing / Canary Release
- Chaos Engineering 混沌工程

---

### TEST_BEST_PRACTICES
**何时使用**：编写测试代码、审查测试质量、解决 Flaky Test 问题

**核心内容**：
- F.I.R.S.T 测试代码五原则
- AAA 模式 / Given-When-Then 语法
- Test Data Builder / Factory / Fixture
- Docker 测试环境
- Flaky Test 检测与修复
- 测试覆盖率标准
- Page Object / Screenplay 模式
- 常见测试反模式
- Mock / Stub / Fake 策略

---

### TEST_PROCESS_GUIDE
**何时使用**：从需求开始完整执行测试项目、制定验收标准

**核心内容**：
- 需求分析阶段：测试点提取、需求可测试性评估
- 测试设计阶段：等价类/边界值/决策表/状态转移
- 测试执行阶段：执行流程、缺陷追踪、缺陷管理
- 测试报告阶段：报告结构、关键指标
- 回归测试策略：分层回归、自动化策略
- 验收标准定义：量化标准制定、验收决策

---

## 目录结构

```
qa-momentum/
├── README.md
└── skills/
    ├── TEST_METHODOLOGY/
    │   └── SKILL.md
    ├── TEST_BEST_PRACTICES/
    │   └── SKILL.md
    └── TEST_PROCESS_GUIDE/
        └── SKILL.md
```

---

## 快速开始

### 1. 查看 Skill 内容

读取对应的 SKILL.md 文件即可获取完整内容：

```bash
cat skills/TEST_METHODOLOGY/SKILL.md
cat skills/TEST_BEST_PRACTICES/SKILL.md
cat skills/TEST_PROCESS_GUIDE/SKILL.md
```

### 2. 根据场景选择 Skill

| 你的问题 | 使用 Skill |
|---------|-----------|
| 该用什么测试模型？ | `TEST_METHODOLOGY` |
| 测试金字塔怎么设计？ | `TEST_METHODOLOGY` → Test Pyramid |
| 测试代码怎么写更好？ | `TEST_BEST_PRACTICES` |
| Flaky Test 怎么处理？ | `TEST_BEST_PRACTICES` → Flaky Test 管理 |
| 需求阶段怎么介入测试？ | `TEST_PROCESS_GUIDE` → 需求分析 |
| 测试用例怎么设计？ | `TEST_PROCESS_GUIDE` → 测试设计 |
| 如何定义验收标准？ | `TEST_PROCESS_GUIDE` → 验收标准定义 |
| 缺陷管理流程怎么定？ | `TEST_PROCESS_GUIDE` → 缺陷管理 |

### 3. 结合项目实践

每个 Skill 都包含：
- **触发条件**：告诉你何时该用这个 Skill
- **核心概念**：详细的方法论或实践说明
- **实践步骤**：编号列表，可直接按步骤执行
- **工具推荐**：对应场景的推荐工具
- **避坑指南**：常见错误和避免方法
- **验证方法**：如何验证执行效果

---

## 技能学习方法

1. **通读**：快速浏览三个 Skill，了解整体框架
2. **精读**：针对具体场景深入阅读相关章节
3. **实践**：将学到的内容应用到实际项目中
4. **反馈**：根据实践经验调整优化团队测试流程

---

## 维护说明

本项目由 Hermes Agent 维护，基于以下参考资源构建：
- ISTQB 认证体系
- TMMi 成熟度模型
- Agile Testing 社区实践
- ITOps Platform 测试工程经验

如有问题或建议，欢迎通过 Hermes Agent 反馈。
