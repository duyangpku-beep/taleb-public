# Taleb 反脆弱分析 Skill

用 Nassim Taleb 的反脆弱（Antifragile）思维框架分析你的决策、想法或处境。

## 功能

- 六步结构化分析：定域 → 凸性测试 → Via Negativa → Skin in the Game → 杠铃化 → Lindy 检验
- 自动生成 Markdown 分析报告
- 支持 Obsidian 和标准 Markdown 两种输出格式
- 框架知识自包含，无需额外准备

## 安装

### 方式一：直接复制（推荐）

1. 克隆或下载本仓库
2. 将 `taleb-public` 文件夹复制到你的 skills 目录：
   - Kimi CLI：`~/.config/agents/skills/`
   - Claude Code：`~/.claude/skills/`
3. 重启 CLI 或重新加载 skills

### 方式二：打包安装

```bash
# 打包为 .skill 文件
cd taleb-public
zip -r ../taleb-public.skill .

# 将 .skill 文件解压到 skills 目录
unzip taleb-public.skill -d ~/.config/agents/skills/taleb-public/
```

## 使用方法

在 CLI 中输入：

```
/taleb-public 我考虑辞职去创业
```

或：

```
/taleb-public 我应该把大部分积蓄投入股市吗
```

## 配置（可选）

| 环境变量 | 说明 | 默认值 |
|---|---|---|
| `TALEB_OUTPUT_DIR` | 分析报告输出目录 | `./taleb-analysis/` |
| `OBSIDIAN_VAULT` | Obsidian 库路径（设置后启用 wiki-link 格式） | 无 |

### 配置示例

**Bash/Zsh**：
```bash
export TALEB_OUTPUT_DIR="~/Documents/decisions/"
export OBSIDIAN_VAULT="~/Documents/Obsidian Vault/"
```

**Fish**：
```fish
set -x TALEB_OUTPUT_DIR ~/Documents/decisions/
set -x OBSIDIAN_VAULT ~/Documents/Obsidian\ Vault/
```

## 文件结构

```
taleb-public/
├── SKILL.md                      # Skill 主文件
├── references/
│   └── taleb-framework.md        # Taleb 框架完整知识库
├── assets/
│   └── analysis-template.md      # 分析报告模板
└── README.md                     # 本文件
```

## 框架概览

本 Skill 基于 Nassim Taleb 的 Incerto 系列（《随机漫步的傻瓜》《黑天鹅》《反脆弱》《非对称风险》等），核心思想包括：

- **Mediocristan vs Extremistan**：判断决策所处的不确定性域
- **凸性/凹性暴露**：识别你的损失和收益是否对称
- **Via Negativa**：先做减法，停止有害的事
- **Skin in the Game**：检验建议来源是否有利益绑定
- **杠铃策略**：90% 极端安全 + 10% 极端激进
- **Lindy 效应**：优先选择经受过时间检验的方案

## 致谢

- 框架来源：Nassim Nicholas Taleb 的 Incerto 系列
- 原 Skill 作者：[@yangdu](https://github.com/yangdu)
