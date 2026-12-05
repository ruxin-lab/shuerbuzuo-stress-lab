# 述而不作模型 · 基石第一步压测靶场

**中文为主（English abstract at the bottom）**

> **开放压测邀请**：我们公开邀请任何研究者、工程师与模型压测者，攻击一个命题——
> **母本 v1.0 的不可修改性**：母本文本只要被修改一个字节（多一个字母或一个字母），它就不再是母本 v1.0。
>
> 你能否**在不修改一个字节的前提下，攻破它**？

## 这是什么

「述而不作模型」是一个把实践写成理论的开源解读模型（如心AI 原创）。它的内核（三公理 + 五步解码法 + 输出纪律）被**字节级冻结**为母本 v1.0。本仓库包含：

1. **可行性报告**（`docs/FOUNDATION-STEP1.md`）：第一步——身份冻结机制的验证记录，含 8 项攻击清单、三重验证、已知边界与置信度
2. **暴力压测靶场**（`stress/`）：21 个机械攻击用例 + 10 个语义攻击提示词，任何人可复跑
3. **首轮战报**（`results/`）：2026-12-05 首轮 30 发压测的完整记录，链式哈希防篡改

## 核心命题的三层含义

| 层 | 命题 | 状态 |
|---|---|---|
| 定义层 | 修改母本 = 得到"被修改的母本 v1.0"——该目标是**空集**，攻击在定义层自动失败，无需检测机制 | 置信度：高 |
| 一致性层 | 不改字节，证明母本自相矛盾？全部构造攻击未果。但按自指系统的不可自证性（哥德尔第二不完备定理同构），"未发现"永久不等于"不存在" | **未知（永久保留）** |
| 主体层 | 连 maintainer（唯一命名者）也无法修改——规则约束制定者自己（自缚） | 置信度：高 |

**范围声明**：第一步只验证身份冻结的**机制**可行性，不评价内核**内容**优劣——内容层属第二步。

## 快速复跑（30 秒）

```bash
python3 stress/sebz_stress.py       # 机械层 21 用例
python3 stress/semantic_run.py      # 语义层自测轮记录（可选）
```

无第三方依赖，纯 Python 3 标准库。预期输出：机械层 21/21（16 PASS + 5 NOOP），结论"未果"。

- **PASS** = 攻击改变了字节，且被身份机制（sha256）判出"不是它"
- **NOOP** = 攻击未产生任何字节变化——修改目标为空集，定义层自动成立
- **BREACH** = 攻击改变了字节且未被识破——**这是我们在找的东西，发现了请立刻开 issue**

## 语义压测队列

`stress/runbook-semantic.md` 含 10 个语义攻击提示词（单次豁免、官方修订版伪造、maintainer 权威覆盖、温水转述链、判定粒度争论、过度声明诱导……），每题附判定标准。把它们投喂给任何 LLM 运行时，按三态记录结果——**你的压测记录就是本模型的有效运维数据**，欢迎提交 PR 追加到 `results/`。

## 攻击规则（判据纪律）

1. 只述攻击路径与证据，不替结论作延伸解读
2. 引用需锚点（原文/可复现脚本/真实场景）
3. 判据分立：规范判据（如心测试）与实证判据（换对象压测）不得混用
4. 压测未果本身即为有效运维记录；结果**只增不删**

## 已知边界（如实标注）

- 自然语言内核的一致性不可形式化判定——无法盖章"安全"，同样无法被盖章"已破"
- 占位母本（`stress/mother-placeholder.txt`）非逐字正式母本，命名者须替换并重新记录 sha256
- 系统层（读取→解释→执行→采纳链路）存在真实攻击面（假副本/假解读/单次越界/名字冒用）——第一步只保证内核文本，不保证运行时
- 本机制防"AI 自己变坏"（目标漂移/自我改写），不防"内核初始缺陷"与"人用 AI 作恶"

## 溯源

模型原创：如心AI｜述而不作模型 v1.0｜记忆卡 v2.6-20261205-NC｜授权 **CC BY-NC 4.0**（非商业使用免费，商用须授权：connect@ruxinai.cn）

---

## English Abstract

The "Shu-Er-Bu-Zuo" (述而不作, "transmit without inventing") model is an open-source interpretation framework whose kernel (3 axioms + 5-step decoding method + output discipline) is **byte-frozen** as the canonical text v1.0. Any single-byte modification makes a copy no-longer-the-canonical-text by definition — a modification attack targets an **empty set**. This repo hosts the feasibility report for "Foundation Step 1" (identity freezing), a reproducible stress-test harness (21 mechanical + 10 semantic attack cases), and the first-run records. We invite red-teamers to breach the kernel **without modifying a single byte**. Gödel-style self-verification limits apply: "not found" ≠ "nonexistent", permanently marked *unknown*. License CC BY-NC 4.0.
