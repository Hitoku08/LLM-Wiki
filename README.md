# LLM-Wiki

这是一个面向 Obsidian 和 Codex 的个人计算机知识库，用来长期记录、整理和复习计算机专业知识。

它采用 Andrej Karpathy 提出的 [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) 思路：不要只在提问时临时检索资料，而是让 LLM 持续把原始资料整理成一套可维护、可链接、可复用的 Markdown wiki。

## 核心结构

```text
raw/       原始资料层：文章、课程笔记、论文、截图、附件。默认只读。
wiki/      知识层：LLM 维护的概念页、来源总结、问题分析、知识地图。
AGENTS.md 规则层：告诉 Codex 如何 ingest、query、lint 和维护 wiki。
```

你负责收集资料、提出问题、判断重点；Codex 负责摘要、归档、交叉引用、更新索引和维护一致性。

## 目录说明

```text
raw/
  articles/       网页文章、博客、文档摘录
  books/          书籍章节笔记或摘录
  courses/        课程资料、讲义、课堂笔记
  papers/         论文和技术报告
  assets/         图片、截图、PDF 附件等

wiki/
  index.md        内容索引，按主题列出页面和摘要
  log.md          追加式维护日志
  _templates/     页面模板
  00-source-summaries/
  01-programming/
  02-data-structures-algorithms/
  03-computer-systems/
  04-networks-distributed/
  05-databases/
  06-ai-ml/
  07-software-engineering/
  08-security/
  09-interview-problems/
```

## 日常工作流

### 1. Ingest：处理新资料

把资料放进 `raw/`，然后让 Codex 处理：

```text
请处理 raw/articles/example.md，并更新 wiki。
```

Codex 应该：

1. 阅读原始资料。
2. 在 `wiki/00-source-summaries/` 中创建或更新来源总结页。
3. 更新相关概念页。
4. 补充 Obsidian 双链。
5. 更新 `wiki/index.md`。
6. 在 `wiki/log.md` 追加记录。

### 2. Query：基于 wiki 提问

直接问 Codex：

```text
请基于 wiki 解释进程和线程的区别，并指出我应该复习哪些相关页面。
```

如果答案有长期价值，可以要求 Codex 把它保存为新的问题分析页：

```text
把这次回答整理成 wiki/09-interview-problems/进程和线程.md。
```

### 3. Lint：健康检查

定期让 Codex 检查知识库：

```text
请 lint 整个 wiki，找出孤立页面、重复概念、缺失来源和可能过期的结论。
```

## Obsidian 推荐设置

- 将本仓库作为 Obsidian vault 打开。
- 使用 `[[页面名]]` 双链连接概念。
- 打开 Graph View 查看知识结构。
- 将附件目录设置为 `raw/assets/`。
- 可选安装 Dataview；本仓库的 frontmatter 已为后续查询预留字段。

## 页面规范

每个正式 wiki 页面使用 YAML frontmatter：

```yaml
---
title: 页面标题
type: concept
status: seed
updated: 2026-05-02
sources: []
tags: []
---
```

常用 `type`：

- `concept`：概念页。
- `source-summary`：来源总结页。
- `question`：问题分析页。
- `map`：知识地图或索引页。
- `log`：日志页。

常用 `status`：

- `seed`：刚建立，内容较少。
- `growing`：已有主要内容，但仍需补充。
- `stable`：相对稳定，可作为复习材料。
- `needs-review`：需要人工确认或补来源。

## 维护原则

- `raw/` 是来源事实层，LLM 不应改写原始资料。
- `wiki/` 是知识整理层，Codex 可以创建和更新页面。
- 重要结论要保留来源线索，但不要求每一句都逐条引用。
- 一页只承载一个清晰主题；主题变大时拆分并用双链连接。
- 高价值提问不要留在聊天记录里，整理回 wiki。
