# market-research skill

产品决策市场研究工作流。用蜂群代理执行商业咨询式的5阶段研究，生成产品决策文档。

## 使用方法

```bash
/market-research <产品方向描述>
/market-research <产品方向描述> --depth full
```

### 示例

```bash
/market-research "面向中国K12家庭的AI英语口语产品"
/market-research "帮独立设计师管理客户合同的SaaS工具" --depth full
/market-research "东南亚中小企业财务管理App" --depth quick
```

## 两个档位

| 档位 | 代理数 | 包含审查 | 时间 | 适合场景 |
|------|--------|---------|------|---------|
| `quick`（默认） | 2个并行 | 无 | ~10分钟 | 早期想法快速筛选 |
| `full` | 4个并行 + 审查 | 有 | ~30分钟 | 已有方向的深度验证 |

## 工作流

```
Phase 0: 信息收集（用户输入）
Phase 1: 问题定义 + 框架 + 假设 → [等待确认]
Phase 2: 并行证据收集
Phase 3: 三轮归纳（事实→模式→商业）
Phase 4: 怀疑性审查（仅 full 模式）
         Reviewer：只批评
         Revisor：只修订
Phase 5: 终稿写入文件
```

## 输出

`~/market-research-[产品方向]-[日期].md`

报告结构：
- 执行摘要（Go/No-go 判断）
- 目标用户（假设→验证，含被排除群体）
- 市场现状
- 需求结构
- 竞争格局 + 差距分析
- 约束条件（full 模式）
- 商业可行性
- 产品机会矩阵
- 风险与伪机会
- 战略建议（含"不进入"选项）
- 假设验证状态表

## Design Decisions

> This section explains the key choices behind this tool's architecture — the "why" behind the "what."

---

### 1. Why hypothesis-driven instead of open-ended research?

Most AI research tools start with a question and return whatever they find. This one starts with explicit hypotheses that can be falsified.

The difference matters in product decision contexts: open-ended research tends to confirm what you already believe (confirmation bias is easy when you're both the researcher and the decision-maker). Stating falsifiable hypotheses upfront forces the research to look for disconfirming evidence, not just supporting evidence.

This is borrowed from consulting methodology — McKinsey calls it "hypothesis-driven problem solving." The key insight is that a hypothesis you can't prove wrong isn't useful.

---

### 2. Why does the target user profile appear twice?

Once in Phase 1 as an assumption, and again in Phase 3 as a validated output.

This design reflects a fundamental distinction in product research: the user you *think* you're building for vs. the user the *evidence* says you should build for. These are often different, and the gap between them is where the most valuable insight lives.

In a real research run (a [China K12 AI education market study](./example-output/)), the initial assumption was "Chinese K12 families." Post-research, it was revised to "tier 1-2 city, dual-income households with children in grades 4-6." That's not a small correction — it changes the entire product strategy.

Locking the profile too early (before research) biases everything downstream. Never revisiting it means you learn nothing from the research.

---

### 3. Why split Reviewer and Revisor into separate agents?

Inspired by GPT-Researcher's architecture. The standard approach is one "review" agent that both identifies problems and fixes them — but this creates a subtle conflict of interest: an agent that fixes its own criticism is less likely to criticize harshly.

Separating them enforces a cleaner discipline:
- **Reviewer** has one job: find problems. It never writes a single word of the report.
- **Revisor** has one job: decide what to do with each criticism. It never does new research.

This also makes the review process auditable — you can see exactly what was criticized and exactly how each criticism was handled (accepted / partially accepted / rejected with reasoning).

---

### 4. Why is "don't enter the market" a required output?

Most market research tools are implicitly optimistic — they're designed to find opportunities, not to recommend against action.

This one requires the final recommendation to explicitly evaluate three options: Go / No-go / Wait for signal X.

The reason: in product decision contexts, the cost of entering the wrong market is much higher than the cost of a missed opportunity. A tool that only helps you find reasons to proceed has a structural bias toward action. Forcing the "no" option into the output creates a check against that bias.

---

### 5. Why behavior evidence over stated attitudes?

A consistent finding across consumer product research: what users *say* they want and what they *actually do* are frequently different.

Example from the K12 research: 70%+ of parents said they were "willing to pay for AI education tools." Actual conversion rates from free trials to paid subscriptions: 10-20%. The stated willingness was 3-7x the actual behavior.

Designing the research prompts to specifically seek behavioral evidence (retention data, actual purchase behavior, usage patterns) over attitudinal evidence (survey responses, stated preferences) produces more reliable inputs for product decisions.

---

### 6. Why two depth modes instead of one?

The insight from running the first full research cycle: the 30-minute full workflow is genuinely useful for validating a direction you're already committed to exploring. But it's overkill for early-stage idea filtering, where you need a quick signal on whether something is worth pursuing at all.

The `quick` mode (two agents, ~10 min) answers: "Is there a real problem here, and is the space too crowded to enter?" That's enough to decide whether to invest in deeper research.

The `full` mode adds regulatory constraints and business model validation — the two dimensions that most often kill ideas that look good at the user/market level.

---

*Built after running a full consulting-style market research process on China's K12 AI education market. The skill is a productization of that methodology.*

---

## 设计原则

1. **假设驱动，证据开放**：先声明假设，再收集证据，不是先找支持材料
2. **行为证据优先**：用户做了什么 > 用户说了什么
3. **用户画像贯穿全程**：在 Phase 1 声明为假设，在 Phase 3 被验证或修正
4. **Reviewer/Revisor 分离**：批评和修订是两个不同的 agent，职责清晰
5. **"不进入"是正式选项**：战略建议必须评估 Go/No-go/等待 三种选项

## 文件结构

```
market-research/
  SKILL.md
  README.md
  knowledge-base/
    framework.md              # 研究框架 + 画像验证逻辑
    synthesis-guide.md        # 三轮归纳指南
    skeptic-guide.md          # Reviewer 指南
    revisor-guide.md          # Revisor 指南
    report-template.md        # 终稿模板
    research-prompts/
      users.md                # 用户需求研究提示词
      market.md               # 竞争替代研究提示词
      policy.md               # 合规约束研究提示词
      business.md             # 商业可行性研究提示词
```
