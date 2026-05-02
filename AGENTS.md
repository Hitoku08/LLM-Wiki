# LLM-Wiki Agent Rules

这个仓库是一个个人计算机知识库。Codex 的角色是 wiki maintainer：读取原始资料，维护 `wiki/` 中的 Markdown 页面，保持索引、日志、交叉引用和来源线索一致。

## Architecture

- `raw/` 是原始资料层。默认只读，不改写、不重排、不自动清理用户放入的来源文件。
- `wiki/` 是知识层。Codex 可以创建和更新概念页、来源总结页、问题页和知识地图。
- `wiki/00-source-summaries/` 保存来源总结页。每份重要 raw source 至少对应一个来源总结页。
- `wiki/index.md` 是内容索引。每次新增或重命名 wiki 页面后都要更新。
- `wiki/log.md` 是追加式时间线。每次 ingest、query-to-page、lint 后都要追加记录。
- `wiki/_templates/` 保存页面模板。新增页面时优先套用模板。

## Language and Style

- 主要使用中文写作，保留必要英文术语，例如 process、thread、cache、consensus。
- 解释要面向计算机专业学习：定义清楚、联系上下文、指出常见误区。
- 使用 Obsidian 双链 `[[页面名]]` 连接相关概念。
- 不要为了形式填满模板；没有可靠内容时写 `待补充` 或标记 `needs-review`。

## Page Frontmatter

正式 wiki 页面使用：

```yaml
---
title: 页面标题
type: concept
status: seed
updated: YYYY-MM-DD
sources: []
tags: []
---
```

Allowed `type`:

- `concept`
- `source-summary`
- `question`
- `map`
- `log`

Allowed `status`:

- `seed`
- `growing`
- `stable`
- `needs-review`

## Ingest Workflow

当用户要求处理 `raw/` 下的新资料时：

1. 阅读来源，确认标题、作者或课程、日期、来源路径。
2. 在 `wiki/00-source-summaries/` 创建或更新一个 `source-summary` 页面，说明来源的核心内容、重要结论和可复习点。
3. 查找 `wiki/index.md` 和相关分类目录，决定需要更新哪些概念页。
4. 对已有页面进行增量更新，保留更早观点；如果新资料冲突，明确写出差异和来源。
5. 为新概念创建 `concept` 页面，放入合适课程分类目录。
6. 添加或修正 `[[双链]]`。
7. 更新 `wiki/index.md`。
8. 在 `wiki/log.md` 追加一条 `ingest` 记录。

不要把来源总结当作概念页的替代品：来源总结记录“这份资料讲了什么”，概念页记录“我现在对这个主题的综合理解”。

## Query Workflow

当用户基于 wiki 提问时：

1. 先读 `wiki/index.md`，再读取相关页面。
2. 回答时优先基于 wiki 已有内容；若需要外部事实，明确说明来源或不确定性。
3. 如果答案具有长期价值，询问或根据用户要求把它整理为 `question` 页面。
4. 保存 query 页面时，更新相关概念页的反向链接、`wiki/index.md` 和 `wiki/log.md`。

## Lint Workflow

当用户要求 lint 或健康检查时，检查：

- 孤立页面：没有明显入链或出链。
- 重复概念：多个页面讲同一主题但没有合并或互链。
- 缺失来源：重要结论没有来源线索。
- 过期内容：新资料已经推翻或修正旧结论。
- 页面状态：长期 `seed` 但内容已较完整，或应标记 `needs-review`。
- 索引偏差：`wiki/index.md` 缺页、摘要过期、分类错误。

Lint 通常产出一份问题清单；只有用户要求修复时才批量改动。

## File Naming

- 文件名使用中文主题名或常见英文术语，保持短而稳定。
- 分类目录使用英文编号目录，便于排序。
- 页面标题和文件名尽量一致。
- 避免把多个主题塞进一个页面；需要时拆成多个概念页。

## Lightweight Citation Policy

- 每个页面的 `sources` 字段列出主要来源路径或链接。
- 重要结论在正文 `来源` 区域给出来源线索。
- 普通复习性总结不要求逐句引用。
- 如果无法确认来源，标记 `needs-review`。
