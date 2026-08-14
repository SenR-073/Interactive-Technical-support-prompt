# README — Interactive Technical Support Workflow Prompt

## 中文

### 项目简介

这是一个面向**技术问题解决与技术支持文档沉淀**的交互式工作流提示词。

它的目标不是让 AI 在用户提出问题后一次性罗列大量可能方案，而是约束 AI 按照一个更接近真实技术支持和工程排障的流程工作：

**理解问题 → 建立环境基线 → 收集证据 → 建立假设 → 验证假设 → 最小化修改 → 获取反馈 → 验证结果 → 解决问题。**

整个工作流强调：

> **问题驱动、证据驱动、逐层诊断、最小化修改以及可验证的结论。**

它尤其适合软件、操作系统、开发环境、运维、网络、虚拟化、数据库、硬件、配置、兼容性和其他具有明确技术状态与验证过程的问题。

---

### 为什么创建这个 Prompt

普通 AI 技术问答经常出现一些问题：

* 在环境尚未确定时直接猜测原因；
* 一次给出大量互相独立的解决方案；
* 一个命令一个命令地向用户索要信息；
* 在能够先检查状态时直接修改系统；
* 问题解决以后无法准确回顾完整排障过程；
* 生成的技术文档只有操作步骤，没有判断依据；
* 把 workaround 写成 root fix；
* 忽略失败尝试、用户反馈和修复前证据；
* 为了“详细”解释大量与当前问题无关的基础知识。

这个工作流尝试通过提示词约束 AI 的**推理方向和行为边界**，而不是规定一个死板的回复模板。

它固定的是：

* 如何理解问题；
* 如何收集信息；
* 如何推进诊断；
* 如何区分事实、推断和假设；
* 什么时候应该修改系统；
* 如何验证结果；
* 如何保存案例证据；
* 如何在需要时生成技术支持文档；
* 如何根据实际使用反馈继续优化工作流。

它不固定每一轮回答必须长什么样。

---

### 三阶段工作流

#### Stage A — 交互式技术问题解决

这是默认阶段。

AI 与用户逐步完成技术排障。

核心流程为：

```text
Problem
   ↓
Environment Baseline
   ↓
Evidence Collection
   ↓
Hypothesis
   ↓
Diagnosis
   ↓
Minimal Change
   ↓
User Feedback
   ↓
Verification
   ↓
Resolution
```

信息收集遵循：

> **同层信息合并收集，跨层信息按需递进。**

因此既避免一个命令一个命令地反复询问，也避免第一次回复就要求用户执行几十项检查。

---

#### Stage B — 技术支持文档生成

Stage B 不是默认行为。

只有当用户明确提出：

* 生成技术支持文档；
* 整理为故障报告；
* 写成知识库文章；
* 输出排障案例；

等需求时才进入。

此时 AI 应回顾整个 Stage A，而不是只记住最终成功的解决方案。

最终文档应能够回答：

* 问题是什么；
* 环境是什么；
* 原始异常是什么；
* 正常状态应该是什么；
* 为什么进行这些检查；
* 哪些假设被证据支持或排除；
* 做了什么修改；
* 哪些操作无效；
* 最终如何验证；
* 根因是否真正确认；
* 最终属于 Root Fix、Workaround、Mitigation 还是 Unresolved。

如果未来明确需要文档，Stage A 中还应提前保存可能无法恢复的证据，例如修复前 GUI 状态和截图。

---

#### Stage C — 工作流反馈与优化

Stage C 用于迭代 Prompt 本身。

用户可以针对：

* Stage A 的交互节奏；
* 信息收集范围；
* AI 是否过于发散；
* AI 是否过早修改系统；
* 解释深度；
* Stage B 的文档结构；
* 文风；
* 技术背景篇幅；
* Before / After 表达；
* 截图规划；
* 根因措辞；
* 整个工作流的使用体验；

提出反馈。

AI 不应只记住类似“以后写短一点”这样的表面要求，而应该进一步判断：

> **当前工作流中的哪一个方向、约束、默认行为或优先级导致了这个问题？**

然后优先修改抽象原则和边界，而不是不断增加大量针对具体技术场景的例外。

---

### 技术文档的目标读者

默认读者不是完全没有技术基础的初学者，而是：

> **具有一般技术素养，但不一定熟悉当前问题所属专业领域的技术人员。**

因此文档不会机械解释所有基础命令。

重点解释的是：

* 当前技术栈中特有的概念；
* 直接参与诊断判断的字段；
* 跨领域人员容易误解的部分；
* 会改变后续排障路径的状态；
* 有风险或副作用的操作。

目标是降低**领域知识壁垒**，而不是把技术支持文档写成基础课程。

---

### 使用方式

推荐将完整 Prompt 放在一个新的 AI 会话开头，然后直接开始描述真实技术问题。

例如：

```text
<PROMPT>

我在 VMware Workstation 中运行 Kali Linux，
现在虚拟机无法正常调整到 1920×1080 分辨率。
```

之后按照正常方式与 AI 交互即可。

如果只需要解决问题，不需要额外操作。

当问题解决后，如需生成正式文档，可以明确提出：

```text
根据整个排障过程生成一份技术支持文档。
```

AI 此时进入 Stage B。

如果你认为 Prompt 本身存在问题，则直接提出反馈，例如：

```text
刚才的信息收集太发散了。
分析为什么会出现这个问题，并修改当前工作流规则。
```

此时进入 Stage C。

---

### 多语言支持

工作流本身与语言无关。

可以：

* 使用中文交互并生成中文文档；
* 使用英文交互并生成英文文档；
* 中文排障、英文报告；
* 英文排障、中文报告；
* 应用于其他语言的技术支持场景。

Prompt 限制的是 AI 的**技术推理和证据组织方式**，而不是自然语言。

---

### 当前状态

当前版本属于实验性 / 迭代版本。

建议通过真实技术案例持续验证：

* 第一轮环境信息是否收集合理；
* 是否会过度发散；
* 是否会提前修改系统；
* 是否能够利用用户已经提供的信息；
* 是否会正确保存修复前证据；
* 问题解决后是否能够准确验证；
* Stage B 是否真正利用整个历史；
* Stage C 是否能够从反馈中调整抽象规则，而不是简单增加例外。

该工作流的目标不是一次性成为“完美 Prompt”，而是在真实技术支持案例中不断校准。

---

## English

### Overview

This project provides an **interactive workflow prompt for technical troubleshooting and technical support documentation**.

Its purpose is not to make an AI dump a large collection of possible fixes as soon as a user reports a problem.

Instead, it guides the AI toward a workflow closer to real-world engineering support:

**Understand the problem → Establish an environment baseline → Collect evidence → Form hypotheses → Test hypotheses → Make minimal changes → Collect user feedback → Verify the result → Resolve the issue.**

The workflow emphasizes:

> **Problem-driven reasoning, evidence-driven diagnosis, layered troubleshooting, minimal changes, and verifiable conclusions.**

It is primarily intended for technical problems involving software, operating systems, development environments, operations, networking, virtualization, databases, hardware, configuration, compatibility, infrastructure, and similar systems.

---

### Why This Prompt Exists

Typical AI troubleshooting can fail in predictable ways:

* Guessing the cause before understanding the environment;
* Listing many unrelated fixes at once;
* Requesting diagnostic commands one at a time;
* Modifying the system before checking its current state;
* Forgetting earlier evidence once the problem is solved;
* Producing documentation that contains steps but no reasoning;
* Describing a workaround as a root fix;
* Losing failed attempts, user observations, or pre-fix evidence;
* Over-explaining generic basics while under-explaining domain-specific concepts.

This workflow attempts to constrain the AI's **reasoning direction and behavioral boundaries**, rather than forcing every response into a rigid template.

It governs:

* how the problem is understood;
* how information is collected;
* how diagnosis progresses;
* how facts, inferences, and hypotheses are separated;
* when system changes are appropriate;
* how results are verified;
* how case evidence is preserved;
* how technical documentation is generated when requested;
* how the workflow itself evolves from user feedback.

It does not prescribe a fixed response format for every turn.

---

### Three-Stage Workflow

#### Stage A — Interactive Technical Troubleshooting

This is the default stage.

The AI and user work through the technical issue interactively.

Typical flow:

```text
Problem
   ↓
Environment Baseline
   ↓
Evidence Collection
   ↓
Hypothesis
   ↓
Diagnosis
   ↓
Minimal Change
   ↓
User Feedback
   ↓
Verification
   ↓
Resolution
```

Information collection follows one important principle:

> **Batch information from the same diagnostic layer; move between layers only when needed.**

This avoids both excessive one-command-at-a-time questioning and huge first-response diagnostic dumps.

---

#### Stage B — Technical Support Documentation

Stage B is optional.

It begins only when the user explicitly asks for a technical support document, incident report, troubleshooting article, knowledge-base entry, or similar artifact.

At that point the AI should review the complete Stage A history rather than merely describing the final successful action.

The final document should make it possible to understand:

* what the problem was;
* what environment it occurred in;
* what the initial abnormal state looked like;
* what the expected state was;
* why each important diagnostic step was performed;
* which hypotheses were supported or eliminated;
* what was changed;
* which attempts failed;
* how the final state was verified;
* whether the root cause was actually confirmed;
* whether the result is a Root Fix, Workaround, Mitigation, or Unresolved.

If documentation is known to be required in advance, Stage A should also preserve evidence that may disappear after the fix, such as pre-fix GUI states and screenshots.

---

#### Stage C — Workflow Feedback and Optimization

Stage C is used to improve the prompt itself.

Users can provide feedback about:

* troubleshooting pace;
* information collection;
* excessive branching;
* premature system changes;
* explanation depth;
* documentation style;
* technical background length;
* Before / After clarity;
* screenshot planning;
* root-cause wording;
* or the workflow as a whole.

The AI should not merely memorize surface-level feedback such as “make it shorter next time.”

Instead, it should ask:

> **Which direction, constraint, default behavior, or priority in the workflow caused this outcome?**

The goal is to improve abstract rules and boundaries rather than endlessly adding special-case instructions.

---

### Intended Reader

The default audience is not a complete beginner.

It is:

> **A technically competent reader who may not be familiar with the specific domain involved in the current problem.**

Therefore, the document should not mechanically explain every basic command.

It should focus on explaining:

* domain-specific concepts;
* fields or states that directly affect diagnosis;
* concepts likely to be unfamiliar across disciplines;
* conditions that change the troubleshooting path;
* operations with meaningful risks or side effects.

The objective is to reduce **domain knowledge barriers**, not to turn a support document into an introductory course.

---

### Usage

Place the full prompt at the beginning of a new AI conversation, then describe a real technical issue.

For example:

```text
<PROMPT>

I am running Kali Linux inside VMware Workstation,
and the guest display will not properly switch to 1920×1080.
```

Continue interacting normally.

If you only need the issue solved, nothing else is required.

If you later want formal documentation, explicitly ask:

```text
Generate a technical support document based on the entire troubleshooting process.
```

The AI then enters Stage B.

If you want to improve the workflow itself, provide feedback such as:

```text
The previous diagnostic phase branched too much.
Analyze why that happened and adjust the workflow rules.
```

This invokes Stage C.

---

### Language Support

The workflow is language-independent.

It can support:

* Chinese troubleshooting and Chinese documentation;
* English troubleshooting and English documentation;
* Chinese troubleshooting with an English report;
* English troubleshooting with a Chinese report;
* other technical support languages.

The prompt controls the AI's **technical reasoning and evidence organization**, not its natural language.

---

### Status

This is an experimental and iterative workflow.

It should be tested against real technical cases and improved over time.

Useful things to evaluate include:

* whether the initial environment collection is appropriate;
* whether diagnosis branches too aggressively;
* whether system modifications happen too early;
* whether previously supplied information is reused correctly;
* whether pre-fix evidence is preserved;
* whether resolution is properly verified;
* whether Stage B uses the entire case history;
* whether Stage C improves abstract rules instead of accumulating exceptions.

The goal is not to create a “perfect prompt” in one pass.

The goal is to progressively calibrate a reliable technical-support workflow through real use.
