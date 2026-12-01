# define-before-use：先定义，后使用

一个让 AI 在写作和审查文本时管好术语的技能：多个领域都懂的词、读者本行的基础词直接用，其他业界术语先给定义和出处，业界没有的词先写出明确定义，论文和产品等名字首次出现时援引原文。本 README 也遵守这条规则。

## 术语

下面这些词只在 AI 编程工具这一较窄领域中使用，所以先给定义和出处。出处均于 2026-12-01 打开原文核对；中文译文为本仓库所译，不是官方译文。

| 术语 | 定义 | 出处 |
| --- | --- | --- |
| 技能（skill） | “A skill is a directory containing, at minimum, a `SKILL.md` file”，即至少包含一个 `SKILL.md` 文件的目录 | [Agent Skills Specification](https://agentskills.io/specification)，“Directory structure”节 |
| `SKILL.md` | 技能目录中的必需文件；“must contain YAML frontmatter followed by Markdown content”，即由 YAML 头部和其后的 Markdown 正文组成 | [Agent Skills Specification](https://agentskills.io/specification)，“SKILL.md format”节 |
| Claude Code | Anthropic 的产品，从 `~/.claude/skills/<skill-name>/SKILL.md` 加载个人技能 | [Claude Code 文档：Skills](https://code.claude.com/docs/en/skills)，“Where skills live”节 |
| Codex | OpenAI 的产品，从 `$HOME/.agents/skills` 加载用户级技能 | [Codex 文档：Skills](https://developers.openai.com/codex/skills)，“Where Codex loads local skills”节 |
| `CLAUDE.md` | “markdown files that give Claude persistent instructions”，Claude Code 在每个会话开始时读取；用户级文件为 `~/.claude/CLAUDE.md` | [Claude Code 文档：Memory](https://code.claude.com/docs/en/memory) |
| `AGENTS.md` | “A simple, open format for guiding coding agents”；Codex 的全局文件为 `~/.codex/AGENTS.md`，Codex 在开始任何工作前读取 | [agents.md](https://agents.md)；[Codex 文档：AGENTS.md](https://developers.openai.com/codex/guides/agents-md)，“Global scope”节 |

## 三级术语

本技能把术语分为三级（本仓库定义）：

| 级别 | 是什么 | 怎么处理 |
| --- | --- | --- |
| 通用术语 | 有业界定义，并且在多个专业领域都按同一含义默认使用的术语，如 HTTPS、CPU、平均值；或者能确定目标读者（文本写给谁看）时，读者所在领域的综述或入门教材中不加解释直接使用的术语，如写给量子纠错研究者时的“码距” | 直接用，不写定义，不写出处 |
| 窄领域术语 | 有业界定义，但不属于上一级的术语，如 W3C Navigation Timing 规范中的 duration；又如写给量子纠错研究者时，从机器学习借来的 early-exit | 首次使用前写出业界定义和出处；出处须打开原文核对过，否则标【未核实】 |
| 自定义术语 | 业界没有可用定义，由作者自己起名或自己赋予含义的术语 | 先检索，确认业界没有现成名称；再在首次使用前写出标注“本文定义”的定义 |

拿不准属于通用术语还是窄领域术语时，按窄领域术语处理。

## 专有名称

专有名称指某篇论文、某个产品、某个算法或系统、某个机构的名字（本仓库据 ISO 1087:2019 第 3.2.8 条“个体概念”定义）。它不按术语分级，不写定义；正文首次出现时援引原文，上下文看不出它是什么时补一个类别词，例如“Relay-BP 译码器（Müller 等，2025，arXiv:2506.01779）”。摘要中可以不援引。

## 其他规则

- 定义写在首次使用之前，或在首次使用的同一句内。“见第 3 节”“下文将定义”、只给英文对应词、只举例子，都不算定义。
- 窄领域术语照用业界定义，不改含义。多个定义冲突时，按“标准 > 官方文档 > 原始论文 > 权威教材”的优先级选一个。维基百科、博客、大模型输出只作线索，本身不算出处。
- 不凭记忆补写条款号、页码、DOI。
- 改写结果可以直接使用，不留“［请填写……］”这类空位：查不到的内容，改成不依赖它的说法，并在正文之外说明缺什么。

技能有两个工作流：**写**（先列出全部术语并定级，写完逐个复核）和**审 / 改**（按十类问题列出违规表，再给出改后版本）。完整规则见 [`skills/define-before-use/SKILL.md`](skills/define-before-use/SKILL.md)。

这是一个独立技能，不依赖其他任何技能。

## 示例

原句：

> 用 HTTPS 打开首页和帮助页，分别用时 1.3 秒和 1.8 秒，满足双页两秒达标。

问题：“打开用时”没说从哪一刻量到哪一刻；“双页两秒达标”是自己起的名称，没有定义，而且可以理解为“每页各不超过 2 秒”（达标），也可以理解为“两页合计不超过 2 秒”（不达标）。HTTPS 是通用术语，不用处理。

改后：

> 页面加载用时，指 W3C Navigation Timing Level 2 第 3.1 节定义的 duration，即从浏览器开始打开该页面，到页面加载完成事件处理完毕为止的时间。用 HTTPS 访问首页和帮助页，页面加载用时分别为 1.3 秒和 1.8 秒，每页都不超过 2 秒。

## 安装

```bash
git clone https://github.com/YuChenSSR/define-before-use.git

# Claude Code
mkdir -p ~/.claude/skills
cp -r define-before-use/skills/define-before-use ~/.claude/skills/

# Codex
mkdir -p ~/.agents/skills
cp -r define-before-use/skills/define-before-use ~/.agents/skills/
```

想随仓库更新，可以把 `cp -r` 换成符号链接，例如 `ln -s "$PWD/define-before-use/skills/define-before-use" ~/.claude/skills/define-before-use`。Claude Code 和 Codex 的文档都说明支持符号链接的技能目录。

## 让规则每次都生效（可选）

技能默认由模型根据描述自行决定是否调用，不保证每次触发。要让规则每次都生效，把下面这段追加到 `~/.claude/CLAUDE.md`（Claude Code）或 `~/.codex/AGENTS.md`（Codex）。用于 Codex 时，把路径换成 `~/.agents/skills/define-before-use/SKILL.md`。

```markdown
## 术语规则（每次都生效）

所有回复和文档都遵守 skill `define-before-use`（~/.claude/skills/define-before-use/SKILL.md），按术语的通用程度和读者所在领域分三级处理：

- 通用术语（有业界定义，并在多个领域都按同一含义默认使用，如 HTTPS、CPU；或目标读者所在领域的基础术语）：直接用，不写定义和出处。
- 窄领域术语（有业界定义，但不属于上一类）：首次使用前写出业界定义和出处；出处须在当前会话打开原文核对，否则标【未核实】，不凭记忆补写条款号、页码、DOI。
- 自定义术语（业界没有）：首次使用前写出标注“本文定义”的定义。
- 专有名称（论文、产品、算法、机构的名字）：不写定义，正文首次出现时援引原文（论文写作者、年份、arXiv 编号或 DOI）。
- 拿不准是通用还是窄领域时，按窄领域处理。改写结果不留空位让用户填写：查不到的内容，改成不依赖它的说法，并在正文之外说明缺什么。

写文档、写 skill、审查已有文本之前，先调用该 skill，读取完整规则与工作流。
```

## 引文说明

技能文件中引用的 ISO 1087:2019 定义，按 [iTeh Standards 公开的预览样本](https://cdn.standards.iteh.ai/samples/62330/aa6fcc8f52e34cf39acee86fa098fc22/ISO-1087-2019.pdf) 逐字核对，版权归 ISO 所有。标准页面：<https://www.iso.org/standard/62330.html>。

## 许可证

[MIT](LICENSE)。技能文件中引用的 ISO 定义不在此许可范围内，版权归 ISO 所有。

## English summary

`define-before-use` is a standalone agent skill (a directory with a `SKILL.md` file, per the [Agent Skills Specification](https://agentskills.io/specification)) for Claude Code and Codex. It sorts terms into three tiers: terms used across many fields, and basic terms of the target reader's own field, are used as-is, with no definition or citation; other industry terms get their industry definition and a precise, verified citation before first use; terms with no industry definition get an explicitly labelled own definition before first use. Proper names (papers, products, algorithms, organisations) are not defined but cited at first mention in the body. Rewritten text must be usable as delivered, with no fill-in-the-blank placeholders. The skill text is in Chinese. Licensed under MIT; quoted ISO definitions remain © ISO.
