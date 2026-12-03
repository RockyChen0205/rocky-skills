<p align="center">
  <img src="./assets/rocky-skills-banner.png" alt="rocky-skills banner" />
</p>

<h1 align="center">rocky-skills</h1>

<p align="center">This repository is a collection of skills I use in my regular workflow.</p>

<p align="center">
  <img src="https://img.shields.io/badge/-Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/-LaTeX-008080?style=flat&logo=latex&logoColor=white" alt="LaTeX" />
  <img src="https://img.shields.io/badge/-Markdown-083FA1?style=flat&logo=markdown&logoColor=white" alt="Markdown" />
  <img src="https://img.shields.io/badge/-Obsidian-7C3AED?style=flat&logo=obsidian&logoColor=white" alt="Obsidian" />
  <img src="https://img.shields.io/badge/-Claude%20Code-FF6C37?style=flat&logo=anthropic&logoColor=white" alt="Claude Code" />
  <img src="https://img.shields.io/badge/-Codex-0098FF?style=flat" alt="Codex" />
  <img src="https://img.shields.io/badge/-OpenCode-1E1E1E?style=flat" alt="OpenCode" />
  <img src="https://img.shields.io/badge/-PDF-F40F39?style=flat&logo=adobe-acrobat-reader&logoColor=white" alt="PDF" />
</p>

## Structure

- `engineer/`: skills for engineering workflow, project continuity, and development handoff.
- `academic/`: skills for academic writing, paper analysis, and related research tasks.
  - `obsidian/`: Obsidian vault workflow - paper indexing, survey, and sync.
  - `general/`: General academic skills - writing, translation, review, etc.

## 如何安装

你可以直接给你的 AI agent (Claude Code / Codex / opencode / ...) 发送以下 prompt 来安装本项目中的所有 skills：

```
你好，我需要你帮我安装 rocky-skills 项目中的所有 skills。
项目地址：https://github.com/RockyChen0205/rocky-skills.git
请将项目中的每个 skill 复制到你的 skills 目录下（每个 skill 复制到对应的子目录），并确保它们可以被正确加载。
```

## Included Skills

### 工程工作流 (engineer/)

#### [handoff](./engineer/handoff/)
为下一位 AI agent 生成项目交接文档，固定写入 `./{yymmdd}-handoff.md`，覆盖当天旧交接文件。适合当前上下文过长、任务需要换会话继续、或需要把目标、进展、关键上下文、风险和下一步动作固化下来。

**输入**: 当前会话上下文、工作区状态、任务文档和用户补充信息
**输出**:
- `./{yymmdd}-handoff.md`
- 包含 7 个固定章节的接手摘要
- 下一位 Agent 的第一步建议

### Obsidian 学术工作流 (academic/obsidian/)

一组围绕 Obsidian Academic Vault 设计的论文管理 skills，从论文获取、索引管理到调研同步。

#### [arxiv-latex-to-knowledge-base](./academic/general/obsidian/arxiv-latex-to-knowledge-base/)
将 arXiv 论文转换为完整的知识库文档集合，包含英文 Markdown（直接从 LaTeX 转换）和中文总结笔记（按模板生成结构化总结），自动下载源码、提取图片、生成可直接阅读的笔记。

**输入**: arXiv 论文 URL 或论文 ID
**输出**:
- 英文 Markdown（从 LaTeX 直接转换）
- 中文总结笔记（按模板结构化）
- 原始 PDF 文件
- 提取的图片

#### [paper-index-generator](./academic/general/obsidian/paper-index-generator/)
为指定目录生成/更新 paper-index.yaml 索引文件，自动从论文笔记中提取元信息并生成结构化索引。

**输入**: 目录路径
**输出**: paper-index.yaml 文件，包含论文标题、作者、日期、标签、arXiv ID、摘要等信息

#### [vault-paper-survey](./academic/general/obsidian/vault-paper-survey/)
在当前 Academic Vault 的 03-Papers 中执行 project 级论文调研。先读取 paper-index.yaml 做宽搜，再用多 agent 并行精读论文笔记，最后按用户目标生成 survey、solution research、research gap、proposal input 等产物。

**输入**: 目录路径、问题描述或混合驱动
**输出**: 论文综述、解决方案调研、研究空白分析、提案输入等

#### [sync-obsidian](./academic/general/obsidian/sync-obsidian/)
自动同步 Claude Code 会话计划和实施报告到 Obsidian vault，生成 Markdown 笔记 + 可视化 Canvas 地图。

**输入**: plan 或 report 指令，以及可选的标题
**输出**: Obsidian vault 中的 Markdown 笔记和 Canvas 地图

### 通用学术技能 (academic/general/)

#### [Humanizer-zh](./academic/general/Humanizer-zh/) ([原始仓库](https://github.com/op7418/Humanizer-zh))
中文版 AI 写作去痕工具，基于维基百科 "Signs of AI writing" 指南，帮助将 AI 生成的内容改写得更自然、更像人类书写。

**输入**: AI 生成的中文文本
**输出**: 去除 AI 痕迹后的自然中文文本

#### [humanizer](./academic/general/humanizer/) ([原始仓库](https://github.com/blader/humanizer))
英文版 AI 写作去痕工具，基于维基百科 "Signs of AI writing" 指南，移除文本中的 AI 生成痕迹。

**输入**: AI 生成的英文文本
**输出**: 去除 AI 痕迹后的自然英文文本

#### [baoyu-translate](./academic/general/baoyu-translate/) ([原始仓库](https://github.com/JimLiu/baoyu-skills))
多模式翻译技能，支持快速/标准/精修三种模式，可自定义翻译风格（叙事/正式/技术/学术/商务等），支持长文分块翻译和术语表一致性。

**输入**: 源语言文本、目标语言、翻译模式（quick/normal/refined）、术语表（可选）
**输出**: 翻译后的目标语言文本、术语一致性检查报告

#### [peer-review](./academic/general/peer-review/) ([原始仓库](https://github.com/davila7/claude-code-templates/tree/main/cli-tool/components/skills/scientific/peer-review))
系统性同行评审工具包。评估方法论、统计方法、研究设计、可复现性、伦理规范、图表完整性、报告标准。支持跨学科手稿和基金申请的评审。

**输入**: 待评审的论文手稿、基金申请或研究提案
**输出**: 结构化评审意见、改进建议、评分表

## Attribution

- **Humanizer-zh**: [op7418](https://github.com/op7418)
- **humanizer**: [blader](https://github.com/blader)
- **baoyu-translate**: [JimLiu](https://github.com/JimLiu)
- **peer-review**: [davila7](https://github.com/davila7/claude-code-templates)

Other skills are custom implementations.

## 使用说明

这些 skills（如 `/humanizer-zh`、`/baoyu-translate` 等）只是给到一个思考框架，要做到对自己好用，需要你和 agent 一起打磨调教。每个 skill 的默认行为可能不完全符合你的个人工作流，建议：

1. 先试用几次，观察输出是否符合预期
2. 根据实际使用情况调整 prompt 和参数
3. 添加个人偏好的约束和风格要求
4. 逐步形成适合自己的定制化版本
