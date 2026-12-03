---
name: "规则目录约束"
uri: "doc://demo/rules-entry"
type: "document"
created: "2026-10-04"
updated: "2026-10-04"
status: "active"
project: "project://demo"
related: ["doc://demo/writing"]
tags: ["文档治理"]
kind: "rule"
links: [{"type":"governs","target":"project://demo"}]
---

# 规则目录约束

此处维护跨模块稳定规则：写作、开发、作业、本体定义，以及模块拆分与边界、模块存放、Workflow 形式、交付物形态选择。新规则优先并入已有文件，避免为了补充一句话再增加规则文档。

领域规则清单：

- 文档写作：doc://demo/writing
- 开发约定：doc://demo/development
- 作业流程：doc://demo/workflow
- 本体定义速查：doc://demo/ontology
- 模块拆分与边界：doc://demo/module-boundary
- 模块存放：doc://demo/module-layout
- Workflow 形式：doc://demo/workflow-rule
- 表达形态选择器：doc://demo/expression-form-selector（生成交付物前先选形态）

规则用 governs 声明作用项目或模块。此处不放一次性任务进度、代码实现走读、完整讨论记录；这些按 doc://demo/writing 落位。规则有必要例外时明确条件和原因，不默默改变强制程度。
