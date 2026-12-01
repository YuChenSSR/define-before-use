# define-before-use：先定义，后使用

## 术语（先读）

本 README 遵守它所发布的规则：每个术语先定义、后使用，并给出处。下表出处均于 2026-12-01 打开原文核对；中文译文为本仓库所译，不是官方译文。

| 术语 | 定义 | 出处 |
| --- | --- | --- |
| 概念 | “unit of knowledge created by a unique combination of characteristics”，即由特征的唯一组合构成的知识单元 | ISO 1087:2019，3.2.7 |
| 定义 | “representation of a concept by an expression that describes it and differentiates it from related concepts”，即用一个表述来表示某个概念，这个表述描述该概念，并把它与相关概念区分开 | ISO 1087:2019，3.3.1 |
| 术语 | 指称某一专业领域中某个概念的词或短语，包括缩写和作者自己起的名称 | 本仓库定义 |
| 出处 | 让读者能找到某个定义原文的来源说明，写到条款号、章节号或页码 | 本仓库定义 |
| 技能（skill） | “A skill is a directory containing, at minimum, a `SKILL.md` file”，即至少包含一个 `SKILL.md` 文件的目录 | [Agent Skills Specification](https://agentskills.io/specification)，“Directory structure”节 |
| `SKILL.md` | 技能目录中的必需文件；“must contain YAML frontmatter followed by Markdown content”，即由 YAML 头部和其后的 Markdown 正文组成 | [Agent Skills Specification](https://agentskills.io/specification)，“SKILL.md format”节 |
| Claude Code | Anthropic 的产品，从 `~/.claude/skills/<skill-name>/SKILL.md` 加载个人技能 | [Claude Code 文档：Skills](https://code.claude.com/docs/en/skills)，“Where skills live”节 |
| Codex | OpenAI 的产品，从 `$HOME/.agents/skills` 加载用户级技能 | [Codex 文档：Skills](https://developers.openai.com/codex/skills)，“Where Codex loads local skills”节 |
| `CLAUDE.md` | “markdown files that give Claude persistent instructions”，Claude Code 在每个会话开始时读取；用户级文件为 `~/.claude/CLAUDE.md` | [Claude Code 文档：Memory](https://code.claude.com/docs/en/memory) |
| `AGENTS.md` | “A simple, open format for guiding coding agents”；Codex 的全局文件为 `~/.codex/AGENTS.md`，Codex 在开始任何工作前读取 | [agents.md](https://agents.md)；[Codex 文档：AGENTS.md](https://developers.openai.com/codex/guides/agents-md)，“Global scope” |

## 这个技能做什么

让 AI 写作或审查文本时守住两件事：

1. **顺序**：读者未必认识的术语，定义必须出现在首次使用之前，或在首次使用的同一句内。“见第 3 节”“下文将定义”这类话、只给英文对应词、只举例子，都不算定义。
2. **出处**：
   - 业界已有定义的，照用业界定义，不改含义，并写明出处。多个定义冲突时，按“标准 > 官方文档 > 原始论文 > 权威教材”的优先级选一个。维基百科、博客、大模型输出只作线索，本身不算出处。
   - 业界没有的，先写出标注“本文定义”的定义，再使用。起新名之前，先用中英文检索，确认业界没有现成名称。
   - 没有在当前会话打开原文核对的出处，标【未核实】，不凭记忆补写条款号、页码、DOI。

它有两个工作流：**写**（先建术语台账，逐行检查“定义在前、出处非空”）和**审 / 改**（按七类问题列出违规表）。完整规则见 [`skills/define-before-use/SKILL.md`](skills/define-before-use/SKILL.md)。该文件第 0 节先定义它自己用到的全部术语，每一条只用到前面已定义的词。

这是一个独立技能，不依赖其他任何技能。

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

所有回复和文档都遵守 skill `define-before-use`（~/.claude/skills/define-before-use/SKILL.md）：

- 新术语先定义、后使用：定义出现在首次使用之前，或在首次使用的同一句内。
- 每个术语都有出处：业界已有的，按业界定义并写明出处；业界没有的，先给出标注“本文定义”的定义，再使用。
- 出处原文未在当前会话中打开核对的，标【未核实】；不凭记忆补写条款号、页码、DOI。

写文档、写 skill、审查已有文本之前，先调用该 skill，读取完整规则与工作流。
```

## 引文说明

技能文件中引用的 ISO 1087:2019 定义，按 [iTeh Standards 公开的预览样本](https://cdn.standards.iteh.ai/samples/62330/aa6fcc8f52e34cf39acee86fa098fc22/ISO-1087-2019.pdf) 逐字核对，版权归 ISO 所有。标准页面：<https://www.iso.org/standard/62330.html>。

## 许可证

[MIT](LICENSE)。技能文件中引用的 ISO 定义不在此许可范围内，版权归 ISO 所有。

## English summary

`define-before-use` is a standalone agent skill (a directory with a `SKILL.md` file, per the [Agent Skills Specification](https://agentskills.io/specification)) for Claude Code and Codex. It makes the agent (1) define every term the reader may not know before its first use, and (2) give every term a source: the industry definition with a precise citation, or an explicitly labelled own definition when no industry definition exists. Sources not opened in the current session must be marked as unverified. The skill text is in Chinese. Licensed under MIT; quoted ISO definitions remain © ISO.
