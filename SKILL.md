---
name: taleb-public
description: "用 Nassim Taleb 的反脆弱框架分析想法、决策或处境，生成结构化分析报告并保存为 Markdown 文件。支持 Obsidian 和标准 Markdown 两种输出格式。适用于需要评估不确定性决策、识别脆弱性来源、设计反脆弱策略的场景。触发方式：/taleb-public [你的决策或想法描述]"
user-invocable: true
allowed-tools: Read, Write, Edit, MultiEdit, Bash, Glob
argument-hint: "[想法/决策描述，例如：/taleb-public 我考虑辞职去创业]"
---

# Taleb 反脆弱分析 Skill（公开版）

接收用户描述的一个**想法、决策或处境**，用 Nassim Taleb 的完整思维框架进行结构化分析，并将结论保存为 Markdown 文件。

---

## 配置说明

本 Skill 支持以下环境变量（均为可选）：

| 变量名 | 说明 | 默认值 |
|---|---|---|
| `TALEB_OUTPUT_DIR` | 分析文件输出目录 | `./taleb-analysis/` |
| `OBSIDIAN_VAULT` | Obsidian 库根目录路径 | 未设置则不使用 Obsidian 格式 |

**Obsidian 用户**：设置 `OBSIDIAN_VAULT=/path/to/your/vault`，输出将使用 Obsidian wiki-link 格式 `[[...]]`。

**非 Obsidian 用户**：无需设置任何变量，输出使用标准 Markdown 格式。

---

## Step 1 — 加载框架知识

读取内嵌的 Taleb 框架知识：
```
references/taleb-framework.md
```

如果文件读取失败，使用内置的简化框架知识继续分析（不中断流程）。

---

## Step 2 — 理解想法

提取 `$ARGUMENTS` 中的想法/决策/处境。如果描述不清晰，**直接基于字面意思分析**，不要追问（用户可以在结果出来后再迭代）。

---

## Step 3 — 六步框架分析

按以下六步逐一分析，每步给出**判断 + 具体理由**（基于用户描述的情境）。分析时参考 `references/taleb-framework.md` 中的框架知识。

### 第1步：定域
这个决策/想法发生在哪个域？
- **Mediocristan**：结果服从正态分布，极端值影响有限
- **Extremistan**：结果由少数极端事件主宰
- 判断依据是什么？这个判断对策略有何影响？

### 第2步：凸性测试
我的暴露是凸型还是凹型？
- **最坏情况**：损失上限是多少？是否可承受？是否不可逆？
- **最好情况**：收益上限是多少？是否远大于代价？
- **结论**：当前结构是凸型（反脆弱）、线性（强健）还是凹型（脆弱）？

### 第3步：Via Negativa（否定先行）
在考虑"做什么"之前，先排除：
- 什么已知有害，应该立即停止？
- 不作为是否比某个行动更好？
- 有哪些"看似必要"实际上是医源性伤害的干预？

### 第4步：Skin in the Game 检验
- 谁在影响这个决策？（自己、他人建议、市场信号）
- 影响者如果判断错误，有代价吗？
- 有无利益绑定缺失的"专家建议"需要打折扣？

### 第5步：杠铃化
当前的资源/风险配置是否过于集中在中间地带？
- 能否设计出：极安全的底仓（90%） + 小规模高风险探索（10%）？
- 具体怎么拆分？

### 第6步：Lindy 检验
- 核心方法/原则是否经过时间检验？活了多久？
- 有什么经过时间检验的替代方案被忽视了？

---

## Step 4 — 综合判断

给出一个简短的**总体判断**：

```
【当前状态】：脆弱 / 强健 / 反脆弱（+简要理由）
【最大风险点】：[最值得警惕的一个脆弱来源]
【核心建议】：[1-3条可立即执行的行动]
【需要放弃的】：[Via Negativa：建议停止的事]
```

---

## Step 5 — 保存分析文件

### 5.1 确定输出目录

读取环境变量 `TALEB_OUTPUT_DIR`：
- 已设置 → 使用指定路径
- 未设置 → 默认 `./taleb-analysis/`

如果目录不存在，创建它：
```bash
mkdir -p "$TALEB_OUTPUT_DIR"
```

### 5.2 生成文件名

格式：`YYYY-MM-DD-[关键词].md`

- 从用户输入中提取 2-4 字关键词
- 文件名示例：`2026-05-05-辞职创业.md`

### 5.3 渲染文件内容

使用 `assets/analysis-template.md` 模板，替换以下占位符：

| 占位符 | 内容 |
|---|---|
| `{{DATE}}` | 当前日期 YYYY-MM-DD |
| `{{TOPIC}}` | 2-4字关键词 |
| `{{TITLE}}` | 想法标题 |
| `{{USER_INPUT}}` | 用户原始输入 |
| `{{STATUS}}` | 当前状态（脆弱/强健/反脆弱）|
| `{{MAX_RISK}}` | 最大风险点 |
| `{{ADVICE}}` | 核心建议 |
| `{{NEGATIVA}}` | 需要放弃的事 |
| `{{STEP1}}` ~ `{{STEP6}}` | 六步分析内容 |

### 5.4 链接格式适配

检查环境变量 `OBSIDIAN_VAULT`：
- **已设置**（Obsidian 用户）：在文件末尾添加 Obsidian wiki-link 引用
  ```markdown
  *框架参考：[[taleb-framework]]*
  ```
- **未设置**（标准 Markdown 用户）：使用普通文本引用
  ```markdown
  *分析框架：Taleb 反脆弱决策框架*
  ```

### 5.5 写入文件

将渲染后的内容写入输出目录：
```
$TALEB_OUTPUT_DIR/YYYY-MM-DD-[关键词].md
```

---

## Step 6 — 向用户输出结果

输出格式：

```
✅ Taleb 分析完成

文件已保存：$TALEB_OUTPUT_DIR/YYYY-MM-DD-[关键词].md

【当前状态】脆弱 / 强健 / 反脆弱
【最大风险】...
【核心建议】
  1. ...
  2. ...
【立即停止】...

---
如果用户想深入某一步，可继续对话迭代。
如需调整输出目录，请设置环境变量 TALEB_OUTPUT_DIR。
```

---

## 附录：框架文件快速参考

如需深入了解某个概念，读取 `references/taleb-framework.md` 中的对应章节：

| 分析步骤 | 参考章节 |
|---|---|
| 定域 | 一、世界观：两种世界 |
| 凸性测试 | 二、核心三元组 |
| Via Negativa | 三、认识论：Via Negativa / 四、工具4 |
| Skin in the Game | 三、认识论：Skin in the Game |
| 杠铃化 | 四、工具1：杠铃策略 |
| Lindy 检验 | 四、工具5：Lindy 效应 |
